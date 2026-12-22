---

## Autor: Santiago

Fecha creacion: 2026-12-16
Estado: desarrollo (PreProd)

# API de Logi

**Lambda:** [ApiLambdaLogiAsistente](../backend/lambdas-python/logi/ApiLambdaLogiAsistente.md)
**Auth:** Requerida (autorizador Cognito)
**Rol:** cualquier sesión; el saldo es por persona

Todas las respuestas llevan `Access-Control-Allow-Origin: *` y `Cache-Control: no-store`.

---

## GET /logi/saldo

Devuelve lo que le queda a la persona. Si es su primera vez y hay saldo de bienvenida, crea la cuenta.

### Exitoso `200 OK`

```json
{ "tokens": 29667, "maximo": 1000000, "caracteres": 1844 }
```

`caracteres` se conserva por compatibilidad, pero **ya no se descuenta**: la voz se paga con `tokens` (ver [Cómo cobra](../backend/lambdas-python/logi/ApiLambdaLogiAsistente.md#como-cobra)). El front no muestra este número.

---

## POST /logi/conversar

```json
{ "texto": "¿Qué puedes hacer?", "turno": "<uuid>", "idioma": "es" }
```

| Campo | Tipo | Requerido | Descripción |
|---|---|---|---|
| `texto` | `string` | Sí | De 1 a 300 caracteres |
| `turno` | `uuid` | Sí | Lo crea el front. Repetirlo con el mismo texto no vuelve a cobrar |
| `idioma` | `string` | No | `es` (por defecto), `en` o `pt` |

### Exitoso `200 OK`

```json
{ "respuesta": "…", "uso": 111, "turno": "<uuid>" }
```

---

## POST /logi/voz

Tres formas, siempre con `turno` e `idioma` opcional:

| Cuerpo | Qué lee |
|---|---|
| `{ "turno" }` | La respuesta de ese turno de conversación |
| `{ "turno", "texto" }` | Un texto del front (hasta 3000 caracteres) |
| `{ "turno", "frase" }` | Una frase fija: `muestra` o `sin_permiso` |

`frase` y `texto` no van juntos.

### Exitoso `200 OK`

```json
{ "audioBase64": "…", "tipo": "audio/mpeg" }
```

---

## Errores

| Código | Cuándo |
|---|---|
| `400` | Cuerpo que no es JSON válido, campo fuera de rango o cuerpo demasiado grande |
| `401` | Sin sesión de Cognito |
| `402` | Sin saldo de tokens (para conversar o para la voz) |
| `403` | La cuenta no existe y no le corresponde saldo de bienvenida |
| `404` | Ruta o método que no es de Logi |
| `409` | Turno ya usado, todavía en curso o que falló |
| `422` | Nada que leer en voz alta, o texto demasiado largo |
| `502` | Gemini o ElevenLabs no respondieron (no se cobra) |
| `503` | Falta configuración, no hay base de datos o dos peticiones del mismo turno chocaron |

---

## Historial de cambios

| Fecha | Autor | Cambio |
|---|---|---|
| 2026-12-16 | Santiago | Creación de las tres rutas en PreProd |
