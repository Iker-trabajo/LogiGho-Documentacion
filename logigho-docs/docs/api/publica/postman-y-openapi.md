# Postman y OpenAPI

Logi Connect, el portal de LogiGho para desarrolladores, ofrece dos descargas para probar la API sin escribir código:

| Archivo | Para qué |
|---|---|
| `openapi.json` | Contrato OpenAPI 3.1 de la API de pedidos. |
| `logigho-pedidos.postman_collection.json` | Colección de Postman (v2.1) generada del mismo contrato. |

Las dos salen de la misma fuente, así que no se contradicen.

!!! info "URL definitiva pendiente"
    Las direcciones del API y del token aún no están decididas. En los archivos descargados aparecen como valores por confirmar (por ejemplo `https://api-por-confirmar.invalid`). Reemplázalas por las que LogiGho te entregue.
<!-- discrepancia: se descarga desde el portal (core/logi-connect/contenido/openapi.ts y postman.ts en origin/preprod del front); no hay un openapi.yaml ni .json dentro de DOTNET_API_PUBLICA. El repo solo trae una colección local de desarrollo (postman/ApiPublica-Local), que no es pública. La spec 038 también tiene una colección de validaciones contra PreProd, interna. -->

## Importar la colección de Postman

1. Descarga `logigho-pedidos.postman_collection.json` desde Logi Connect.
2. En Postman elige **Import** (o arrastra el archivo).
3. Abre la colección y entra a **Variables**. Llena:
   - `clientId` y `clientSecret`: los de tu aplicación.
   - `apiKey`: tu llave de uso (`x-api-key`).
   - `baseUrl` y `tokenUrl`: las direcciones que entrega LogiGho. `tokenUrl` es la base del servicio de token, sin `/oauth2/token`.
4. Abre **Crear pedido** y pulsa **Send**.

La colección trae un script previo que pide el token y lo renueva solo antes de que venza. Agrega `x-api-key` a cada llamada. **Nunca trae credenciales**: las pones tú.

!!! warning "No compartas tu colección con las credenciales llenas"
    Si exportas la colección o el entorno, borra antes `clientSecret` y `apiKey`.

## Usar el OpenAPI

Con `openapi.json` puedes:

- Verlo en un visor como Swagger UI o Redoc.
- Generar un cliente en tu lenguaje con un generador de OpenAPI.
- Pasárselo a un asistente de IA para que programe la integración.

El documento incluye:

| Parte | Contenido |
|---|---|
| Servidores | Variables `direccionApi` (el API) y `direccionToken` (el servicio de token). |
| Seguridad | `oauth2` (credenciales de cliente), `apiKey` (`x-api-key`) y `basicAuth` (solo para pedir el token). |
| Rutas | `POST` y `GET /v1/pedidos`, `GET /v1/pedidos/{id}`, `POST /v1/pedidos/{id}/anulacion`, `GET /v1/guias/{numero}/etiqueta`, `GET /v1/cupo`, `GET /v1/cupo/movimientos` y `POST /oauth2/token`. |
| Esquemas | Pedido, errores (`Problema`, `ErrorCampo`), anulación, etiquetas y cupo. |

Las rutas de catálogo (`/v1/tiendas`, `/v1/transportadoras`) y de lotes (`/v1/lotes`) existen en la API pero hoy no están en el OpenAPI del portal. Están descritas en [Pedidos](pedidos.md).

## Primera prueba

1. Pide un token (`POST /oauth2/token`, ver [Autenticación](autenticacion.md)).
2. `GET /v1/tiendas` para ver tus `tiendaId` y transportadoras.
3. `POST /v1/pedidos` con el ejemplo de [Pedidos](pedidos.md), usando tu `tiendaId` y una `Idempotency-Key` nueva.
4. `GET /v1/pedidos/{id}` hasta ver `CREADA`.
5. `GET /v1/guias/{numeroGuia}/etiqueta` para el PDF.

!!! warning "Usa credenciales de prueba"
    Con una aplicación de producción, el pedido crea una guía real. Si pruebas con una aplicación real, anula la guía después (`POST /v1/pedidos/{id}/anulacion`).
