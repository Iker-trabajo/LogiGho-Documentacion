# Webhooks: avisos automáticos de tus pedidos

Un **webhook** es un aviso automático. Cuando un pedido cambia de estado, LogiGho le manda un mensaje a tu sistema (CRM, bot, n8n, Make, Zapier) o a un canal de Slack o Telegram. Así no consultas el API a cada rato.

!!! info "URL definitiva pendiente"
    `{{BASE_URL}}` es un marcador. LogiGho publicará la dirección definitiva.

!!! warning "Estado de la función"
    Los webhooks están construidos y se prueban en PreProd. Producción está pendiente. Los avisos de cambio de estado dependen de un proceso de detección que LogiGho enciende por separado y hoy está apagado. LogiGho avisará cuando estén disponibles.

Todas las llamadas de gestión llevan `Authorization: Bearer <token>` y `x-api-key`. Ver [Autenticación](autenticacion.md). El permiso es **`webhooks:gestionar`** (en Logi Connect: «Configurar mis webhooks»). Tu aplicación debe pertenecer a una cuenta de Logi Connect; si no, la respuesta es `403 WEBHOOKS_SIN_CUENTA`.

También puedes crear y administrar tus webhooks desde la pantalla **Avisos automáticos** de Logi Connect, en tres pasos: URL, qué te avisamos y probar.

## Endpoints

| Método y ruta | Para qué |
|---|---|
| `GET /v1/webhooks/eventos` | Catálogo de eventos que puedes pedir |
| `POST /v1/webhooks` | Crear un webhook |
| `GET /v1/webhooks` | Listar tus webhooks |
| `GET /v1/webhooks/{id}` | Consultar uno, con su salud de las últimas 24 h |
| `PATCH /v1/webhooks/{id}` | Cambiarlo, pausarlo o reactivarlo |
| `DELETE /v1/webhooks/{id}` | Eliminarlo |
| `POST /v1/webhooks/{id}/prueba` | Mandar un aviso de prueba |
| `POST /v1/webhooks/{id}/rotar-secreto` | Generar un secreto nuevo |
| `GET /v1/webhooks/{id}/entregas` | Ver los intentos de los últimos 30 días |
| `POST /v1/webhooks/{id}/entregas/{entregaId}/reenviar` | Reenviar una entrega |

Las listas responden `{ "items": [], "siguiente": null }`. Manda `siguiente` como `cursor` para la página que sigue.

### Crear un webhook

`POST /v1/webhooks`. `Idempotency-Key` es opcional: si repites la misma clave, responde `200` con el webhook ya creado y **sin** secreto.

```json
{
  "nombre": "Mi CRM",
  "formato": "sistema",
  "url": "https://crm.ejemplo.com/hooks/logigho",
  "eventos": ["*"],
  "filtros": { "tiendas": [], "transportadoras": [], "conRecaudo": null },
  "plantillaMensaje": null,
  "incluirDestinatario": false,
  "incluirDetalleNovedad": false
}
```

| Campo | Qué es |
|---|---|
| `nombre` | Cómo reconoces el webhook. |
| `formato` | `sistema` (por defecto), `slack` o `telegram`. Ver [Slack y Telegram](#slack-y-telegram). |
| `url` | Tu dirección. Solo `https`. |
| `eventos` | Los eventos que quieres, o `["*"]` para todos. Uno que no existe da `400 EVENTO_DESCONOCIDO`. |
| `filtros` | `tiendas`, `transportadoras` y `conRecaudo` (`true` solo contra entrega, `false` solo pago anticipado, `null` ambos). Vacío es sin filtro. Si no mandas tiendas se guardan las de tu aplicación y no se amplían solas. |
| `plantillaMensaje` | Texto de hasta 1000 caracteres con variables (ver abajo). |
| `incluirDestinatario` | `true` agrega nombre, teléfono y dirección del comprador. Necesita que tu cuenta haya aceptado el tratamiento de datos en Logi Connect. |
| `incluirDetalleNovedad` | `true` agrega el motivo de las novedades. |

Responde `201` con `{ "webhook": { … }, "secreto": "whsec_…" }`. **El secreto sale solo esa vez.** Guárdalo como una contraseña.

Un webhook tiene `estado`: `activa`, `pausada` o `pausadaPorFallos` (este último lo pone LogiGho). Para cambiarlo manda `PATCH` con los campos que cambian y `version` (obligatoria). Si otra persona lo cambió antes, responde `409 VERSION_CONFLICTO`: léelo de nuevo y reintenta.

Puedes tener hasta **50 webhooks por cuenta** (`409 LIMITE_WEBHOOKS`). Pueden repetir la misma URL y no cobran cuota de tu plan de uso.

### Probar

`POST /v1/webhooks/{id}/prueba` manda un `webhook.prueba` firmado a tu URL y responde `{ "ok": true, "codigoHttp": 200, "latenciaMs": 140, "error": null }`.

### Errores

| Código HTTP | `codigo` |
|---|---|
| 400 | `URL_NO_PERMITIDA`, `EVENTO_DESCONOCIDO`, `PLANTILLA_INVALIDA`, `DESTINATARIO_NO_HABILITADO`, `VALIDACION` |
| 403 | `TIENDA_NO_PERMITIDA`, `WEBHOOKS_SIN_CUENTA` |
| 404 | `NO_ENCONTRADO` |
| 409 | `VERSION_CONFLICTO`, `LIMITE_WEBHOOKS` |

`TIENDAS_REQUERIDAS` (400) solo sale en Logi Connect, cuando tu cuenta ve todas las tiendas y debes elegir cuáles. Programa contra el campo `codigo`. Ver [Errores](errores.md).

## Eventos

`GET /v1/webhooks/eventos` devuelve `{ "items": [{ "tipo": "…", "descripcion": "…" }] }`.

| Evento | Cuándo llega |
|---|---|
| `pedido.creado` | Se creó la guía del pedido. En las guías creadas por la API sale cuando la etiqueta ya está lista, con `urlEtiqueta` y `etiquetaLista: true`. Si la etiqueta tarda más de 2 minutos sale igual con la URL fija y `etiquetaLista: false`. |
| `pedido.etiqueta_lista` | La etiqueta ya está lista. Siempre trae `urlEtiqueta`. |
| `pedido.estado_actualizado` | El estado cambió. Llega siempre, con cualquier cambio. |
| `pedido.en_transito` | El pedido va en camino. |
| `pedido.con_novedad` | El pedido tiene una novedad. |
| `pedido.entregado` | El pedido fue entregado. |
| `pedido.devolucion` | El pedido va en devolución o ya fue devuelto. |
| `pedido.anulado` | El pedido fue anulado. |
| `pedido.perdido` | La transportadora lo reportó como perdido. |
| `pedido.novedad_detalle` | Llegó el motivo de una novedad. Solo con `incluirDetalleNovedad`. |
| `webhook.prueba` | El aviso de prueba. No hace falta pedirlo. |

Un cambio de estado siempre genera `pedido.estado_actualizado`. Si además el estado tiene categoría (en tránsito, novedad, entregado…) y la categoría cambió, llega también el evento de esa categoría. Contra entrega y pago anticipado no son eventos: se filtran con `conRecaudo`.

!!! note "Cuánto tarda un aviso"
    Los estados vienen de la sincronización con las transportadoras, que corre varias veces al día. Un cambio puede tardar **hasta unas 4 horas** en llegar. Los eventos `pedido.etiqueta_lista` y `pedido.anulado` salen del propio API y llegan al momento. `pedido.creado` de una guía creada por el API llega cuando su etiqueta ya está lista: normalmente **2 o 3 segundos** después de crearla, así que ya trae la dirección de la etiqueta. Si la etiqueta se atrasa, el aviso sale igual, como máximo **unos minutos** después (2 minutos de espera más el siguiente reintento), y trae `etiquetaLista: false` (la dirección llega después en `pedido.etiqueta_lista`).

## Qué recibe tu sistema

Un `POST` con JSON y tres cabeceras:

| Cabecera | Valor |
|---|---|
| `webhook-id` | Igual al `id` del cuerpo. Es único por aviso. |
| `webhook-timestamp` | Segundos Unix. |
| `webhook-signature` | `v1,<firma en base64>`. Mientras rotas el secreto vienen **dos** firmas separadas por un espacio. |

```json
{
  "id": "evt_9f2c41d07a3b4e58b1c6d2e90a7f3c15",
  "tipo": "pedido.entregado",
  "versionApi": "2026-12",
  "creadoEn": "2026-12-11T20:15:03Z",
  "data": {
    "pedido": {
      "guia": "240064296599",
      "idPedido": "675912ab34cd56ef78901234",
      "idOrdenCliente": "A-1001",
      "tiendaId": "9001",
      "tienda": "Tienda de prueba",
      "transportadora": "INTERRAPIDISIMO",
      "estado": { "categoria": "ENTREGADO", "texto": "Entregada" },
      "estadoAnterior": { "categoria": "EN_TRANSITO", "texto": "En reparto" },
      "version": 7,
      "conRecaudo": true,
      "valorRecaudo": 89900,
      "ciudadDestino": "MEDELLIN",
      "departamentoDestino": "ANTIOQUIA",
      "urlEtiqueta": "https://etiquetas.ejemplo.com/240064296599.pdf",
      "fechas": { "creacion": "2026-12-08T14:02:11Z", "despacho": "2026-12-09T09:30:00Z", "entrega": "2026-12-11T20:10:00Z", "devolucion": null }
    }
  }
}
```

- `data.destinatario` (`nombre`, `telefono`, `direccion`) solo viene con `incluirDestinatario` y la aceptación de tu cuenta. No lo registres en tus logs.
- `data.mensaje` solo viene si el webhook tiene `plantillaMensaje`: el texto ya armado.
- `data.novedad` (`fecha`, `subEstado`, `motivo`, `intentosEntrega`) solo viene con `incluirDetalleNovedad` y en avisos de novedad. Interrapidísimo llena los cuatro datos; las demás transportadoras mandan `motivo` y `subEstado`, con `fecha` e `intentosEntrega` en `null`. El motivo de Interrapidísimo puede llegar después del cambio de estado: entonces recibes un `pedido.novedad_detalle`.
- `valorRecaudo` es un entero en pesos.

### Variables del mensaje

`{{destinatario.nombre}}`, `{{destinatario.telefono}}`, `{{guia}}`, `{{estado}}`, `{{transportadora}}`, `{{ciudad}}`, `{{tienda}}`, `{{valorRecaudo}}`, `{{urlEtiqueta}}` y `{{motivoNovedad}}`. Las dos primeras exigen `incluirDestinatario`. `{{motivoNovedad}}` solo se llena en novedades con `incluirDetalleNovedad`. Una variable que no existe da `400 PLANTILLA_INVALIDA`.

## Verificar la firma

LogiGho firma con el estándar **Standard Webhooks**.

1. Toma el cuerpo **tal como llegó**, sin volver a armarlo.
2. Arma el texto `{webhook-id}.{webhook-timestamp}.{cuerpo}`.
3. Calcula `base64(HMAC-SHA256(llave, texto))`. La llave son los bytes del base64 que va después de `whsec_`.
4. Compara con cada firma `v1,…` de la cabecera, en tiempo constante.
5. Rechaza avisos con más de 5 minutos de antigüedad.

```js
const crypto = require("crypto");

function avisoValido(cuerpoCrudo, cabeceras, secreto) {
  const id = cabeceras["webhook-id"];
  const marca = cabeceras["webhook-timestamp"];
  if (!(Math.abs(Date.now() / 1000 - Number(marca)) <= 300)) return false;
  const llave = Buffer.from(secreto.replace("whsec_", ""), "base64");
  const esperada = crypto.createHmac("sha256", llave)
    .update(`${id}.${marca}.${cuerpoCrudo}`).digest("base64");
  return String(cabeceras["webhook-signature"] ?? "").split(" ").some(par => {
    const [version, firma] = par.split(",");
    const a = Buffer.from(firma ?? "");
    const b = Buffer.from(esperada);
    return version === "v1" && a.length === b.length && crypto.timingSafeEqual(a, b);
  });
}
```

`POST /v1/webhooks/{id}/rotar-secreto` responde `{ "secreto": "whsec_…" }`. El secreto anterior vale 24 horas más y cada aviso lleva las dos firmas, para que cambies sin cortar el servicio.

## Entrega, reintentos y duplicados

- Tu sistema debe responder `2xx` en menos de **10 segundos**.
- Si falla, reintentamos a 1 minuto, 5 minutos, 30 minutos, 2 horas, 6 horas y luego cada 24 horas.
- Si respondes `429` con `Retry-After`, esperamos ese tiempo, hasta 1 hora.
- Si respondes `410`, pausamos el webhook al instante.
- Si pasan **3 días** sin una entrega exitosa, el webhook queda `pausadaPorFallos` y te avisamos en Logi Connect. Al reactivarlo reenviamos lo pendiente de los últimos 30 días.
- Solo se aceptan direcciones `https` públicas. Las direcciones privadas y las redirecciones se rechazan.

La entrega es **al menos una vez**: un mismo aviso puede llegar más de una vez. Guarda el `webhook-id` y descarta los repetidos. Si los avisos llegan desordenados, ordénalos por `data.pedido.version`.

`GET /v1/webhooks/{id}/entregas` lista cada intento: `id`, `eventoId`, `tipoEvento`, `guia`, `intento`, `estado` (`ok`, `fallida` o `pendiente`), `codigoHttp`, `latenciaMs`, `error`, `creadaEn` y `proximoIntentoEn`. Se conservan 30 días. Con `POST …/entregas/{entregaId}/reenviar` reenvías una.

## Slack y Telegram

Si no tienes sistema propio, el aviso puede llegar directo a un canal. Elige el `formato`.

**Slack** (`"formato": "slack"`): crea un *Incoming Webhook* en Slack y pega su dirección en `url` (empieza por `https://hooks.slack.com/`). Recibes `{ "text": "mensaje" }`.

```json
{
  "nombre": "Avisos al canal de logística",
  "formato": "slack",
  "url": "https://hooks.slack.com/services/…",
  "eventos": ["pedido.entregado", "pedido.con_novedad"],
  "plantillaMensaje": "Guía {{guia}}: {{estado}} ({{transportadora}})"
}
```

**Telegram** (`"formato": "telegram"`): crea tu propio bot con @BotFather, agrégalo a tu grupo o canal y manda el token del bot y el chat. No lleva `url`. LogiGho llama a `sendMessage` del Bot API con tu bot.

```json
{
  "nombre": "Avisos por Telegram",
  "formato": "telegram",
  "telegram": { "token": "123456789:AA…", "chatId": "-1001234567890" },
  "eventos": ["*"],
  "plantillaMensaje": "Guía {{guia}} · {{estado}}"
}
```

`chatId` es un número (puede ser negativo) o `@micanal` si el canal es público.

Para ambos formatos:

- Si no mandas `plantillaMensaje`, el mensaje es `📦 Guía {{guia}} · {{estado}} · {{transportadora}}`. En Telegram el texto llega hasta 4096 caracteres.
- **No usan el secreto de firma.** Slack y Telegram reciben solo el texto, así que no hace falta rotar el secreto.
- La dirección de Slack y el token de Telegram se guardan cifrados. Al leer el webhook, la `url` de Slack viene enmascarada, `url` es `null` en Telegram y el token nunca vuelve (`telegramChatId` sí).
- En `PATCH`, una `url` de Slack, un `token` o un `chatId` vacíos conservan lo guardado.

## Siguientes pasos

- [Autenticación](autenticacion.md): permisos y token.
- [Errores](errores.md): formato y códigos.
- [Límites y paginación](limites-y-paginacion.md): cómo se pagina con `cursor`.
- [Postman y OpenAPI](postman-y-openapi.md): el OpenAPI incluye los esquemas de webhooks.
<!-- discrepancia: el estado de producción de los webhooks no está confirmado; el backend está en PreProd y el detector de cambios de estado está apagado hasta que Iker lo encienda. -->
