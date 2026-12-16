# Operación y runbooks

## Métricas

CloudWatch EMF, espacio `LogiGho/ApiPublica`, dimensión `Entorno` (`PreProd` o `Prod`). Una línea JSON por métrica, sin datos personales. **(observado: `specs/038_plataforma_publica/monitoreo.md`)**

| Métrica | Qué dice |
|---|---|
| `PedidoRecibido` | `POST` aceptado |
| `GuiaResultado` | `Creada`, `Rechazada`, `Incierta`, `NoEnviada`, `Fallida` |
| `LatenciaTransportadora`, `ErrorTransportadora` | Llamadas y fallos (`Timeout`, `5xx`, `4xx`, `Red`) |
| `EsperaPostAgotada` | `POST` que terminó en 202 |
| `AnulacionResultado`, `AnulacionDivergente` | Anulaciones. Divergente > 0 es alarma |
| `CupoRechazado` | `Insuficiente`, `Suspendido`, `NoDisponible` |
| `CaminoCreacion`, `CreacionEnLinea` | Modo híbrido |
| `RecalculoCupo`, `RecalculoCupoDuracion`, `CupoConsumos`, `CupoLiberacionesExternas`, `ExposicionSinValorar` | Job de saldo |
| `SolicitudesInciertas` | La emite el reconciliador siempre (también en cero) |
| `ArranqueEnFrio` | Primer request de un contenedor |

También se usan métricas de AWS: API Gateway, Lambda (`Throttles`, `ConcurrentExecutions`, `InitDuration`), SQS (edad del mensaje más viejo, DLQ) y DocumentDB (`CPUUtilization`, `DatabaseConnections`, `FreeableMemory`).

## Alarmas

Prefijo `ApiGuias-<entorno>-*`. Umbrales iniciales, se ajustan con datos.

| Alarma | Umbral |
|---|---|
| 5xx del API | > 1 % en 5 min |
| Latencia p95 de `POST /v1/pedidos` | > 8 s durante 10 min |
| Throttles | > 0 en 5 min |
| Edad del mensaje más viejo | > 60 s durante 10 min |
| DLQ | > 0 |
| Inciertas por transportadora | > 3 en 15 min |
| `solicitudes-inciertas` | Alguna con más de 10 min |
| Anulación divergente | > 0 en 5 min |
| Errores por transportadora | > 10 % en 10 min |
| Espera del `POST` agotada | > 5 % en 15 min (disparador de Fargate) |
| CPU DocumentDB | > 85 % durante 15 min |
| Conexiones DocumentDB | > 85 |
| Job de saldo | Sin datos 30 min; `FuenteNoDisponible` 30 min; p95 de duración > 45 s; `Conflicto` > 2 en 15 min; `Ilegible` > 0 |

!!! info "Estado"
    Las alarmas las crea Terraform (`modules/guias-api`). Qué alarmas existen hoy en cada entorno es **hipótesis** hasta revisarlas en AWS.

## Logs

Línea simple en CloudWatch con `solicitudId`. Prefijos `[INFO]`, `[WARN]`, `[ERROR]`, `[RESULT]`. Las trazas completas de cada llamada a la transportadora van a S3 (`BUCKET_TRAZAS_GUIAS`) con claves y usuarios ocultos. Avisos útiles: `[WARN] ListarPedidos ... consulta demorada`, `alta-cupo-fallida`, `libro-cupo-pendiente`, `llave-no-deshabilitada`.

!!! warning "Terraform pendiente"
    Los access logs de la etapa de API Gateway no deben registrar la query string (`GET /v1/pedidos` recibe teléfono y número de guía). Usar `$context.path`. Cambio pendiente de Iker en `Terraform_Infraestructura_Logigho`.

## Solicitudes inciertas

Para Operaciones. Una `Incierta` es un pedido sin certeza de si la transportadora creó la guía. La reserva de cupo se conserva. **(observado: `runbook-inciertas.md`, 2026-11-27)**

!!! warning "Cierre automático (spec 052, 2026-12-16)"
    El reconciliador (cada 5 min) pasa a `Fallida` toda `Incierta` que lleve **24 horas** sin confirmarse (variable `HORAS_CIERRE_INCIERTA` del worker, por defecto 24). El `MotivoFallo` empieza por «Cerrada por LogiGho:» y dice la causa, que sale de la última traza: HTTP 5xx/408, «no respondió a tiempo (N s)» o conexión cortada. Antes, si la solicitud trae `Datos.Idventadatos` (opcional) y la misma venta (`ClienteId` + `IdTienda` + `Idventadatos`) tiene otra solicitud `Creada` posterior, la cierra en el siguiente ciclo con la guía buena en el motivo (índice `ix_ApiSolicitudesGuia_Cliente_Tienda_Venta`). Después el worker marca `CargaPedido` como Rechazado y libera el cupo.

    Por eso esta revisión manual solo tiene sentido **dentro de esas 24 horas**. Decisión de Iker (2026-12-15/16): Interrapidísimo no crea la guía cuando la petición falla, y crea dos si la petición llega dos veces. Por eso, sin confirmación, se trata como no creada. Esto reemplaza la «regla de oro» de abajo para las inciertas sin confirmar.

    El HTTP 500 de arranque de Interrapidísimo (cuerpo con `FabricaServicios` / «inicializador de tipo») ya no deja la solicitud `Incierta`: cuenta como `NoEnviada` y se reintenta hasta 5 veces.

    Para reabrir una cerrada por error: buscar por el prefijo de `MotivoFallo` y seguir los runbooks `operacion/runbooks/cerrar-inciertas-*-2026-12-15.js` del hub (Iker los ejecuta).

### Primera revisión (2 minutos)

1. Buscar `Estado = "Incierta"` en `ApiSolicitudesGuia`, **solo lectura** con el script de lectura de la base. Anotar `_id`, cliente, transportadora, `RecibidaEn`, tienda y la referencia de la traza.
2. Mirar el request exacto en la traza de S3. Si nunca salió, la transportadora no creó nada.
3. Buscar la guía en el portal de la transportadora con ciudad, nombre, teléfono, valor declarado y hora ±15 min.
4. Decidir: **existe** o **no existe**. Sin certeza, se deja `Incierta` y se escala.

!!! danger "Regla de oro"
    Con duda razonable de que existe, se trata como existente. Marcarla "no creada" deja un paquete real sin pedido y la tienda puede enviarlo otra vez (guía duplicada).

### Dónde buscar

| Transportadora | Dato a buscar |
|---|---|
| Interrapidísimo | Admisión con esos datos en el portal de clientes |
| Envía | `Num_Documentos` (está en el request de la traza) |
| TCC | `numeroReferenciaCliente` (el id del pedido). Una liquidación sin despacho **no** es una guía |
| Servientrega | Documento del cliente (`DocRelacionado`) |

El valor declarado, la ciudad y el peso deben coincidir.

### Resolver

`IResolverIncierta.ComoCreadaAsync` y `ComoNoCreadaAsync` solo actúan sobre `Incierta` y registran `actor` y `motivo` (nombre y ticket).

!!! failure "Bloqueo para producción"
    **Ningún host expone `IResolverIncierta`** (verificado en el código el 2026-12-02). Antes de usarlo en producción hace falta un comando de operación con escritura acotada o un endpoint interno protegido. Mientras tanto lo ejecuta un desarrollador. La escritura directa en la base **no** es alternativa: se salta el cupo y los pasos del worker.

### Tras resolver

- "Existe": la solicitud pasa a `Creada` y el worker completa lo que falte. Verifica con `GET /v1/pedidos/{id}` y la etiqueta.
- "No existe": pasa a `Fallida`, se libera el cupo (línea `Liberacion` en el libro) y el integrador reenvía con una clave nueva.
- La alarma vuelve a verde en la siguiente corrida del reconciliador.

## Anulación divergente

La transportadora confirmó la anulación pero el pedido de LogiGho ya había cambiado. La API responde 409 y la solicitud queda `Creada` marcada para revisión manual, sin liberar cupo. Revisar el estado real en `PedidosInter`. Si el paquete ya salió, reclamar a la transportadora. Si no, anular el pedido, liberar el cupo y quitar la marca. Con la marca, ni el worker ni el reconciliador tocan la solicitud.

## Otros runbooks

- **Pasar a Fargate:** `specs/038_plataforma_publica/runbook-migracion-fargate.md`.
- **Documento ausente (API anterior):** [runbook](../lambdas-dotnet/aplicacion/ServicioPublicoLogigho/Guias/runbook-documento-ausente.md).
- **Catálogo de estados sin sembrar:** bloquea las anulaciones (409). Siembra propuesta en `specs/038_plataforma_publica/seed-catalogo-estados.js`, la corre Iker.

## Consultar la base

Solo con `tools/db-lectura/consulta_lectura.py`, con `--proyeccion` y sin datos personales. Prod exige el túnel SSH abierto por Iker. Nunca `mongosh` ni escrituras.

## Discrepancias

- El runbook de inciertas habla de la alarma `ApiGuias-<entorno>-solicitudes-inciertas`; `monitoreo.md` la lista como "Inciertas". Mismo concepto.
- Las inciertas por Envía: el runbook anota `ConsultaGuiaDoc` como "solo producción, sin acceso hoy". Sigue pendiente.
