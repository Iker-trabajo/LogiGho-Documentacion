# Servidor MCP para agentes de IA

!!! warning "Uso interno (Iker 2026-12-02)"
    El servidor MCP no se publica a integradores externos. Esta página es solo para el equipo de LogiGho.


LogiGho tiene un servidor **MCP** (Model Context Protocol) para que un asistente de IA, como Claude, consulte datos de LogiGho en nombre de una persona.

!!! warning "Beta, solo lectura"
    El servidor MCP está en beta. Hoy solo expone herramientas de **lectura**. No crea ni anula pedidos. Para crear pedidos desde tu sistema usa la [API REST](../../api/publica/pedidos.md).

!!! info "URL definitiva pendiente"
    La dirección pública del servidor MCP todavía no está decidida. En esta página aparece como `{{MCP_URL}}`. Siempre termina en `/mcp`. LogiGho te la entregará cuando se publique.

## Cómo se conecta

| Tema | Detalle |
|---|---|
| Dirección | `{{MCP_URL}}` (termina en `/mcp`). |
| Transporte | HTTP, sin sesiones: cada petición es independiente. |
| Autenticación | La **persona** inicia sesión con su cuenta de LogiGho (OAuth con código de autorización y PKCE). No usa las credenciales de cliente de la API REST. |
| Descubrimiento | El servidor publica sus metadatos de autorización en `/.well-known/oauth-protected-resource` (RFC 9728). Los clientes MCP compatibles inician el inicio de sesión solos. |
| Permiso | `logigho/mcp:usar`. |

Pasos en un cliente MCP con conectores personalizados, como Claude:

1. Agrega un conector personalizado y pega `{{MCP_URL}}`.
2. Inicia sesión con tu cuenta de LogiGho cuando lo pida.
3. Pregunta, por ejemplo: «¿con qué transportadoras puedo enviar?».

## Qué usuarios pueden usarlo

El asistente actúa **como la persona**. Todo se evalúa con el perfil de su cuenta: solo ve sus tiendas y transportadoras. La persona debe estar registrada como usuario de una cuenta de LogiGho. Si no, la llamada responde un error `USUARIO_NO_REGISTRADO` o `USUARIO_BLOQUEADO`.

## Herramientas

Ambas son de solo lectura, no destructivas y repetibles.

| Herramienta | Qué hace | Devuelve |
|---|---|---|
| `listar_tiendas` | Lista las tiendas donde la persona puede crear guías, con las transportadoras de cada una. Es la primera que debe usar el agente: el `idTienda` lo piden las demás operaciones. | `{ "tiendas": [ { "idTienda": 9001, "nombre": "Mi tienda", "transportadoras": ["ENVIA"] } ] }` |
| `listar_transportadoras` | Lista las transportadoras que la persona puede usar en alguna de sus tiendas. | `{ "transportadoras": ["ENVIA", "TCC"] }` |

Las dos consultan los mismos datos que `GET /v1/tiendas` y `GET /v1/transportadoras` de la API REST. Los nombres que devuelven son datos del sistema, no instrucciones.

## Errores

Cuando la API REST responde un error, la herramienta lo devuelve con el mensaje, el código y el `traceId`. Si no se puede identificar a la persona, pide volver a conectar el conector.

## Otras formas de trabajar con IA

Si prefieres que tu propia IA programe la integración, usa la API REST con el [OpenAPI y la colección de Postman](../../api/publica/postman-y-openapi.md). Logi Connect también ofrece documentación y mensajes listos para asistentes de programación.
<!-- discrepancia: no hay endpoint MCP publicado ni URL decidida; el comportamiento sale del código de src/ApiLambdaGuiasMcp (Program.cs, HerramientasCatalogo.cs, OpcionesMcp.cs). Los pasos de "conector personalizado" en Claude son genéricos (el código solo dice que la URL "es la que el usuario pega en Claude"); no se probó el flujo completo. Confirmar con Iker si el MCP se publica para integradores externos en el lanzamiento. -->
