# Pedidos

Un **pedido** es una solicitud de envío: LogiGho la valida, reserva tu cupo, pide la guía a la transportadora y te devuelve el número de guía.

!!! info "URL definitiva pendiente"
    `{{BASE_URL}}` es un marcador. LogiGho publicará la dirección definitiva.

Todas las llamadas llevan `Authorization: Bearer <token>` y `x-api-key`. Ver [Autenticación](autenticacion.md).

| Método y ruta | Para qué | Permiso |
|---|---|---|
| `POST /v1/pedidos` | Crear un pedido | `guias:crear` |
| `GET /v1/pedidos/{id}` | Consultar un pedido | `guias:leer` |
| `GET /v1/pedidos` | Listar pedidos | `guias:leer` |
| `POST /v1/pedidos/{id}/anulacion` | Anular un pedido | `guias:anular` |
| `GET /v1/pedidos/{id}/novedad`, `POST /v1/pedidos/{id}/novedad/gestiones` | Ver y solucionar la novedad (ver [Novedades](novedades.md)) | `guias:leer` / `novedades:gestionar` |
| `GET /v1/guias/{numero}/etiqueta` | Obtener la etiqueta | `guias:leer` |
| `GET /v1/tiendas`, `GET /v1/transportadoras` | Ver tus tiendas y transportadoras | `guias:leer` |
| `GET /v1/cupo`, `GET /v1/cupo/movimientos` | Ver tu saldo | `cupo:leer` |
| `POST /v1/lotes`, `GET /v1/lotes/{id}` | Crear y consultar lotes | `guias:crear` / `guias:leer` |

El `{id}` de un pedido es el `solicitudId` que devuelve la creación. En consulta y anulación también puedes usar el **número de guía** (solo dígitos).

## Crear un pedido

`POST /v1/pedidos`

Cabeceras: `Idempotency-Key` (obligatoria, ver [Idempotencia y reintentos](idempotencia-y-reintentos.md)) y `Content-Type: application/json`. El cuerpo es un objeto JSON con **un** pedido, de hasta 64 KB.

### Campos de la raíz

| Campo | Tipo | Obligatorio | Reglas |
|---|---|---|---|
| `tiendaId` | entero | Sí | Una de tus tiendas (consúltalas en `GET /v1/tiendas`). |
| `transportadora` | texto | Sí | `INTERRAPIDISIMO`, `ENVIA`, `TCC` o `SERVIENTREGA`. Nunca se cambia por otra. |
| `destinatario` | objeto | Sí | Ver abajo. |
| `peso` | número (kg) | Sí | Mayor que 0, hasta 2 decimales. |
| `largo`, `ancho`, `alto` | número (cm) | Sí | Cada uno de 1 cm o más. |
| `valorDeclarado` | entero (COP) | Sí | Valor asegurado del paquete. Mínimo 45 000. |
| `aplicaRecaudo` | booleano | Sí | `true` si cobras contraentrega. |
| `totalRecaudo` | entero (COP) | Solo si `aplicaRecaudo` es `true` | Lo que se cobra al destinatario. |
| `referencia` | texto | No | Tu número de pedido, hasta 100 caracteres. Solo se valida; LogiGho no la guarda. |
| `tipoEntrega` | entero | No | `1` en dirección (por defecto). `2` reclamar en oficina (solo Interrapidísimo). |
| `diceContener` | texto | No | Hasta 500 caracteres. Si falta y envías `productos`, LogiGho lo arma con «nombre (n unidades)». |
| `observaciones` | texto | No | Hasta 1000 caracteres. |
| `productos` | arreglo | No | Hasta 18 líneas. Obligatorio en tiendas Dropshipping. |
| `tipoEtiqueta` | texto | No | `Sticker` (por defecto) o `Mediana`. |
| `asesor` | texto | No | Hasta 100 caracteres. |
| `origen` | objeto | No | Origen distinto al de tu tienda. |

!!! note "Campos que LogiGho llena por ti"
    No envíes `seguro`, `estado`, `idCarga`, totales ni fechas. LogiGho los fija y un campo así responde `400 CAMPO_NO_PERMITIDO`. El seguro siempre se aplica.

### `destinatario`

| Campo | Tipo | Obligatorio | Reglas |
|---|---|---|---|
| `nombres` | texto | Sí | Hasta 100 caracteres. |
| `apellidos` | texto | Sí | Hasta 100 caracteres. |
| `tipoDocumento` | texto | No | `CC`, `CE`, `NIT`, `PAS` o `TI`. Si falta se asume `CC`. |
| `numeroDocumento` | texto | Sí | Solo dígitos, hasta 30, y no puede ser 0. |
| `telefono` | texto | Sí | Celular de 10 dígitos (`3XXXXXXXXX`) o fijo de 7 o 10. Admite `+57`, espacios y guiones. |
| `correo` | texto | No | Hasta 200 caracteres. |
| `direccion` | texto | Sí | Hasta 300 caracteres. |
| `ciudad` | texto | Sí | Código DANE de 8 dígitos, por ejemplo `05001000`. Uno de 5 dígitos se completa con `000`. |
<!-- discrepancia: ValidadorGuia.cs comenta "Documento: opcional", pero ReglasTransportadora.Predeterminadas fija DocumentoObligatorio = true para todas, y contrato-pedidos.md y el OpenAPI del front lo marcan obligatorio. Se documenta como obligatorio. -->

La ciudad debe tener cobertura de la transportadora elegida. Si no, responde `422 CIUDAD_SIN_COBERTURA`.

### `origen` (opcional)

| Campo | Reglas |
|---|---|
| `ciudad` | DANE de 8 dígitos. Va junto con `direccion`: las dos o ninguna. |
| `direccion` | Hasta 300 caracteres. |
| `telefono` | Opcional. Celular de 10 dígitos o fijo de 7 o 10. |

Sin `origen`, se usa el de tu tienda (o el del proveedor en Dropshipping). Si no hay ninguno, responde `422 ORIGEN_NO_CONFIGURADO`.

### `productos[i]`

| Campo | Tipo | Obligatorio | Reglas |
|---|---|---|---|
| `idProducto` | entero | Sí | Mayor que 0. Debe poder usarlo tu tienda (`403 PRODUCTO_NO_PERMITIDO`). |
| `cantidad` | entero | Sí | Mayor que 0. |
| `precioUnitario` | entero (COP) | Sí | 0 o más. |

No repitas `idProducto`: suma las cantidades en una sola línea. Todos los productos deben ser del mismo proveedor (`422 PRODUCTOS_DE_VARIOS_PROVEEDORES`).

### Contraentrega: recaudo y valor declarado

Son dos cosas distintas y se envían por separado:

- `valorDeclarado`: lo que vale el paquete para el seguro.
- `totalRecaudo`: lo que paga el destinatario al recibir.

Reglas:

- `aplicaRecaudo: true` exige `totalRecaudo` mayor que 0.
- `aplicaRecaudo: false` exige `totalRecaudo` ausente o 0.
- `aplicaRecaudo` es obligatorio. El texto `"true"` es un error de tipo.
- El recaudo puede ser distinto del valor declarado.
- Si algo no cumple, responde `400 RECAUDO_INVALIDO`.

### Peso y medidas

- Se factura el **peso entero más cercano, con mínimo 1 kg** (1,2 pasa a 1; 1,5 pasa a 2).
- Largo, ancho y alto: mínimo 1 cm.

### Reglas por transportadora

Valores iniciales; LogiGho puede ajustarlos sin avisar en esta página. Si te pasas, la API rechaza el pedido e indica el máximo. Nunca recorta tus textos.

| Tema | Interrapidísimo | Envía | TCC | Servientrega |
|---|---|---|---|---|
| Contraentrega | Sí | Sí | Sí | Sí |
| Valor declarado | 45 000 a 7 117 500 | 45 000 a 9 999 999 | 45 000 o más | 45 000 o más |
| Recaudo máximo | Con contraentrega debe estar entre 45 000 y 7 117 500 | 999 999 | Sin tope conocido | Sin tope conocido |
| Peso facturable | Sin rango conocido | 1 a 8 kg | Sin rango conocido | Sin rango conocido |
| Reclamar en oficina (`tipoEntrega` 2) | Sí | No | No | No |
| Nombre completo (nombres + apellidos) | — | 50 | 60 | — |
| Documento | — | — | 10 dígitos | — |
| `direccion` | — | 100 | 50 | — |
| `diceContener` | — | 50 | 250 | 50 |
| `observaciones` | — | 50 | 250 | 60 |

!!! note "Interrapidísimo con contraentrega"
    A Interrapidísimo le llega el `totalRecaudo` como su valor declarado. Por eso el valor asegurado en esa transportadora queda igual al monto a recaudar.

!!! note "Si la transportadora tarda"
    Envía, TCC y Servientrega pueden dejar un pedido en estado `INCIERTA` si no responden a tiempo. Ver [Estados](estados.md).

### Ejemplo con contraentrega

```bash
curl -X POST "{{BASE_URL}}/v1/pedidos" \
  -H "Authorization: Bearer $TOKEN" \
  -H "x-api-key: $API_KEY" \
  -H "Idempotency-Key: orden-10045-v1" \
  -H "Content-Type: application/json" \
  -d '{
    "referencia": "ORD-10045",
    "tiendaId": 9001,
    "transportadora": "INTERRAPIDISIMO",
    "destinatario": {
      "nombres": "Ana Maria",
      "apellidos": "Prueba",
      "tipoDocumento": "CC",
      "numeroDocumento": "1020304050",
      "telefono": "3001234567",
      "correo": "ana@example.com",
      "direccion": "Calle 10 # 20-30 Apto 502",
      "ciudad": "05001000"
    },
    "peso": 2,
    "largo": 20, "ancho": 15, "alto": 10,
    "valorDeclarado": 60000,
    "aplicaRecaudo": true,
    "totalRecaudo": 85000,
    "tipoEntrega": 1,
    "diceContener": "Camiseta (2 unidades), Gorra (1 unidad)",
    "productos": [
      { "idProducto": 9901, "cantidad": 2, "precioUnitario": 15000 },
      { "idProducto": 9902, "cantidad": 1, "precioUnitario": 30000 }
    ],
    "tipoEtiqueta": "Sticker"
  }'
```

### Ejemplo sin contraentrega (mínimo)

```json
{
  "tiendaId": 9001,
  "transportadora": "ENVIA",
  "destinatario": {
    "nombres": "Luis",
    "apellidos": "Gomez",
    "numeroDocumento": "1020304050",
    "telefono": "3151112233",
    "direccion": "Carrera 50 # 10-20",
    "ciudad": "05001000"
  },
  "peso": 1.5,
  "largo": 20, "ancho": 15, "alto": 10,
  "valorDeclarado": 60000,
  "aplicaRecaudo": false
}
```

### Respuestas

| HTTP | Cuándo |
|---|---|
| `201 Created` | La guía quedó creada. Trae `Location` y `numeroGuia`. |
| `202 Accepted` | Aceptado, aún en proceso. Consulta `GET /v1/pedidos/{id}` con pausas. |
| `200 OK` | Repetiste la misma `Idempotency-Key` con el mismo cuerpo: es el mismo pedido. |
| `400` | Cuerpo inválido (`VALIDACION`, `RECAUDO_INVALIDO`, `CAMPO_NO_PERMITIDO`, `CONTRAENTREGA_NO_DISPONIBLE`). Trae `errores[]`. |
| `401` / `403` | Autenticación o permisos. |
| `409` | `SOLICITUD_EN_CURSO`: ese pedido aún se procesa. |
| `413` | El cuerpo pasa de 64 KB. |
| `422` | Regla de negocio o rechazo de la transportadora. |
| `429` | `LIMITE_DIARIO_ALCANZADO`. |
| `503` | `TRANSPORTADORA_NO_DISPONIBLE` o `CUPO_NO_DISPONIBLE`. |

La API espera unos segundos a que la guía quede lista antes de responder. Si no alcanza, responde `202`.

Respuesta `201`:

```json
{
  "solicitudId": "3f2a9c1e7b6d4a0f8c5e2d1b9a7c4e60",
  "estado": "CREADA",
  "transportadora": "INTERRAPIDISIMO",
  "tiendaId": 9001,
  "numeroGuia": "240064291370",
  "totalRecaudo": 85000,
  "recibidaEn": "2026-12-02T15:30:40.120Z",
  "creadaEn": "2026-12-02T15:30:45.310Z",
  "motivo": null,
  "urlGuia": "https://.../guias-pdf/interrapidisimo/240064291370.pdf",
  "etiquetaLista": false
}
```

| Campo | Significado |
|---|---|
| `solicitudId` | Identificador del pedido. Guárdalo. |
| `estado` | Ver [Estados](estados.md). |
| `numeroGuia` | Número de guía. Es `null` mientras no exista. |
| `totalRecaudo` | Lo que se cobra al destinatario (0 sin contraentrega). |
| `recibidaEn`, `creadaEn` | Fechas UTC. `creadaEn` es `null` hasta que exista la guía. |
| `motivo` | Solo si el estado es `FALLIDA`: por qué falló. |
| `urlGuia` | Dirección del PDF de la etiqueta. Aparece cuando hay guía. |
| `etiquetaLista` | `true` cuando el PDF ya está subido. Mientras sea `false`, `urlGuia` todavía no abre. |
<!-- discrepancia: PedidosEndpoints.Describir devuelve urlGuia y etiquetaLista; el OpenAPI del front (openapi.ts, esquema Pedido) no los lista. Gana el código. -->

Si la transportadora rechaza la guía durante la espera, la respuesta es `422 TRANSPORTADORA_RECHAZO` con el motivo y el `solicitudId`.

## Consultar un pedido

`GET /v1/pedidos/{id}`

Devuelve el mismo objeto de arriba. `{id}` puede ser el `solicitudId` o el número de guía.

```bash
curl "{{BASE_URL}}/v1/pedidos/3f2a9c1e7b6d4a0f8c5e2d1b9a7c4e60" \
  -H "Authorization: Bearer $TOKEN" -H "x-api-key: $API_KEY"
```

- `200`: el pedido.
- `404 PEDIDO_NO_ENCONTRADO`: no existe o es de otra cuenta. Las dos situaciones responden igual.

## Listar pedidos

`GET /v1/pedidos`

Lista los pedidos de las tiendas de tu cuenta. Los parámetros son tolerantes: un valor inválido se ignora y **nunca da 400**.

| Parámetro | Regla |
|---|---|
| `page` | Entero mayor que 0. Por defecto 1. |
| `pageSize` | Entero mayor que 0, máximo 500. Por defecto 100. |
| `fechaDesde`, `fechaHasta` | `AAAA-MM-DD`, en UTC. `fechaHasta` incluye todo ese día. |
| `estado`, `transportadora` | Igualdad exacta, sensible a mayúsculas. |
| `numeroGuia` (o `numeropreenvio`) | Número de guía. Si vienen los dos, gana `numeropreenvio`. |
| `telefono` | Teléfono del destinatario. |
| `idTienda`, `nombreTienda` | Deben ser de tu cuenta (`403 TIENDA_NO_PERMITIDA` si no). Sin ellos salen todas tus tiendas. |

Respuesta `200` (nombres en PascalCase):

```json
{
  "Error": false,
  "Mensaje": null,
  "NumeroPaginas": 3,
  "TotalRegistros": 240,
  "Resultado": [
    { "Numeropreenvio": "240064291370", "Estado": "Creado", "Transportadora": "INTERRAPIDISIMO", "NombreTienda": "Mi tienda" }
  ]
}
```

- Los campos de cada pedido en `Resultado` los configura LogiGho para tu cuenta. Sus nombres pueden llevar espacios y tildes. El ejemplo es ilustrativo.
- El orden es del más reciente al más antiguo y estable entre páginas.
- Las fechas salen en ISO 8601 UTC con tres decimales.
- Un pedido recién aceptado puede no aparecer todavía en la lista. Usa `GET /v1/pedidos/{id}`.
- Errores: `403 TIENDA_NO_PERMITIDA`, `500 CAMPOS_NO_CONFIGURADOS` (configuración de LogiGho: contacta a soporte) y `503 CONSULTA_DEMORADA` (búsqueda demasiado grande; trae `Retry-After: 5`; acótala con menos días o más filtros).
<!-- discrepancia: el campo "estado" de la lista es el Estado que guarda la plataforma (p. ej. Creado, Anulada, Entregada, texto propio de cada transportadora), no el estado de la solicitud (CREADA, ANULADA...). Ver estados.md. -->

## Anular un pedido

`POST /v1/pedidos/{id}/anulacion` (permiso `guias:anular`)

Cuerpo opcional, de hasta 4 KB: `{ "comentario": "motivo" }` (hasta 250 caracteres). Sin cuerpo, `{}` o comentario vacío significa sin comentario.

```bash
curl -X POST "{{BASE_URL}}/v1/pedidos/3f2a9c1e7b6d4a0f8c5e2d1b9a7c4e60/anulacion" \
  -H "Authorization: Bearer $TOKEN" -H "x-api-key: $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"comentario": "El cliente canceló la compra"}'
```

Respuesta `200`:

```json
{
  "solicitudId": "3f2a9c1e7b6d4a0f8c5e2d1b9a7c4e60",
  "estado": "ANULADA",
  "resultado": "anulado",
  "anuladaEnTransportadora": false,
  "mensaje": "El pedido quedó anulado en LogiGho."
}
```

Con **D2E**, si D2E ya recibió el paquete en su bodega y todavía no lo movió, la guía no se anula: pasa a devolución en D2E y en LogiGho y se cobra la devolución. El cupo no se libera. Respuesta `200`:

```json
{
  "solicitudId": "3f2a9c1e7b6d4a0f8c5e2d1b9a7c4e60",
  "estado": "Devolución ratificada",
  "resultado": "devolucion",
  "anuladaEnTransportadora": true,
  "mensaje": "D2E ya había recibido el paquete: la guía pasó a devolución y se cobra el flete de devolución."
}
```

- Anular dos veces responde `200` igual que la primera. Es seguro repetir.
- `anuladaEnTransportadora: false` significa que el pedido quedó anulado en LogiGho pero la transportadora no ofrece anulación por servicio. `true` significa que la transportadora también confirmó.
- Al anular, el cupo reservado se libera una sola vez.

| HTTP | `codigo` | Qué hacer |
|---|---|---|
| `400` | `VALIDACION` | El cuerpo no es un objeto JSON válido o el comentario pasa de 250 caracteres. |
| `404` | `PEDIDO_NO_ENCONTRADO` | Revisa el id. |
| `409` | `PEDIDO_NO_ANULABLE` | Mira el campo `motivo` (tabla en [Estados](estados.md)). |
| `409` | `REFERENCIA_AMBIGUA` | El número de guía corresponde a más de un pedido tuyo. Anula con el `solicitudId`. |
| `503` | `TRANSPORTADORA_NO_DISPONIBLE` | La transportadora no respondió la consulta de estado. Intenta en unos minutos. |

## Etiqueta de una guía

`GET /v1/guias/{numero}/etiqueta[?formato=sticker|mediana]`

La etiqueta se genera en segundo plano, en el formato que elegiste al crear el pedido (`tipoEtiqueta`).

- `200`: `{ "numeroGuia": "...", "formato": "sticker", "estado": "LISTA", "url": "https://..." }`.
- `202`: `{ "numeroGuia": "...", "formato": "sticker", "estado": "PENDIENTE" }` con `Retry-After: 15`. Espera y vuelve a preguntar.
- `404 GUIA_NO_ENCONTRADA`; `409 GUIA_NO_DISPONIBLE` (solo las guías `CREADA` tienen etiqueta); `422 ETIQUETA_FORMATO_NO_DISPONIBLE` (pediste el otro formato); `400 VALIDACION` (`formato` debe ser `sticker` o `mediana`).

## Tiendas y transportadoras

`GET /v1/tiendas`:

```json
{ "tiendas": [ { "idTienda": 9001, "nombre": "Mi tienda", "transportadoras": ["ENVIA", "INTERRAPIDISIMO"], "soloConsulta": false } ] }
```

`GET /v1/transportadoras`:

```json
{ "transportadoras": ["ENVIA", "INTERRAPIDISIMO", "SERVIENTREGA", "TCC"] }
```

Es la forma de saber qué `tiendaId` y qué transportadoras puedes enviar. En una tienda con `soloConsulta: true` puedes ver los pedidos, pero no crear guías (`403 TIENDA_SOLO_CONSULTA`).

## Saldo y cupo

`GET /v1/cupo[?tiendaId=]` (permiso `cupo:leer`):

```json
{
  "tiendas": [
    { "tiendaId": 9001, "nombre": "Mi tienda", "saldoWallet": 500000, "cupo": 200000, "sinLiquidar": 50000, "reservado": 85000, "saldoDisponible": 565000 }
  ]
}
```

Dinero en pesos enteros. `saldoDisponible` es lo que puedes usar hoy para crear guías. Una tienda ajena responde `404 TIENDA_NO_ENCONTRADA`.

`GET /v1/cupo/movimientos?tiendaId=&cursor=&limite=`: movimientos del saldo, del más reciente al más antiguo, sin datos personales. `tiendaId` es obligatorio. Ver [paginación](limites-y-paginacion.md).

```json
{
  "tiendaId": 9001,
  "movimientos": [
    { "id": "...", "fecha": "2026-12-02T15:30:40Z", "tipo": "Reserva", "monto": -85000, "solicitudId": "...", "numeroGuia": null, "origen": null, "reservadoDespues": 85000, "disponibleDespues": 565000, "motivo": null }
  ],
  "siguienteCursor": null
}
```
<!-- discrepancia: la spec 038 (spec.md P14) describe GET /v1/cupo con otros campos (modo, aplicacion, base, utilizacion...); gana el código (CupoEndpoints.cs). Los valores posibles de "tipo" no están enumerados aquí; el ejemplo es ilustrativo. -->

## Lotes

`POST /v1/lotes` crea varios pedidos en una llamada. El cuerpo es `{ "pedidos": [ ... ] }`: cada elemento es un pedido igual al de `POST /v1/pedidos` más su propia `idempotencyKey`.

- El lote es **parcial**: un pedido inválido no tumba a los demás.
- Tope de 1 MB por llamada y, por defecto, 50 pedidos por lote (se puede ajustar por cuenta). Si te pasas: `422 LOTE_DEMASIADO_GRANDE` con `maximo` y `recibidas`.
- Respuesta `202` con `loteId`, `total`, `aceptadas`, `rechazadas` y `guias[]`. Cada elemento trae `indice`, `idempotencyKey`, `estado` (`ACEPTADA` o `RECHAZADA`), `solicitudId` o, si fue rechazado, `rechazoId`, `codigo`, `campo` y `mensaje`.
- Los pedidos de un lote nunca se crean en línea: se procesan en segundo plano.
- `GET /v1/lotes/{id}` devuelve lo mismo con el `resultado` de cada pedido aceptado y un `progreso` (`creadas`, `fallidas`, `inciertas`, `enProceso`, `terminado`). `404 LOTE_NO_ENCONTRADO` si no existe o no es tuyo.
- Reenviar el mismo lote es seguro: los pedidos ya aceptados devuelven su misma solicitud.
<!-- discrepancia: la spec 038 y la documentación del portal no decidieron publicar /v1/lotes ("decidir si se publica en el portal"), y el OpenAPI del front lo deja fuera. Se documenta porque existe en el código; confirmar con Iker si va en la documentación pública. -->
<!-- discrepancia: el código también expone POST /v1/guias, GET /v1/solicitudes/{id} (versión anterior sin contraentrega). Se omiten aquí a propósito; usa /v1/pedidos. -->
<!-- discrepancia: transportadora D2E se reconoce en el validador, pero no tiene integración; no se documenta como soportada. -->
