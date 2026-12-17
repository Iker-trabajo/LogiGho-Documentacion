# Transportadoras

La API integra **Interrapidísimo, Envía, TCC y Servientrega** **(Iker, 2026-11-26)** y **D2E** (crear desde PR 920; anular en D2E desde 2026-12-14, M-548, ver abajo). XCargo no está (decisión 2026-10-22).

## Resumen por transportadora

**(observado: `specs/038_plataforma_publica/transportadoras.md` y README)**

| | Interrapidísimo | Envía | TCC | Servientrega |
|---|---|---|---|---|
| Protocolo de crear | REST `Admision/InsertarAdmision` | REST JSON `POST Generacion/`, Basic | REST `remesas/grabardespacho7` tras liquidar en `tarifas/v6/consultarliquidacion` | SOAP 1.2 `CargueMasivoExterno` directo (sin Lambda intermedia) |
| Contraentrega | `AplicaContrapago`; el recaudo viaja como `ValorDeclarado` | Cuenta y forma de pago según recaudo (4 con recaudo, 7 sin) | `TotalValorProducto` y `Recaudo` | Código y usuario de facturación distintos |
| Etiqueta | Servicio propio | `bt64`, o sticker HTML → PDF con Chromium | `UrlRotulos` | SOAP `GenerarGuiaSticker` |
| Estado | `ConsultarEstadosGuiasCliente` | `GET ConsultaGuia/{12 dígitos}` | `consultarestatusremesasv3` | SOAP `EstadoGuia` |
| Anular por servicio | No | No | Sí, **apagado** (`AnulacionExterna=false`) | Sí, **apagado** |
| Va por cola siempre | No | No | **Sí** (peor caso ~70 s) | No |

Reglas comunes: textos largos se **rechazan**, nunca se truncan; el peso entero se redondea al más cercano (mínimo 1 kg); largo, ancho y alto mínimo 1 cm; `numeroDocumento` obligatorio. Los límites por transportadora son **datos** (`ApiReglasTransportadora`).

D2E: anula por servicio (`POST Preenvio/PreenviosApi/AnularPreenvio` de `DOTNET_API_Generacion_Preenvio`, proc `PreEnvio.pa_AnularPreenvioCliente`). Se enciende por datos en `ApiReglasTransportadora` (`AnulacionExterna`, `EstadosAnulables: ["Creado","Admitida"]`, `EstadosDevolucionPorAnulacion: ["Admitida"]`) **solo después** de desplegar ese endpoint **(Iker, 2026-12-14)**:

| Estado en D2E | D2E | LogiGho | Respuesta |
|---|---|---|---|
| Preenvío sin admitir | Preenvío Anulado; triggers impiden admitirlo, moverlo o planillarlo | `Anulada`, cupo liberado | 200 `resultado: anulado` |
| Guía en 1 Admitida | Guía a 10 Devolución ratificada; D2E cobra la devolución | `Devolución ratificada` con `Fecha Devolucion`; cupo e inventario sin tocar | 200 `resultado: devolucion` |
| Más allá de Admitida | Sin cambios | Sin cambios | 409 `PEDIDO_NO_ANULABLE` |

D2E «Devolución Finalizada» **no** es `Devolucion Completada` en LogiGho: la guía sigue en `Devolución ratificada` hasta el escaneo de `ApiLambdaDevolucionesMasivo`.

Interrapidísimo: con `aplicaRecaudo: true`, `totalRecaudo` debe ser **≥ 45 000** (mínimo de valor declarado de Inter).

## Estructura de un adaptador

Cada adaptador vive en `src/Logigho.Guias.Infraestructura/Transportadoras/<Nombre>/` **(observado)**:

| Pieza | Puerto de Aplicación |
|---|---|
| `Creador...` | `ICreadorGuia` |
| `Consultor...` | `IConsultorEstadoTransportadora` |
| `Anulador...` | `IAnuladorTransportadora` |
| `Obtenedor...` | `IObtenedorEtiqueta` |
| `Opciones...` | Configuración desde variables de entorno, leída **solo cuando se usa** |
| `...Registro` | `Add<Nombre>` para el contenedor |
| `Sobre...` / `Destino...` | Documentos de `CargaPedido`/`PedidosInter` y destino del `.txt` |

Un despliegue sin las variables de una transportadora sigue funcionando con las demás.

## Cómo agregar una transportadora

!!! warning "Antes de empezar"
    Es una decisión de arquitectura: consúltala con Iker. Trabaja en una rama `feature/*` y sigue TDD. Prueba en el stack local y luego en PreProd. Las guías reales las anula Iker en el portal de la transportadora.

1. **Dominio.** Agrega el valor a `Transportadora` y al diccionario de `CatalogoTransportadoras` (nombre en plataforma y nombre visible). Define sus capacidades en `ReglasTransportadora`.
2. **Adaptador.** Crea la carpeta `Transportadoras/<Nombre>/` con creador, consultor de estado, anulador (aunque devuelva "no soportado"), obtenedor de etiqueta y opciones.
3. **Clasificación de errores.** Mapea las respuestas a `Creada`, `Rechazada`, `Incierta` o `NoEnviada`. **Sin reintento ciego del POST.** Usa `HttpClient` con resiliencia: reintento solo si la petición no salió, circuito y timeout.
4. **Registro.** Crea `AddNombre` y llámalo desde `DependencyInjection`.
5. **Persistencia.** La lógica propia de la transportadora va en su estrategia (`Sobre...`), no en una rama de `DocumentosPedido`.
6. **Cupo.** Revisa `LiquidacionLegacy.NombreGenerico` y las filas de `CostosTransporteTienda` (genéricas por transportadora), o el cupo dará `503 CUPO_NO_DISPONIBLE`. **(observado: hallazgo de la validación local, README)**
7. **Datos.** Reglas en `ApiReglasTransportadora`, estados en `CatalogoEstadosTransportadora` (sin filas, ninguna anulación procede), ciudades de cobertura.
8. **Variables.** Agrégalas a `pipelines/plataforma-publica/plantillas/claves.yml` y al variable group. Cifra con AES-256 todo secreto; no cifres URLs ni buckets.
9. **Simulador y semilla.** Agrega la transportadora a `tools/SimuladorTransportadoras` y a `scripts/local/seed/`.
10. **Pruebas.** Creador, consultor, anulador, etiqueta, documentos de pedido. Las pruebas de arquitectura exigen que ningún adaptador dependa de otro.

## Inter > 5 kg con Rapicarga (M-571)

Interrapidísimo rechaza en Mensajería lo que pesa más de 5 kg. **(observado: `Logigho.Guias.Dominio/Guias/ServicioInter.cs` y `CreadorGuiaInterrapidisimo.cs`, rama `feature/2026-12-11-webhooks`)**

- **Hasta 5 kg** (peso tarifario): servicio `3` (Mensajería).
- **Por encima de 5 kg:** el peso tarifario es `max(peso redondeado, ceil(alto · ancho · largo / 6000))`. Se intenta primero el servicio `17` (Rapicarga) y después el `6` (Carga Terrestre).
- **Cuándo pasa al siguiente servicio:** solo si Inter responde que no hay servicio para el trayecto: «No hay servicios asociados», «Object reference not set to an instance of an object» o «No existe precio para el trayecto». No aplica a respuestas 2xx, 401, 403 ni 429.
- **Nunca después de un timeout.** Si Inter no responde a tiempo o hay un error de red tras enviar, la guía queda `Incierta` (puede existir) y no se prueba otro servicio.
- **HTTP 500 de arranque de Inter** (cuerpo con `FabricaServicios` o «inicializador de tipo»): su servicio no arrancó, así que no hubo admisión. Se clasifica como `NoEnviada` y se reintenta hasta 5 veces (spec 052, 2026-12-16; observado en una traza de prod del 2026-12-15). Cualquier otro 5xx sigue `Incierta`.
- **Si todos fallan:** la guía queda `Rechazada` con el mensaje de que Inter no tiene servicio de carga para ese destino con ese peso, y el detalle que devolvió Inter.

## Riesgos abiertos por transportadora

- **Servientrega:** valida en PreProd `Des_FormaPago`, `Des_TipoGuia`, el `SOAPAction`, los textos reales de `Descripcion` antes de encender la anulación, y el horario del rastreo (08:00–20:00 Colombia).
- **TCC:** la lectura de `CiudadesTCC` no se ha probado contra una base real; la anulación por servicio no tiene método HTTP documentado.
- **Envía:** el sticker con Chromium se probó con Chrome de Windows. Falta verificarlo en un contenedor Amazon Linux 2023 real (el CI corre una prueba de humo con la imagen de Lambda).
- Hallazgos de ciudad DANE8 de Envía y `valor_otros` fuera del ajuste de cupo: pendientes de confirmar.

## Discrepancias

- La documentación oficial de Envía dice que `cod_formapago` 7 es contraentrega; la decisión de Iker usa 4 con recaudo y 7 sin recaudo. Se valida en PreProd. **(observado: `transportadoras.md`)**
- El README de Servientrega dice "Servientrega SÍ tiene consultor"; el resumen anterior de la spec decía que no. Gana el README (más reciente).
