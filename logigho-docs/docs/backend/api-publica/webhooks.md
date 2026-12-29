# Avisos automáticos (webhooks de estado)

Historia 050. Spec en `specs/050_webhooks/spec.md` del repo raíz. Esta página es para el equipo. El contrato para integradores está en [Webhooks (integradores)](../../api/publica/webhooks.md).

!!! info "Estado real (2026-12-14)"
    - **PreProd:** backend desplegado (CD de `107b101`, Terraform aplicado, índices creados). Falta la prueba real con un Slack y un Telegram de verdad. El front (Logi Connect) va en el PR 941 a `preprod`.
    - **Producción:** pendiente. Faltan Terraform, variable group, índices, CD de prod y `create-deployment` del REST (ver [Despliegue y operación](#despliegue-y-operacion)).
    - **Detector:** APAGADO en PreProd y en producción (`webhooks_detector_habilitado = false`). Encenderlo lo decide Iker.

## Qué es y por qué

El cliente pega la URL de su sistema (CRM, bot, n8n, Make, Zapier) o un canal de Slack o Telegram. LogiGho le avisa cada cambio de estado de sus pedidos. Así deja de consultar el API a cada rato. **(Iker, 2026-12-11)**

Las Lambdas legadas escriben `PedidosInter` y no emiten eventos. Hay más de ocho escritores. Por eso no se tocaron: un **detector por barrido** compara el `Estado` actual contra el último estado publicado y emite un evento por cada diferencia. **(observado: `docs/architecture/dominios/webhooks.md`)**

Los eventos propios del API (pedido creado, etiqueta lista, anulado) salen directo, sin barrido.

## Componentes

| Función | Disparador | Qué hace |
|---|---|---|
| `ApiLambdaGuiasDetectorEstados` | EventBridge, `rate(1 hour)`. Regla **deshabilitada** | Barre las tiendas con webhook activo, compara estados, guarda eventos y los encola |
| `ApiLambdaGuiasWebhooks` | Cola SQS `ApiWebhooks-Eventos-<entorno>` (DLQ `ApiWebhooks-Eventos-DLQ-<entorno>`) | Despachador: elige los webhooks que coinciden y hace el POST |
| Eventos del API | Desde `ApiLambdaGuiasWorker` (creada, etiqueta lista) y desde `AnularPedido` | Publican por el mismo puerto (`IPublicadorEventos`) |
| Reintentos largos | Último paso de `Function::Reconciliar` (cada 5 min) | Reclama las entregas cuyo `ProximoIntentoEn` ya llegó |

Las dos Lambdas nuevas usan **el mismo paquete que el worker** y el mismo pipeline (`pipelines/plataforma-publica`). Handlers:

- `ApiLambdaGuiasWorker::ApiLambdaGuiasWorker.Function::DetectarEstados` (512 MB, 900 s).
- `ApiLambdaGuiasWorker::ApiLambdaGuiasWorker.Function::DespacharWebhooks` (512 MB, 60 s).

**(observado: `DOTNET_API_PUBLICA/README.md`, sección «Webhooks (spec 050)»; `Terraform_Infraestructura_Logigho/modules/guias-api/main.tf`)**

El despachador usa concurrencia propia (`webhooks_concurrencia_maxima`, 5 por defecto). Un cliente con la URL caída no le quita ejecuciones al worker que crea guías.

### Flujo

```mermaid
flowchart LR
  EB[EventBridge<br/>cada hora] --> DET[ApiLambdaGuiasDetectorEstados]
  DET -->|lee| PI[(PedidosInter)]
  DET -->|diff| EST[(ApiEstadosPublicados)]
  DET -->|outbox| EV[(ApiEventosWebhook)]
  WK[Worker y AnularPedido<br/>creado, etiqueta, anulado] --> EV
  DET --> Q[(SQS ApiWebhooks-Eventos)]
  WK --> Q
  Q --> DSP[ApiLambdaGuiasWebhooks]
  DSP -->|suscripciones| SUS[(ApiSuscripcionesWebhook)]
  DSP -->|POST firmado| CLI[Sistema, Slack o Telegram del cliente]
  DSP --> ENT[(ApiEntregasWebhook)]
  REC[Reconciliador<br/>cada 5 min] -->|reintentos largos| Q
  Q -.->|8 recepciones fallidas| DLQ[(DLQ)]
```

1. **Alta.** El cliente crea el webhook (portal o `POST /v1/webhooks`). Se guarda el secreto cifrado con AES y se siembra la línea base de `ApiEstadosPublicados` **sin emitir** eventos de guías viejas.
2. **Detector.** Por cada tienda suscrita lee `PedidosInter` de los últimos 45 días (`DETECTOR_VENTANA_DIAS`), compara y clasifica con `ClasificadorEstados`. Inserta el evento con `_id` determinista (un duplicado significa que ya estaba hecho), actualiza el estado publicado con guarda de `Version` y encola un mensaje por evento. Tiene un presupuesto de tiempo con cursor `{tienda, _id}` para seguir en la corrida siguiente.
3. **Despachador.** Carga el evento y las suscripciones activas que coinciden (eventos, tiendas, transportadoras, recaudo). Re-verifica que la tienda siga siendo de la cuenta. Aplica la política de destino, firma y envía. Registra el intento. Si un evento tiene 2 o más webhooks, lo reparte en un mensaje por webhook. El lote se corta 10 s antes del timeout y lo pendiente vuelve a la cola.

### `pedido.creado` de las guías creadas por la API

Cambio del 2026-12-18 (spec 056, anexo). **(Iker, 2026-12-18)** Antes `pedido.creado` salía con `Guia` pero sin la URL de la etiqueta (7 de 7 guías del API en prod, observado en `ApiEventosWebhook`), porque se publicaba antes de subir el PDF. La etiqueta quedaba lista de 1,6 a 3,4 s después, y la URL llegaba solo en `pedido.etiqueta_lista`.

Ahora, **solo para guías creadas directamente por la API** (camino `ProcesarSolicitudGuia`):

- `pedido.creado` se publica **cuando la etiqueta ya está subida** y trae `urlEtiqueta` que abre, con `etiquetaLista: true`.
- Si la etiqueta se atrasa más de 120 s (`ProcesarSolicitudGuia.EsperaEtiquetaParaCreado`), el evento sale igual, con la URL fija y `etiquetaLista: false`, en el siguiente reintento del worker o repaso del reconciliador (cada 5 min). Así el evento siempre sale.
- Campo nuevo `etiquetaLista` (bool) en los datos del evento: aditivo y compatible.
- Orden de pasos de la solicitud: `PedidoInsertado → InventarioAvisado → EtiquetaSubida → EventoCreadaPublicado → EventoEtiquetaPublicado`. Antes `EventoCreadaPublicado` iba segundo. `pedido.etiqueta_lista` nunca sale antes que `pedido.creado`.
- `pedido.etiqueta_lista` se sigue enviando como hoy. El `_id` determinista del evento no cambia, así que un reintento no duplica.
- Las guías del sitio u otros canales siguen saliendo por el detector, sin cambio. El detector **no** emite `pedido.creado` de guías con `Origen = "API"` en `PedidosInter` (solo anota su estado): si lo hiciera ganaría la carrera por el `_id` determinista y el aviso saldría sin URL.

### Por qué el retraso

Los estados de `PedidosInter` solo cambian cuando corre `Step_Procesos_Logigho` (6 veces al día, cada 3 h). El detector corre cada hora. El retraso esperado es de hasta unas 4 horas. **(observado: ficha del dominio, §9; M-557, M-567)**

## Colecciones e índices

Colecciones nuevas, todas en `LogighoDB`. Los índices están en `IndicesApi.Todos` y los crea `MigrarIndices`. **(observado: `Logigho.Guias.Infraestructura/Persistencia/MigradorIndices.cs`, líneas 63 a 73)**

| Colección | Qué guarda | Índices |
|---|---|---|
| `ApiSuscripcionesWebhook` | Webhooks de la cuenta: nombre, url o destino cifrado, eventos, filtros, plantilla, secretos cifrados, estado, versión | `ix_ApiSuscripcionesWebhook_Cuenta_Estado` (`CuentaPortalId`, `Estado`); `ix_ApiSuscripcionesWebhook_Estado_Tiendas` (`Estado`, `TiendasEfectivas`); `ux_ApiSuscripcionesWebhook_ClaveIdempotencia` (único, disperso) |
| `ApiEstadosPublicados` | Último estado publicado por pedido (`_id` = id del pedido): tienda, estado, categoría, versión, `UltimaNovedadFecha` | `ix_ApiEstadosPublicados_Tienda_Id` (`Tienda`, `_id`) |
| `ApiEventosWebhook` | Outbox de eventos con `_id` determinista | `ix_ApiEventosWebhook_CreadoEn_TTL`: **TTL 30 días** |
| `ApiEntregasWebhook` | Cada intento: suscripción, evento, intento, estado, código HTTP, latencia, `ProximoIntentoEn`, guía | `ix_ApiEntregasWebhook_Suscripcion_Creado` (`SuscripcionId`, `CreadoEn` desc); `ix_ApiEntregasWebhook_Estado_Proximo` (`Estado`, `ProximoIntentoEn`); `ix_ApiEntregasWebhook_CreadoEn_TTL`: **TTL 30 días** |

`PortalCuentas` (existente) gana `AceptacionDatosWebhook` y `TopeWebhooks`. Lee de `PedidosInter`: `Estado`, `Descripcion Asociada`, `MotivoNovedadInter`, `IntentosEntrega`, `UrlGuia`.

!!! warning "Producción"
    Los índices de producción los crea Iker (DocumentDB). Solo admite índices simples, compuestos, únicos, dispersos y TTL.

## Formatos de envío

El campo `formato` de cada webhook decide qué recibe el destino.

| Formato | Destino | Qué se envía |
|---|---|---|
| `sistema` (por defecto) | `url` del cliente, solo https | JSON firmado con Standard Webhooks |
| `slack` | Incoming Webhook (`hooks.slack.com`, ruta `/services/` o `/triggers/`) | `{"text": mensaje}` con `& < >` escapados |
| `telegram` | Bot propio del cliente: `telegram.token` + `telegram.chatId` | POST a `sendMessage` del Bot API con `chat_id`, `text` (hasta 4096) y `disable_web_page_preview` |

Los documentos viejos sin campo `Formato` se tratan como `sistema`.

- **Slack y Telegram usan el bot o el canal del propio cliente.** No usan el secreto de firma: no se muestra ni hace falta rotarlo.
- La URL de Slack y el token de Telegram son credenciales. Se guardan **cifrados con AES** en `DestinoCifrado`. La vista muestra la URL de Slack enmascarada y `url` nula en Telegram. El token nunca vuelve.
- Sin plantilla, el mensaje es `📦 Guía {{guia}} · {{estado}} · {{transportadora}}`.

### Firma `sistema` (Standard Webhooks)

| Cabecera | Valor |
|---|---|
| `webhook-id` | El `id` del evento (`evt_…`) |
| `webhook-timestamp` | Segundos Unix |
| `webhook-signature` | `v1,<base64(HMAC-SHA256(clave, "{id}.{timestamp}.{cuerpo}"))>` |

La clave son los bytes del base64 del secreto `whsec_<base64 de 32 bytes>`. Durante una rotación van **dos firmas** separadas por un espacio, y el secreto anterior vale 24 horas. **(observado: `Logigho.Guias.Dominio/Webhooks/FirmaWebhook.cs`)**

## Reintentos y pausa

**(observado: `Logigho.Guias.Dominio/Webhooks/PoliticaReintentos.cs`)**

- Espera tras el intento 1, 2, 3...: 1 min, 5 min, 30 min, 2 h, 6 h y luego 24 h.
- Un `Retry-After` del cliente (429) manda, con tope de 1 hora.
- Hasta 15 minutos el reintento viaja en la cola con `DelaySeconds`. Más allá se guarda `ProximoIntentoEn` y lo reclama el reconciliador.
- Respuesta `410`: se pausa de inmediato.
- Sin una entrega OK durante 3 días: la suscripción pasa a `pausadaPorFallos` y se notifica a la cuenta. Al reactivarla se reenvía lo pendiente de los últimos 30 días.
- Timeout de cada envío: 10 s (`WEBHOOK_TIMEOUT_SEGUNDOS`). La respuesta se lee hasta 64 KB y se descarta.
- La entrega es **al menos una vez**: el cliente debe deduplicar por `webhook-id`.

## Seguridad y pocas restricciones

- **Solo https, puerto 443.** Se rechaza al guardar y se vuelve a verificar al enviar.
- **Anti-SSRF** (`PoliticaDestinoWebhook`): la IP resuelta debe ser pública. Se rechazan privadas, loopback, link-local y metadata. No se siguen redirecciones. En una Lambda la política lanza si algo intenta saltársela; solo el host local de pruebas relaja la regla.
- **La tienda debe seguir siendo de la cuenta.** El despachador lo re-verifica en cada envío. Si la tienda deja de pertenecer a la cuenta, ese webhook deja de recibir sus eventos.
- **Datos del comprador.** El destinatario solo viaja con la aceptación de la cuenta (Ley 1581) y la casilla `incluirDestinatario` del webhook. Los registros nunca llevan nombre, teléfono ni dirección.
- **Tiendas de un webhook creado por la API (spec 058).** Sin filtro guarda la lista de tiendas que la aplicación tiene ese día. Si la aplicación tiene acceso automático a tiendas, el webhook la sigue: el detector actualiza su lista en cada corrida (cada hora). Uno anterior con lista fija pasa a seguirla con un `PATCH` y `tiendas: []`.
- **Pocas restricciones (Iker, 2026-12-11).** La suscripción es de la **cuenta** del portal, no de la aplicación, y ve todas sus tiendas. Hasta 50 por cuenta (el administrador sube el tope con `TopeWebhooks`), URL repetible, sin tope diario. **No cobra cuota del plan de uso.** Solo hay controles de seguridad.
- Scope del API: `webhooks:gestionar`. Una app sin cuenta de portal recibe `403 WEBHOOKS_SIN_CUENTA`.

## Variables de entorno

| Variable | Dónde | Detalle |
|---|---|---|
| `COLA_WEBHOOKS_URL` | API, portal, worker, reconciliador, detector, despachador | URL de la cola de eventos. Terraform la pone al **crear** el detector y el despachador; en las funciones que ya existían (API, worker, reconciliador, portal) **la agrega el CD** desde el variable group (`OPC_WEBHOOKS` en `plantillas/claves.yml`) |
| `WEBHOOKS_ACTIVOS` | Las mismas | `false` apaga detector y despachador sin desplegar |
| `DETECTOR_VENTANA_DIAS` | Detector | 45 |
| `DETECTOR_PRESUPUESTO_SEGUNDOS` | Detector | Por defecto, timeout menos 60 s. Usa el menor entre este valor y lo que le queda a la Lambda menos 60 s |
| `WEBHOOK_TIMEOUT_SEGUNDOS` | Detector y despachador | 10 |

**(observado: `Terraform_Infraestructura_Logigho/modules/guias-api/README.md` y `main.tf`)**

Variables de Terraform del módulo `guias-api`: `webhooks_detector_habilitado` (false), `webhooks_tamano_lote` (10), `webhooks_concurrencia_maxima` (5), `webhooks_max_receive_count` (8), `umbral_webhooks_cola_edad_segundos` (1800).

## Alarmas

**(observado: `modules/guias-api/alarmas.tf`, sección 7)**

| Alarma | Cuándo salta |
|---|---|
| `ApiGuias-<entorno>-webhooks-dlq` | Hay algún mensaje en la DLQ: falla propia del despachador, no de la URL del cliente |
| `ApiGuias-<entorno>-webhooks-cola-mensaje-antiguo` | El mensaje más viejo lleva más de 1800 s en la cola. Los reintentos cortos usan `DelaySeconds` y no suben esta métrica |
| `ApiGuias-<entorno>-detector-estados-detenido` | El detector no corrió en 2 horas. **Solo existe con el detector encendido** |

Errores y throttles del detector y del despachador los cubre la sección 1 de las alarmas (las dos funciones están en `funciones_con_alarma`).

## Despliegue y operación

### Orden en producción

Backend primero, siempre con el interruptor y el detector apagados. Cada paso lo hace Iker. **(Iker, 2026-12-11; ver [CI/CD y despliegue](ci-cd-y-despliegue.md))**

1. **Terraform** (`init`, `plan -out`, `apply`): crea la cola, la DLQ, las dos Lambdas, la regla (deshabilitada), las alarmas, el scope y las rutas `/v1/webhooks`. Leer la salida `cola_webhooks_url`.
2. **Variable group** `ApiPublica-Prod-Secretos`: agregar `COLA_WEBHOOKS_URL` con esa URL, sin cifrar (no es secreto). Sin ella la API, el worker, el reconciliador y el portal no encolan avisos.
3. **Índices:** en producción no se crean solos. Iker los crea en mongosh, uno a la vez, con los nombres y opciones exactos de la tabla de arriba. El migrador del CD corre en modo lista y el despliegue falla si falta alguno.
4. **CD de prod** (`ApiPublica-CD-Prod`): el merge a `main` solo dispara un **ensayo**. Para desplegar, correrlo a mano con `soloEnsayo = false` y `desplegarPortal = true`, y aprobar el environment `produccion`. Despliega el paquete del worker a las dos Lambdas nuevas y actualiza API, worker, reconciliador y portal.
5. **`create-deployment` del REST de prod** (`rl7zt6zak5`, stage `produccion`). El REST de producción está fuera de Terraform, así que las rutas nuevas no salen hasta publicar un deployment.

PreProd usa el REST propio y Atlas, sin VPC. Producción usa DocumentDB en VPC con salida por NAT. Que esa salida tenga IP fija es **hipótesis** (M-555): no se le promete al cliente.

### Encender el detector

Nace apagado. Antes de abrirlo a todos, medir con `explain` sobre producción la lectura de `PedidosInter` por `{Idtienda, _id}`: la carga crece con las tiendas suscritas.

1. En `terraform.tfvars` del entorno: `webhooks_detector_habilitado = true`.
2. `plan -out` y `apply`. La regla pasa a `ENABLED` y aparece la alarma `detector-estados-detenido`.
3. Comprobar en CloudWatch Logs de `ApiLambdaGuiasDetectorEstados` que corre cada hora y sin errores.

### Apagar sin desplegar

- Frenar solo la detección: deshabilitar la regla `ApiGuias-<entorno>-DetectorEstados-cada-hora` o volver `webhooks_detector_habilitado = false`.
- Frenar todo: `WEBHOOKS_ACTIVOS=false` en las funciones.

### Probar en local

El stack Docker usa una cola en proceso y deja apuntar a `http://` y a direcciones privadas (solo ahí). Colección de Postman `ApiPublica-Local`, carpeta **Webhooks (spec 050)**, y `POST /local/webhooks/detectar` hace de EventBridge. Ver [Pruebas](pruebas.md).

## Riesgos abiertos

- Retraso de hasta unas 4 horas (M-557, M-567: disparar por evento queda aparte).
- Entrega al menos una vez.
- Conexiones a DocumentDB (M-556).
- IP fija de salida sin verificar (M-555).
- Estados de `PedidosInter` en texto libre: solo los que coinciden con `CatalogoEstadosTransportadora` tienen categoría. Los demás solo emiten `pedido.estado_actualizado`.

## Fuentes

- `specs/050_webhooks/spec.md` y `docs/architecture/dominios/webhooks.md` (repo raíz).
- `DOTNET_API_PUBLICA`, rama `feature/2026-12-11-webhooks`: `README.md`, carpetas `Webhooks` de Dominio, Aplicación e Infraestructura, `WebhooksEndpoints` y `WebhooksPortalEndpoints`.
- `Terraform_Infraestructura_Logigho`, `modules/guias-api` (`main.tf`, `alarmas.tf`, `variables.tf`, `rutas.tf`).
