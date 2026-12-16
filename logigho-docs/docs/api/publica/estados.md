# Estados

Hay tres cosas que se llaman «estado». No las confundas:

1. El **estado del pedido** en la API (`RECIBIDA`, `CREADA`...). Es el que devuelven `POST` y `GET /v1/pedidos/{id}`.
2. El campo **`Estado` de la lista** (`GET /v1/pedidos`), que sigue el envío en la transportadora.
3. Las **categorías de seguimiento**, con las que LogiGho clasifica lo que informa cada transportadora para decidir si se puede anular.

## Estado del pedido

```mermaid
stateDiagram-v2
    [*] --> RECIBIDA
    RECIBIDA --> CREANDO
    CREANDO --> CREADA
    CREANDO --> FALLIDA
    CREANDO --> INCIERTA
    INCIERTA --> CREADA
    INCIERTA --> FALLIDA
    CREADA --> ANULADA
```

| Estado | Significado | Qué hacer |
|---|---|---|
| `RECIBIDA` | LogiGho aceptó el pedido y lo está preparando (valida y reserva cupo). | Espera y consulta. |
| `CREANDO` | LogiGho le está pidiendo la guía a la transportadora. | Espera y consulta. |
| `CREADA` | La guía existe. `numeroGuia` ya viene. | Descarga la etiqueta. |
| `FALLIDA` | No se pudo crear. `motivo` dice por qué. El cupo reservado se libera. | Corrige y vuelve a enviar. |
| `INCIERTA` | La transportadora no confirmó la guía. `motivo` dice qué pasó (por ejemplo, no respondió a tiempo). Si en 24 horas no se confirma, pasa a `FALLIDA`. | **No lo reenvíes con otra clave mientras siga `INCIERTA`.** Consulta más tarde. |
| `ANULADA` | El pedido fue anulado y el cupo se liberó. | Nada. |

`RECIBIDA` agrupa los pasos internos de recepción y reserva de cupo: no verás un estado de reserva aparte.

Un pedido `INCIERTA` lo resuelve LogiGho. Si en 24 horas la transportadora no lo confirma, pasa a `FALLIDA` con un `motivo` que empieza por «Cerrada por LogiGho:» y dice qué pasó; antes de reenviarlo con una clave nueva, revisa si esa venta ya tiene guía. Ver [Idempotencia y reintentos](idempotencia-y-reintentos.md).

## `Estado` en la lista de pedidos

En `GET /v1/pedidos`, el campo `Estado` de cada pedido es el que guarda la plataforma de LogiGho. Empieza en `Creado` y luego lo mueven los procesos de seguimiento con lo que informa la transportadora.

- Los valores no están normalizados: dependen de la transportadora. Hay valores de LogiGho (`Creado`, `Anulada`, `Devolucion Completada`) y textos propios de cada transportadora (Envía incluye la ciudad en el texto, por ejemplo «EN BODEGA ORIGEN EN MEDELLIN»).
- El filtro `estado` compara igualdad exacta, con mayúsculas.
- Para saber si tu pedido tiene guía, usa el estado del pedido (`CREADA`), no este campo.
<!-- discrepancia: el OpenAPI del front afirma que LogiGho no guarda el seguimiento y que "estado" es solo el ciclo de vida del pedido; eso es cierto para GET /v1/pedidos/{id}, pero el campo Estado de la lista (PedidosInter) sí trae estados de seguimiento (spec catalogo-estados-normalizado.md, conteos de PreProd). Los valores no se enumeran porque no hay lista cerrada. -->

## Categorías de seguimiento

LogiGho clasifica cada estado de cada transportadora en una de estas categorías (colección interna `CatalogoEstadosTransportadora`):

| Categoría | Significado | ¿Se puede anular? |
|---|---|---|
| `INICIAL` | Guía creada o recibida por la transportadora, sin movimiento físico. | Sí, según la regla de la transportadora. |
| `EN_TRANSITO` | Hay movimiento físico: centro de acopio, ruta, reparto, listo para reclamar. | No |
| `NOVEDAD` | Evento que requiere gestión: intento fallido, custodia, inspección. | No |
| `ENTREGADO` | Entrega exitosa. | No |
| `DEVOLUCION` | Retorno al remitente o devolución en curso. | No |
| `ANULADO` | Guía anulada o con anulación en curso. | Ya está anulada. |
| `PERDIDO` | Siniestro o pérdida. | No |
| `ADMINISTRATIVO` | Sin efecto logístico (facturación, nota crédito). No cambia el estado de la guía. | No aplica |

!!! note "La categoría no viaja en las respuestas"
    Hoy la API no devuelve la categoría. Es la regla interna con la que se decide la anulación. Un estado que LogiGho no reconoce se trata como **no anulable**.
<!-- discrepancia: catalogo-estados-normalizado.md es un borrador (2026-11-26); el código (ClasificadorEstados, CategoriaEstado) usa las mismas ocho categorías, pero el contenido del catálogo vive en la base y no se pudo leer. No se publican códigos por transportadora. Quedan abiertos: ids de Anulada en Inter, catálogo de novedades de TCC y textos de Envía. -->

## Cuándo se puede anular

Solo se anula si la transportadora **todavía no recibió el paquete**. Para decidirlo, LogiGho consulta el estado en la transportadora antes de anular.

Reglas de decisión:

- Sin estados en la transportadora, o solo estados iniciales: se puede anular.
- Algún estado de movimiento, entrega o novedad: no se puede.
- Estado desconocido: no se anula.
- Si la transportadora no responde la consulta: `503 TRANSPORTADORA_NO_DISPONIBLE`, sin anular nada.

Criterio vigente por transportadora (puede ajustarse):

| Transportadora | Anulable mientras | Deja de serlo cuando |
|---|---|---|
| Interrapidísimo | La guía no figura admitida. | Está admitida, recogida o en procesamiento. |
| Envía | No hay recolección registrada. | Hay recolección, o está despachada, entregada o devuelta. |
| TCC | Está solo en preparación. | Se recoge el paquete o avanza. |
| Servientrega | Está antes de «En procesamiento». | Entra a «En procesamiento» o avanza (su sistema de rastreo atiende de 8:00 a. m. a 8:00 p. m.; fuera de ese horario puede responder `503`). |
<!-- discrepancia: esta tabla sale de anulacion-estados.md, "propuesta conservadora a validar en PreProd"; los textos y códigos anulables son datos (ApiReglasTransportadora), no código. Servientrega: "EN ALISTAMIENTO DEL CLIENTE" aparece en PreProd y no está en la documentación oficial; falta confirmar si es anulable. -->

Además del estado en la transportadora, el pedido de la API debe estar `CREADA` y con sus registros ya escritos. Si apenas se está terminando de crear, espera unos segundos.

### ¿Se anula también en la transportadora?

Depende de la transportadora y de lo que LogiGho tenga habilitado. Hoy Interrapidísimo y Envía no tienen anulación por servicio. TCC y Servientrega la tienen construida pero apagada hasta probarla. En esos casos el pedido queda anulado en LogiGho y la respuesta dice `anuladaEnTransportadora: false`.
<!-- discrepancia: el estado de "apagada" sale de README/anulacion-estados.md (AnulacionExterna=false por defecto); es un dato de la base y puede haber cambiado. -->

### Motivos de `PEDIDO_NO_ANULABLE`

| `motivo` | Qué pasó | Qué hacer |
|---|---|---|
| `NoCreada` | El pedido todavía no tiene guía o nunca la tuvo (`RECIBIDA`, `CREANDO`, `INCIERTA` o `FALLIDA`). | Si falló, no hay nada que anular. Si está en proceso, espera. |
| `EnProceso` | La guía existe pero LogiGho termina de registrarla. | Reintenta en unos segundos. |
| `EstadoNoAnulable` | La transportadora ya recibió o movió el paquete, o LogiGho no pudo saber su estado. | Ya no se anula desde aquí: habla con la transportadora o con soporte. |
| `TransportadoraNoAnulo` | La transportadora no confirmó la anulación; no se cambió nada. | Intenta más tarde o contacta a LogiGho. |
| `AnuladaEnTransportadoraSinConfirmarEnLogiGho` | La transportadora anuló, pero el pedido cambió en LogiGho al mismo tiempo. LogiGho lo revisa a mano. | **No reintentes.** Contacta a LogiGho. |
