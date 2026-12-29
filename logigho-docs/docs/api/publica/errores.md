# Errores

La API responde los errores con el formato estándar **Problem Details** (RFC 9457), con tipo de contenido `application/problem+json`.

## Formato

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "Solicitud inválida",
  "status": 400,
  "detail": "El body tiene campos inválidos; corrige los indicados.",
  "codigo": "VALIDACION",
  "traceId": "00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-00",
  "errores": [
    { "campo": "destinatario.telefono", "codigo": "VALOR_INVALIDO", "mensaje": "«destinatario.telefono» no es válido: celular de 10 dígitos (3XXXXXXXXX) o fijo de 7 o 10 dígitos; puede llevar +57, espacios o guiones." },
    { "campo": "productos[1].precioUnitario", "codigo": "CAMPO_REQUERIDO", "mensaje": "«productos[1].precioUnitario» es obligatorio." }
  ]
}
```

| Campo | Significado |
|---|---|
| `status` | Código HTTP. |
| `title`, `detail` | Texto para una persona. Puede cambiar. **No programes contra él.** |
| `codigo` | Código estable. Programa contra este campo. |
| `traceId` | Identificador de la llamada. **Guárdalo:** es lo que pide soporte para ubicarla. |
| `errores[]` | Solo en errores de validación (`400`): todos los campos con problema, juntos. |
| `motivo` | Solo en `409 PEDIDO_NO_ANULABLE`. |
| `solicitudId` | En `409 SOLICITUD_EN_CURSO` y `422 TRANSPORTADORA_RECHAZO`. |

Los errores nunca incluyen datos internos ni respuestas crudas de la transportadora.

Cada elemento de `errores[]` trae `campo` (ruta del campo, como `productos[1].cantidad`), `codigo` y `mensaje`. Los códigos por campo son:

| `codigo` del campo | Significado |
|---|---|
| `CAMPO_REQUERIDO` | Falta un campo obligatorio. |
| `VALOR_INVALIDO` | El valor no cumple formato, rango o catálogo. |
| `TIPO_INVALIDO` | Tipo JSON equivocado (texto donde va un número). |
| `CAMPO_NO_PERMITIDO` | El campo no existe en el contrato o lo fija LogiGho. |
| `RECAUDO_INVALIDO` | `totalRecaudo` inválido o incoherente con `aplicaRecaudo`. |
| `CONTRAENTREGA_NO_DISPONIBLE` | La transportadora no admite contraentrega. |
| `RECAUDO_DISTINTO_DECLARADO` | Hoy apagado; solo aplicaría si LogiGho lo enciende para una transportadora. |

!!! note "Errores antes de llegar al API"
    Las comprobaciones del API Gateway (llave de uso ausente o incorrecta, token inválido o límite de peticiones) pueden responder con un cuerpo propio, por ejemplo `{"message": "Forbidden"}`, sin `codigo` ni `traceId`. Revisa el código HTTP primero.
<!-- discrepancia: no hay código en el repo para el formato de las respuestas del API Gateway (authorizer, x-api-key, throttling); se afirma como comportamiento esperado de API Gateway (hipótesis), a verificar en PreProd. -->

## Códigos

### Autenticación y permisos

| HTTP | `codigo` | Qué pasó | Qué hacer |
|---|---|---|---|
| 401 | `NO_AUTENTICADO` | Token ausente, vencido o sin cliente. | Pide un token nuevo y repite. |
| 403 | `CLIENTE_NO_REGISTRADO` | Tu cuenta no está habilitada. | Contacta a LogiGho. |
| 403 | `CLIENTE_BLOQUEADO` | Tu cuenta está bloqueada o suspendida. | Contacta a LogiGho. |
| 403 | `SCOPE_INSUFICIENTE` | El token no tiene el permiso del endpoint. | Usa una aplicación con ese permiso. |
| 403 | `IP_NO_PERMITIDA` | La IP de origen no está permitida. | Llama desde un servidor permitido o pide agregar la IP. |
| 403 | `TIENDA_NO_PERMITIDA` | La tienda no es de tu cuenta, o no tiene cupo configurado. | Usa una tienda de `GET /v1/tiendas`. |
| 403 | `TIENDA_SOLO_CONSULTA` | Tu aplicación solo puede consultar esa tienda. | Usa una tienda con `soloConsulta: false` en `GET /v1/tiendas`. |
| 403 | `TRANSPORTADORA_NO_PERMITIDA` | Tu cuenta no tiene esa transportadora. | Elige otra o pídela a LogiGho. |
| 403 | `PRODUCTO_NO_PERMITIDO` | Un producto no está disponible para la tienda. | Revisa los productos. |
| 403 | `CUPO_SUSPENDIDO` | El cupo de la tienda está suspendido. | Contacta a LogiGho. |
| 403 | `TIENDA_BLOQUEADA` | La tienda está bloqueada para crear guías por la API. | Usa otra tienda o contacta a LogiGho. |

### Validación

| HTTP | `codigo` | Qué pasó | Qué hacer |
|---|---|---|---|
| 400 | `VALIDACION` | Falta un dato, o formato, rango o largo inválido. Trae `errores[]`. | Corrige los campos y reenvía. Incluye `Idempotency-Key` ausente. |
| 400 | `RECAUDO_INVALIDO` | `totalRecaudo` negativo, no entero, desmedido o incoherente con `aplicaRecaudo`. | Corrige el recaudo. |
| 400 | `CAMPO_NO_PERMITIDO` | Enviaste un campo que no existe o que fija LogiGho. | Quítalo. |
| 400 | `CONTRAENTREGA_NO_DISPONIBLE` | La transportadora no admite contraentrega. | Usa otra o envía sin contraentrega. |
| 413 | `VALIDACION` | El cuerpo es demasiado grande (64 KB en pedidos, 1 MB en lotes). | Reduce el cuerpo. |

### Reglas de negocio

| HTTP | `codigo` | Qué pasó | Qué hacer |
|---|---|---|---|
| 422 | `CIUDAD_SIN_COBERTURA` | La transportadora no llega a esa ciudad. | Cambia de transportadora o revisa el código DANE. |
| 422 | `PRODUCTOS_REQUERIDOS` | La tienda exige indicar productos. | Agrega `productos`. |
| 422 | `PRODUCTOS_DE_VARIOS_PROVEEDORES` | Los productos son de proveedores distintos. | Separa el pedido por proveedor. |
| 422 | `ORIGEN_NO_CONFIGURADO` | No hay origen para la tienda ni en el pedido. | Envía `origen` o pide configurarlo. |
| 422 | `CUPO_INSUFICIENTE` | El cupo disponible no alcanza. Trae `disponible` y `requerido`. | Consulta `GET /v1/cupo`; espera a tener saldo. |
| 422 | `CUPO_TARIFA_NO_RESUELTA` | No se pudo calcular el costo (falta tarifa para la ruta). | Prueba otra transportadora o contacta a soporte con el `traceId`. |
| 422 | `TRANSPORTADORA_RECHAZO` | La transportadora rechazó la guía; `detail` resume el motivo. | Corrige lo indicado o prueba otra transportadora. |
| 422 | `IDEMPOTENCY_CONFLICTO` | Misma `Idempotency-Key` con otro cuerpo. | Usa una clave nueva. |
| 422 | `LOTE_DEMASIADO_GRANDE` | El lote pasa del máximo. Trae `maximo` y `recibidas`. | Divide el lote. |
| 422 | `ETIQUETA_FORMATO_NO_DISPONIBLE` | Pediste el formato de etiqueta que no se generó. | Pide el formato con que creaste el pedido. |
| 429 | `LIMITE_DIARIO_ALCANZADO` | Llegaste al límite diario de guías. | Espera al día siguiente o pide ajustar el límite. |

### Recursos y estado

| HTTP | `codigo` | Qué pasó | Qué hacer |
|---|---|---|---|
| 404 | `PEDIDO_NO_ENCONTRADO` | No existe o es de otra cuenta. | Revisa el id. |
| 404 | `SOLICITUD_NO_ENCONTRADA`, `GUIA_NO_ENCONTRADA`, `LOTE_NO_ENCONTRADO`, `TIENDA_NO_ENCONTRADA` | El recurso no existe o no es tuyo. | Revisa el identificador. |
| 409 | `SOLICITUD_EN_CURSO` | Ese pedido todavía se procesa. | Consúltalo; no lo reenvíes con otra clave. |
| 409 | `PEDIDO_NO_ANULABLE` | No se puede anular. Trae `motivo`. | Ver [Estados](estados.md). |
| 409 | `REFERENCIA_AMBIGUA` | El número de guía coincide con más de un pedido tuyo. | Usa el `solicitudId`. |
| 400 | `NOVEDAD_REQUIERE_NUEVO_DESTINO` | La novedad o la redirección exigen nuevo destinatario, dirección, ciudad y teléfono. | Envía `nuevoDestino` completo. Ver [Novedades](novedades.md). |
| 409 | `GUIA_SIN_NOVEDAD` | La transportadora no reporta una novedad vigente. | Nada que solucionar. |
| 409 | `GESTION_NO_DISPONIBLE` | La transportadora aún no recibe soluciones por servicio. | Envía `tipo: "comentario"`. |
| 409 | `GESTION_EN_CURSO` | Una gestión igual se está enviando. | Espera unos segundos y consulta la novedad. |
| 422 | `GESTION_RECHAZADA` | La transportadora rechazó la gestión; trae `mensajeTransportadora`. | Corrige según el mensaje. |
| 409 | `GUIA_NO_DISPONIBLE` | La guía no está `CREADA`, no tiene etiqueta. | Revisa el estado del pedido. |

### Disponibilidad y errores del servidor

| HTTP | `codigo` | Qué pasó | Qué hacer |
|---|---|---|---|
| 503 | `TRANSPORTADORA_NO_DISPONIBLE` | La transportadora no responde o falla. | Reintenta con espera creciente y la misma clave. |
| 503 | `CUPO_NO_DISPONIBLE` | No se pudo calcular el cupo ahora. | Reintenta en unos segundos. |
| 503 | `CONSULTA_DEMORADA` | La consulta superó el tiempo máximo. Trae `Retry-After`. | Acota la búsqueda o baja `limite`, y reintenta. |
| 500 | `CAMPOS_NO_CONFIGURADOS` | La lista de pedidos no está configurada para tu cuenta. | Contacta a soporte con el `traceId`. |
| 500 | `ERROR_INTERNO` | Falla inesperada de LogiGho. | Reintenta con la misma clave; si persiste, contacta a soporte con el `traceId`. |

## Qué reintentar

| Tipo | ¿Reintentar? |
|---|---|
| `400`, `403`, `404`, `409 PEDIDO_NO_ANULABLE`, `422` | No, hasta corregir la causa. |
| `401` | Sí, con un token nuevo. |
| `409 SOLICITUD_EN_CURSO` y `202` | No reenvíes: consulta el pedido. |
| `429` | Sí, más tarde. |
| `500` y `503` | Sí, con espera creciente. En creación, con la misma `Idempotency-Key`. |

Ver [Idempotencia y reintentos](idempotencia-y-reintentos.md).
<!-- discrepancia: los códigos ACTUA_COMO_NO_AUTORIZADO, ACTUA_COMO_REQUERIDO, USUARIO_NO_REGISTRADO y USUARIO_BLOQUEADO existen en CodigosError.cs pero son de la delegación del servidor MCP; son internos (MCP no se publica a externos). RECAUDO_DISTINTO_DECLARADO está apagado por defecto. La spec 038 listaba 429 sin código de la API para el límite del plan de uso. -->
