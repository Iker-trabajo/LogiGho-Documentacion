# Datos en Mongo

Base `LogighoDB` (producción: DocumentDB; PreProd: Atlas). La API **no** crea índices en el arranque ni en peticiones. **(observado: README, «Índices: paso de despliegue»)**

## Colecciones propias (prefijo `Api` y `Portal`)

| Colección | Qué guarda |
|---|---|
| `ApiSolicitudesGuia` | Una solicitud por pedido: estado, `Idempotency-Key`, pasos, reserva, origen (`IpOrigen`, `UserAgent`, `TraceId`, `Historial`) |
| `ApiLotesGuia` | Lotes de guías |
| `ApiCupoTiendas` | Cupo por tienda: modo, aplicación, base, disponible, reservado, saldo, versión |
| `ApiMovimientosCupo` | Libro de movimientos del cupo |
| `ApiContadoresUso` | Conteos diarios (TTL de 90 días) |
| `ApiClientes` | Perfil del integrador y, en las aplicaciones del portal, el subdocumento `Portal` |
| `ApiCreacionesEnLinea` | Contador de creaciones en línea (se crea sola, sin índices) |
| `PortalCuentas` | Cuenta del portal, nace en el primer acceso |
| `ApiSolicitudesPortal` | Solicitudes del cliente (más cupo, más aplicaciones...) |
| `ApiAuditoriaPortal` | Auditoría del portal: solo ids, códigos y montos |
| `ApiSuscripcionesWebhook` | Webhooks de la cuenta (historia 050). Ver [Webhooks](webhooks.md) |
| `ApiEstadosPublicados` | Último estado avisado de cada pedido, para detectar cambios. Ver [Webhooks](webhooks.md) |
| `ApiEventosWebhook` | Eventos de webhooks por enviar; TTL de 30 días. Ver [Webhooks](webhooks.md) |
| `ApiEntregasWebhook` | Intentos de envío de cada aviso; TTL de 30 días. Ver [Webhooks](webhooks.md) |

## Colecciones de otros sistemas que la API usa

| Colección | Uso | Permiso |
|---|---|---|
| `PedidosInter`, `CargaPedido` | Pedidos con la misma forma que escribe la plataforma | Escritura |
| `ConfiguracionCamposApi` | Campos activos de la lista de pedidos | Lectura |
| `CatalogoEstadosTransportadora` | Estados y `Anulable` (caché 60 s) | Lectura |
| `ApiReglasTransportadora` | Reglas y capacidades como datos | Lectura |
| Ciudades por transportadora | Cobertura | Lectura |
| `ResumenSaldoActualLogigho` | Wallet (`TotalSaldo`) | Lectura |
| `LiquidacionesLogigho`, `CobrosServiciosDetalleGuias` | Job de saldo | Lectura |
| `Users`, `Tienda`, `Ciudades`, `Modulo`, `NotificacionesPlataforma` | Portal | Lectura; `NotificacionesPlataforma` se escribe |

## Índices

Definiciones en `IndicesApi.Todos` **(observado: `Logigho.Guias.Infraestructura/Persistencia/MigradorIndices.cs`)**. Nombres fijos: `ux_` único, `ix_` normal.

- Idempotencia: `ux_ApiSolicitudesGuia_Cliente_Key` (`ClienteId`, `IdempotencyKey`). **Sin él el `POST` no está protegido.**
- Solicitudes: por número de guía, por estado y fecha, por pasos pendientes, por tienda y reserva viva, por lote, por cliente/tienda y fecha recibida.
- Cupo: `ix_ApiCupoTiendas_Aplicacion_Suspension`, `ix_ApiCupoTiendas_UltimoCambio_Fecha`.
- Libro: `ix_ApiMovimientosCupo_Tienda_Fecha_Id` (`IdTienda`, `Fecha` desc, `_id` desc), por guía y por cliente/fecha.
- Clientes: `ux_ApiClientes_ClienteId`, `ix_ApiClientes_Usuarios_Sub`, índices `Portal.*` y la clave de idempotencia de aplicaciones (único y disperso).
- Portal: `ux_PortalCuentas_Sub`, solicitudes por cliente y por estado/tipo, auditoría por solicitud.

DocumentDB solo admite índices simples, compuestos, únicos, dispersos y TTL. No usar parciales ni de texto.

### Índices ajenos (`IndicesApi.Ajenos`)

Son de colecciones de otros sistemas. **No** los crea el despliegue normal.

| Colección | Índice |
|---|---|
| `PedidosInter` | `{Idtienda, _id}` (PreProd ya lo tiene creado solo; el migrador lo reconoce) |
| `LiquidacionesLogigho` | `{"Numero Guia"}` |
| `CobrosServiciosDetalleGuias` | `{IdTienda, EstadoCobro, ContratoId, PeriodoNumero}` |

!!! warning "Producción está justa de memoria"
    DocumentDB `t4g.medium` llegó a 448 conexiones y CPU pico de 96 % **(observado: `specs/038_plataforma_publica/plan-produccion.md`)**. Los índices ajenos se crean en horario valle (20–22 h Colombia) y después de `explain`. La decisión de subir a `t4g.large` es de Iker.

## Migrador de índices

Solo **crea** lo que falta. Nunca modifica ni borra. No duplica un índice equivalente con otro nombre. **(observado: `MigradorIndices.cs`)**

Estados por índice: `Existente`, `Creado`, `Faltante`, `Diferente` (mismo nombre, otra definición: lo decide una persona), `EquivalenteConOtroNombre`.

### Cómo se ejecuta

=== "Función Lambda (lo usa el CD)"

    Handler `ApiLambdaGuiasWorker::ApiLambdaGuiasWorker.Function::MigrarIndices`. Payload:

    - `{"soloListar": true}` lista (es el valor si no hay campo).
    - `{"soloListar": false}` crea.
    - `{"incluirAjenos": true}` agrega los índices ajenos.

=== "Línea de comandos"

    ```powershell
    dotnet "C:\ruta\publicada\ApiLambdaGuias.dll" --migrar-indices --solo-listar
    dotnet "C:\ruta\publicada\ApiLambdaGuias.dll" --migrar-indices
    ```

    Salida 0 = nada que crear. 2 = faltan índices. 3 = índice con el mismo nombre y otra definición.

!!! info "Regla del despliegue"
    Antes de abrir tráfico, `--solo-listar` debe salir en 0. El CD lo comprueba y **falla** si falta alguno. En PreProd puede crearlos (`crearIndices=true`); en producción nunca los crea solo. **(observado: `pipelines/plataforma-publica/README.md`)**

## Discrepancias

- La spec 038 nombra `ix_ApiMovimientosCupo_Tienda_Fecha`; el código usa `..._Fecha_Id` (revisión R8). Gana el código. El viejo, si existe, se borra a mano.
- La spec dice "sin colecciones ni índices nuevos"; después se agregaron los del portal y del cupo. Gana el código.
