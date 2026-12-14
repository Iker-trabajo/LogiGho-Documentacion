# Componentes y Lambdas

## Funciones desplegadas

| Función | Proyecto | Handler / disparador | Qué hace |
|---|---|---|---|
| `ApiLambdaGuias` | `src/ApiLambdaGuias` | API Gateway (`/v1/*`) | API HTTP de integradores. Valida, reserva cupo, crea en línea o encola |
| `ApiLambdaGuiasWorker` | `src/ApiLambdaGuiasWorker` | `...Function::FunctionHandler`, cola SQS, lote con `ReportBatchItemFailures` | Crea la guía (camino por cola) y completa pasos: etiqueta, inventario, ajuste de cupo |
| `ApiLambdaGuiasReconciliador` | mismo paquete que el worker | `...Function::Reconciliar`, EventBridge cada 5 min | Repara solicitudes, recalcula saldo, repara el libro de cupo |
| `MigrarIndicesApiPublica` | mismo paquete que el worker | `...Function::MigrarIndices`, invocación manual o del CD | Crea índices que faltan |
| `ApiLambdaGuiasCalculadora` | `src/ApiLambdaGuiasCalculadora` | Invocación directa desde la API | Calcula la reserva de cupo (estimada o exacta) |
| `ApiLambdaGuiasDetectorEstados` | mismo paquete que el worker | `...Function::DetectarEstados`, EventBridge cada hora (regla **apagada**) | Detecta cambios de estado de las tiendas con webhook. Ver [Webhooks](webhooks.md) |
| `ApiLambdaGuiasWebhooks` | mismo paquete que el worker | `...Function::DespacharWebhooks`, cola SQS `ApiWebhooks-Eventos-<entorno>` | Despacha los avisos firmados. Ver [Webhooks](webhooks.md) |
| `ApiLambdaGuiasMcp` | `src/ApiLambdaGuiasMcp` | HTTP, solo con `desplegarMcp` | Servidor MCP de lectura (`listar_tiendas`, `listar_transportadoras`) |
| `ApiLambdaPortal` | `src/ApiLambdaPortal` | API Gateway (`/portal/v1/*`) | Backend de Logi Connect |

Handler completo del worker: `ApiLambdaGuiasWorker::ApiLambdaGuiasWorker.Function::<Método>`. **(observado: `src/ApiLambdaGuiasWorker/aws-lambda-*.json`)**

Las funciones se nombran con sufijo `PreProd` en PreProd. **(observado: `pipelines/plataforma-publica/README.md`)**

!!! note "Pocas lambdas"
    Regla de Iker: antes de crear una Lambda nueva se revisan las existentes y se consulta. Por eso el reconciliador, el migrador y el job de saldo comparten el paquete del worker. El portal es la única Lambda nueva aprobada para Logi Connect.

## Rutas de `ApiLambdaGuias`

**(observado: `src/ApiLambdaGuias/Endpoints/*.cs`)**

| Ruta | Scope | Notas |
|---|---|---|
| `GET /v1/salud` | ninguno | Health check |
| `GET /v1/tiendas`, `GET /v1/transportadoras` | según endpoint | Catálogo del cliente |
| `POST /v1/pedidos` | `guias:crear` | `Idempotency-Key` obligatoria |
| `GET /v1/pedidos` | `guias:leer` | Lista paginada, copia fiel de `APILambdaConsultarPedidos` |
| `GET /v1/pedidos/{id}` | `guias:leer` | `id` = solicitud (32 hex) o número de guía |
| `POST /v1/pedidos/{id}/anulacion` | `guias:anular` | Presupuesto 20 s |
| `POST /v1/guias`, `GET /v1/solicitudes/{id}`, `GET /v1/guias/{numero}/etiqueta` | | Rutas anteriores, siguen igual |
| `POST /v1/lotes`, `GET /v1/lotes/{id}` | | Siempre por cola |
| `GET /v1/cupo`, `GET /v1/cupo/movimientos` | `cupo:leer` | Solo lectura |

## Funciones dentro del worker

- **`FunctionHandler`**: agrupa mensajes por solicitud. Misma solicitud en serie, solicitudes distintas en paralelo (`WORKER_PARALELISMO`, 5 por defecto). Si queda poco tiempo (`WORKER_MARGEN_INICIO_SEGUNDOS`, 30) no inicia mensajes nuevos.
- **`Reconciliar`**: ver [Flujo de un pedido](flujo-pedido.md#reconciliador).
- **`MigrarIndices`**: ver [Datos en Mongo](datos-mongo.md#migrador-de-indices).

## Pasos del worker

Cada paso se marca al terminar. Si algo falla, el mensaje vuelve a la cola y solo se repite lo que faltaba. **(observado: `Logigho.Guias.Dominio/Solicitudes/Paso.cs`)**

`CargaInsertada`, `CargaActualizada`, `PedidoInsertado`, `EtiquetaSubida`, `InventarioAvisado`, `CargaRechazada`, `CupoAjustado`, `CupoLiberado`, `InventarioAnulado`.

## Modo híbrido de creación

Con poco tráfico la API crea la guía **en línea** y responde 201. Con mucho tráfico, en lotes o con TCC, va por la **cola**. Un contador atómico (`ApiCreacionesEnLinea`) limita las creaciones en línea por transportadora. `CREACION_EN_LINEA=false` lo apaga sin desplegar. **(observado: ADR-001, evolución 2026-11-30)**

## Host local (solo Docker)

`src/ApiPublica.Local` junta API y worker en un proceso con Mongo, S3 y cola locales. Una guarda (`GuardaModoLocal`) se niega a arrancar si ve variables de Lambda o ECS. Ver [Pruebas](pruebas.md#stack-local-con-docker).

## Discrepancias

- El README llama `ApiLambdaGuiasReconciliador*` a la función; en el código es un método del worker. El nombre de la función lo fija Terraform **(hipótesis: coincide)**.
- El nombre `ApiLambdaGuiasMcp<Sufijo>` y sus variables son supuestos del pipeline **(observado: `pipelines/plataforma-publica/README.md`)**.
