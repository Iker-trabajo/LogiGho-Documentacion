# Novedades: gestionar y solucionar

Una **novedad** es un problema que reporta la transportadora al intentar entregar: el destinatario no estaba, la dirección no existe, el cliente ya no quiere el envío… Con estas rutas consultas la novedad vigente de un pedido y le envías a la transportadora un comentario o una solución.

Todas las llamadas llevan `Authorization: Bearer <token>` y `x-api-key`. Ver [Autenticación](autenticacion.md).

| Método y ruta | Para qué | Permiso |
|---|---|---|
| `GET /v1/pedidos/{id}/novedad` | Ver la novedad vigente, qué puedes hacer y las gestiones anteriores | `guias:leer` |
| `POST /v1/pedidos/{id}/novedad/gestiones` | Enviar un comentario o una solución a la transportadora | `novedades:gestionar` |

- `{id}` es el **número de guía** (solo dígitos) o el `solicitudId` de un pedido creado por la API.
- Puedes gestionar cualquier guía de **tus tiendas**, aunque se haya creado desde la plataforma de LogiGho. Una guía de otra tienda responde `404`, igual que una que no existe.

!!! info "Transportadoras con servicio"
    Hoy solo **Envía** recibe soluciones por servicio. En las demás puedes dejar un comentario, que queda registrado en LogiGho. Cuando otra transportadora abra el servicio, funcionará con las mismas rutas.

## Ver la novedad

`GET /v1/pedidos/{id}/novedad`

```json
{
  "guia": "34060077209",
  "transportadora": "ENVIA",
  "idTienda": "156822",
  "estadoPedido": "EN NOVEDAD POR APARTADO",
  "consultaTransportadora": "ok",
  "novedad": {
    "codigo": "81",
    "descripcion": "COORDINAR LA ENTREGA",
    "aclaracion": "CANTIDAD DE VISITAS REALIZADAS: 1",
    "fecha": "2026-12-16T13:04:00-05:00",
    "exigeNuevoDestino": false
  },
  "gestionDisponible": true,
  "destinoPedido": { "nombre": "Ana Pérez", "direccion": "Calle 10 # 20-30", "ciudad": "05001000", "ciudadNombre": "MEDELLIN", "telefono": "3001234567" },
  "tiposPermitidos": ["comentario", "reintento", "redireccion", "devolucion"],
  "gestiones": []
}
```

| Campo | Qué significa |
|---|---|
| `consultaTransportadora` | `ok`: la novedad se leyó en la transportadora en este momento. `no_disponible`: la transportadora no respondió y se muestra el último texto conocido. `sin_servicio`: la transportadora no ofrece la consulta. |
| `novedad` | La novedad vigente, o `null` si no hay. |
| `exigeNuevoDestino` | `true` si para solucionarla debes enviar nuevo destinatario, dirección, ciudad y teléfono. |
| `gestionDisponible` | `true` si la transportadora recibe soluciones por servicio. |
| `destinoPedido` | Los datos de entrega actuales de tu pedido (nombre, dirección, ciudad DANE de 8 o `null` si no se pudo resolver, nombre de la ciudad y teléfono). Solo cuando `gestionDisponible` es `true`; si no, `null`. Úsalo para reintentar a la misma dirección cuando la novedad exige nuevo destino. |
| `tiposPermitidos` | Lo que puedes enviar hoy para esta guía. |
| `gestiones` | Las últimas 20 gestiones de la guía, la más reciente primero. No muestra el nuevo destino, solo `conNuevoDestino`. |

## Enviar una gestión

`POST /v1/pedidos/{id}/novedad/gestiones`

Cabeceras: `Content-Type: application/json` e `Idempotency-Key` **opcional**.

```json
{
  "tipo": "redireccion",
  "comentario": "El cliente pide entregar en la oficina",
  "contacto": "Laura",
  "fechaCita": "2026-12-18",
  "nuevoDestino": {
    "nombre": "Juan Pérez",
    "direccion": "Calle 13 # 13-13",
    "ciudad": "11001000",
    "telefono": "3001234567"
  }
}
```

### Tipos

| `tipo` | Qué le pide a la transportadora |
|---|---|
| `comentario` | Solo deja una anotación, la novedad sigue abierta. Ejemplo: «Pendiente llamar a las 3 p. m.». |
| `reintento` | Solucionar: volver a intentar la entrega en la misma dirección, con fecha de cita opcional. |
| `redireccion` | Solucionar: entregar en otra dirección. Siempre exige `nuevoDestino`. |
| `devolucion` | Solucionar: devolver el paquete al remitente. Puede tener costo de flete de devolución. |

### Campos

| Campo | Obligatorio | Reglas |
|---|---|---|
| `tipo` | Sí | Uno de los cuatro de arriba. |
| `comentario` | Solo en `tipo: "comentario"` | De 1 a 200 caracteres. En `reintento`, `redireccion` y `devolucion` es opcional: si no lo envías, LogiGho manda un texto por defecto (por ejemplo «Reintentar la entrega al destinatario. Gestionado desde LogiGho.»). |
| `contacto` | Sí | Nombre de quien hace la gestión, de 1 a 15 caracteres. |
| `fechaCita` | No | `AAAA-MM-DD`, entre hoy y 30 días después (hora de Colombia). Solo en `reintento` y `redireccion`. |
| `nuevoDestino.nombre` | Con `nuevoDestino` | De 1 a 50 caracteres. |
| `nuevoDestino.direccion` | Con `nuevoDestino` | De 1 a 50 caracteres. |
| `nuevoDestino.ciudad` | Con `nuevoDestino` | Código DANE de 8 dígitos (uno de 5 se completa con `000`). Debe tener cobertura de la transportadora. |
| `nuevoDestino.telefono` | Con `nuevoDestino` | De 7 a 10 dígitos. |

Un texto más largo se rechaza; LogiGho nunca lo recorta.

### Cuándo se exige el nuevo destino

- Siempre en `redireccion` (entregar en otra dirección).
- En Envía, en `reintento` si la novedad es una de estas. Para reintentar a la misma dirección, envía en `nuevoDestino` los datos actuales del pedido (puedes copiarlos de `destinoPedido`) o los corregidos:

| Código | Novedad |
|---|---|
| 21 | Mercancía debe ser entregada en otra dirección |
| 31 | No conocen destinatario en dirección destino |
| 34 | Dirección destinatario no existe |
| 35 | Destinatario se trasladó |
| 36 | Dirección de destino corresponde a otra ciudad |
| 40 | Guía sin dirección destinatario |
| 44 | Destinatario no conoce al remitente |

La `devolucion` nunca pide dirección en LogiGho: el paquete vuelve al origen de la tienda. Si Envía la rechazara por la novedad, verás su mensaje en un 422 `GESTION_RECHAZADA`.

### Respuestas

`200`: la transportadora aceptó la gestión (`estado: "Aceptada"`) o, si no tiene servicio, el comentario quedó registrado en LogiGho (`estado: "Registrada"`).

```json
{
  "gestion": {
    "id": "6b6a1f0c2e…",
    "guia": "34060077209",
    "tipo": "redireccion",
    "estado": "Aceptada",
    "mensaje": "Envía registró la gestión.",
    "mensajeTransportadora": "Actualizado",
    "enviadaATransportadora": true,
    "creadaEn": "2026-12-16T20:10:00Z"
  }
}
```

| HTTP | `codigo` | Qué pasó | Qué hacer |
|---|---|---|---|
| 400 | `VALIDACION` | Un campo no cumple la regla (`campo` dice cuál). | Corregir y reenviar. |
| 400 | `NOVEDAD_REQUIERE_NUEVO_DESTINO` | La novedad o el tipo exigen nuevo destino y no lo enviaste. | Enviar `nuevoDestino` completo. |
| 404 | `PEDIDO_NO_ENCONTRADO` | La guía no existe o no es de tus tiendas. | Revisar el número. |
| 409 | `REFERENCIA_AMBIGUA` | El número coincide con más de un pedido. | Usar el `solicitudId`. |
| 409 | `GUIA_SIN_NOVEDAD` | La transportadora no reporta una novedad vigente. | Nada que solucionar. |
| 409 | `GESTION_NO_DISPONIBLE` | La transportadora aún no recibe soluciones por servicio. | Enviar `tipo: "comentario"`. |
| 409 | `GESTION_EN_CURSO` | Una gestión igual se está enviando ahora. | Esperar unos segundos y consultar el `GET`. |
| 422 | `IDEMPOTENCY_CONFLICTO` | Repetiste una `Idempotency-Key` con otro cuerpo. | Usar una clave nueva. |
| 422 | `GESTION_RECHAZADA` | La transportadora rechazó la gestión; `mensajeTransportadora` dice por qué. | Corregir según el mensaje. |
| 503 | `TRANSPORTADORA_NO_DISPONIBLE` | La transportadora no respondió. La gestión quedó **rechazada**. | Enviarla de nuevo. |

## Idempotencia

La cabecera `Idempotency-Key` es **opcional**:

- **Con clave:** repetirla devuelve la misma respuesta, sin una segunda llamada a la transportadora.
- **Sin clave:** si envías el mismo cuerpo para la misma guía en menos de 2 minutos, LogiGho devuelve la primera respuesta (salvo que esa primera haya sido rechazada: entonces se envía una nueva).

Ninguna gestión queda «en duda». Si la transportadora no responde, la gestión queda rechazada en el momento y puedes reenviarla. LogiGho nunca la reintenta por su cuenta, para no duplicar anotaciones en la transportadora.
