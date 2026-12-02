# Autenticación

La API usa OAuth 2.0 con el flujo **credenciales de cliente** (`client_credentials`). Tu sistema se autentica por sí mismo, sin intervención de una persona.

Cada llamada al API lleva dos cosas:

| Cabecera | Qué es |
|---|---|
| `Authorization: Bearer <access_token>` | El token que obtienes con tus credenciales. |
| `x-api-key: <llave de uso>` | Una llave de uso que LogiGho te entrega junto con las credenciales. El API Gateway la exige además del token. Sin ella la llamada no llega al API. |

!!! info "URL definitiva pendiente"
    `{{TOKEN_URL}}` y `{{BASE_URL}}` son marcadores. LogiGho publicará las direcciones definitivas y te las entregará con tus credenciales.

## Cómo obtener tus credenciales

LogiGho las entrega desde **Logi Connect**, el portal para desarrolladores:

1. Entra a Logi Connect con tu cuenta de LogiGho.
2. Crea una **aplicación**. Primero una de prueba y, cuando todo funcione, una de producción.
3. Elige los permisos de la aplicación: «Solo consultar», «Operar todo» o «Personalizado».
4. Guarda lo que el portal te muestra: **id de cliente**, **llave secreta** y **llave de uso** (`x-api-key`).

!!! warning "La llave secreta no se vuelve a mostrar completa"
    Guárdala en un gestor de secretos o en variables de entorno de tu servidor. No la pegues en el código, en el repositorio, en chats ni en logs. Si la pierdes o se expone, rota la llave desde el portal.
<!-- discrepancia: la forma exacta en que el portal muestra, rota y revoca las llaves no está en el código del API (vive en el portal, ApiLambdaPortal). Esta página resume lo que dice la documentación del front (documentacion.ts); revisar contra el portal antes de publicar. -->

## Pedir un token

```bash
curl -X POST "{{TOKEN_URL}}/oauth2/token" \
  -u "$CLIENT_ID:$CLIENT_SECRET" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=client_credentials"
```

- Las credenciales van como autenticación básica (`Authorization: Basic base64(id:secreto)`).
- El cuerpo es un formulario (`application/x-www-form-urlencoded`), no JSON.
- Puedes enviar `scope` con los permisos que pides, separados por espacio. Pide solo los que tu aplicación tiene.

Respuesta `200`:

```json
{
  "access_token": "eyJraWQiOi...",
  "token_type": "Bearer",
  "expires_in": 3600
}
```

| Campo | Significado |
|---|---|
| `access_token` | Va en `Authorization: Bearer`. No lo escribas en logs. |
| `token_type` | `Bearer`. |
| `expires_in` | Segundos de vigencia. Usa este valor, no supongas una duración fija. |

Errores del servicio de token: `400` si la solicitud no es válida y `401` si el id o la llave secreta son incorrectos.

## Usar el token

```bash
curl "{{BASE_URL}}/v1/pedidos/<solicitudId>" \
  -H "Authorization: Bearer $TOKEN" \
  -H "x-api-key: $API_KEY"
```

### Expiración

- Reutiliza el mismo token hasta poco antes de que venza. Pedir un token en cada llamada es innecesario y lento.
- Calcula el vencimiento con `expires_in` y renueva con un margen (por ejemplo, 30 segundos antes).
- Si una llamada responde `401` con `codigo: NO_AUTENTICADO`, pide un token nuevo y repite la llamada.

## Permisos (scopes)

Cada endpoint exige un permiso. Si el token no lo trae, responde `403` con `codigo: SCOPE_INSUFICIENTE`.

| Permiso | Para qué |
|---|---|
| `guias:crear` | Crear pedidos y lotes. |
| `guias:leer` | Consultar y listar pedidos, descargar etiquetas, ver tiendas y transportadoras. |
| `guias:anular` | Anular pedidos. |
| `cupo:leer` | Ver el saldo y los movimientos de tus tiendas. |

El servicio de token puede mostrar los permisos con un prefijo (por ejemplo `logigho/guias:crear`). El API compara solo el nombre, sin el prefijo.
<!-- discrepancia: el OpenAPI del front (openapi.ts) dice "guias:leer incluye cupo:leer", pero el código (CupoEndpoints.cs) exige el scope cupo:leer en GET /v1/cupo y /v1/cupo/movimientos. Gana el código; las aplicaciones del portal con "Solo consultar" deberían traer ambos (hipótesis, confirmar con ApiLambdaPortal). -->

## Qué más valida el API

Después del token, el API revisa el perfil de tu cuenta. Estos errores no dependen de tu token:

| `codigo` | HTTP | Qué pasó |
|---|---|---|
| `NO_AUTENTICADO` | 401 | La llamada no trae un cliente autenticado. |
| `CLIENTE_NO_REGISTRADO` | 403 | Tu cuenta todavía no está habilitada para usar la API. |
| `CLIENTE_BLOQUEADO` | 403 | Tu cuenta está bloqueada o suspendida. |
| `SCOPE_INSUFICIENTE` | 403 | El token no trae el permiso que pide el endpoint. |
| `IP_NO_PERMITIDA` | 403 | La llamada salió de una IP que tu cuenta no tiene permitida. |

Tu cuenta puede tener una lista de IP permitidas. Si la tiene, llama siempre desde esas direcciones.

## Buenas prácticas

- Guarda las credenciales solo en variables de entorno o en un gestor de secretos.
- Renueva el token con un margen antes del vencimiento.
- Usa credenciales de prueba mientras desarrollas.
- Con varias aplicaciones, usa credenciales distintas por sistema y por entorno: así puedes revocar una sin afectar a las demás.
