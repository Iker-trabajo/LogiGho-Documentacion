# Seguridad

## Dos puertas distintas

| | API `/v1` (integradores) | Portal `/portal/v1` (personas) |
|---|---|---|
| Identidad | Máquina a máquina: OAuth 2.0 `client_credentials` en Cognito | Usuario con el JWT de Cognito de la plataforma |
| Quién valida | Authorizer de API Gateway (firma) y la API (perfil) | La propia `ApiLambdaPortal` (el gateway no tiene authorizer en estas rutas) |
| Autorización | Scopes del token y perfil en `ApiClientes` | Roles en `Users.roles` |
| Además | API key y plan de uso del gateway | CORS respondido por la Lambda |

## API `/v1`: M2M

**(observado: `Logigho.Guias.Aplicacion/Seguridad/AutorizarLlamada.cs`)**

1. El authorizer valida el token. La API recibe `client_id`, scopes e IP como claims; no decodifica JWT a mano.
2. `AutorizarLlamada` carga el perfil del cliente (`ApiClientes`, caché de 30 s) y rechaza en este orden: sin cliente 401 `NO_AUTENTICADO`; sin perfil 403 `CLIENTE_NO_REGISTRADO`; no activo 403 `CLIENTE_BLOQUEADO`; sin scope 403 `SCOPE_INSUFICIENTE`; IP no permitida 403 `IP_NO_PERMITIDA`.
3. Cada endpoint declara su scope con `RequiereScope`.

Scopes **(observado: `Dominio/Clientes/Scopes.cs`)**: `guias:crear`, `guias:leer`, `guias:anular`, `cupo:leer`. Se compara el nombre sin el prefijo del resource server (`logigho/`).

Después se comprueban tienda, transportadora, producto y cupo contra el **perfil del cliente**. Cliente bloqueado siempre recibe `CLIENTE_BLOQUEADO`, sin pistas de qué más faltaba.

### Cross-tenant

- Un pedido de otro cliente responde **404**, igual que uno inexistente (indistinguibles).
- La búsqueda por número de guía siempre se restringe al cliente del token.
- `GET /v1/pedidos?idTienda=` ajena: 403 `TIENDA_NO_PERMITIDA`.
- En el portal, todo lo ajeno responde 404, salvo tienda ajena al crear (403 `TIENDA_NO_ASIGNADA`).

### MCP (delegación)

El servidor MCP usa un cliente delegado (`PuedeActuarComo`) que manda `X-Actua-Como-Usuario`. La API busca a la persona en los usuarios de los clientes y evalúa todo contra **su** cliente. Sin permiso de delegar: 403 `ACTUA_COMO_NO_AUTORIZADO`. El `sub` sale del token validado, nunca de un argumento del modelo.

## Portal: JWT

`VerificadorJwtCognito` valida **(observado: README)**: firma RS256 contra el JWKS del pool, `iss`, `exp`/`nbf` con margen de 60 s, `token_use` (id o access) y app client en `aud` o `client_id`. El token va en la cabecera `Token` (el id_token) o en `Authorization`. Si falta una variable de Cognito, el verificador **rechaza todo** (falla cerrado).

Con el `sub` verificado se lee `Users`: de ahí salen **roles y tiendas**. Nunca del request.

## Reglas permanentes

- **Seguridad incremental (Iker):** lo nuevo nace seguro; las fallas existentes van al backlog.
- **Secretos:** AES-256 con la clave de la empresa. No se cifran URLs ni buckets. `USUARIO_ENVIA_STICKER` no es secreto (Iker, 2026-11-30).
- **Logs:** sin datos personales, sin cuerpos, sin secretos. La IP del origen vive solo en `ApiSolicitudesGuia`, nunca en logs. Se guarda `requestContext.identity.sourceIp`, nunca `X-Forwarded-For`.
- **Errores:** ProblemDetails con `codigo` y `traceId`; nunca cuerpos internos de transportadora.
- **Textos largos** se rechazan, no se truncan; los campos de ventas propias no van a logs.
- **Modo local:** la autenticación por cabeceras `X-Local-*` solo existe en `ApiPublica.Local`; en producción no autentica a nadie. Una prueba de arquitectura lo garantiza.
- **Etiquetas:** `urlGuia` es `{URL_CLOUDFRONT}guias-pdf/{carpeta}/{numeroGuia}.pdf`. Quien conozca un número de guía puede abrirla. Iker lo decidió el 2026-11-30; queda abierto si basta.
- **Pruebas de seguridad:** `SeguridadApiTests`, `SeguridadMcpTests`, `VerificadorJwtCognitoPortalTests`, `AplicacionesApiTests` (cross-tenant).

## Pendientes y deuda (de la ficha del dominio y los planes)

- WAF (M-439): la decisión es de Iker. El REST de producción compartido con Waichat no lleva WAF para no afectarlo.
- Pendientes de autenticación general: ver [Autenticación](../autenticacion.md).

## Discrepancias

- La spec original habla de decodificar el JWT en la API; el código lo delega al authorizer en `/v1` y lo valida a mano **solo** en el portal.
