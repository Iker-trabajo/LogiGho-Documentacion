# API de pedidos de LogiGho

Esta documentación es para quien integra su tienda o su sistema con LogiGho: desarrolladores de tiendas, ERP, CRM o plataformas de comercio electrónico.

La API de pedidos te deja crear envíos desde tu propio sistema, sin entrar a la plataforma a digitar cada pedido.

!!! info "URL definitiva pendiente"
    Las direcciones públicas todavía no están decididas. En esta documentación aparecen como marcadores:

    - `{{BASE_URL}}`: dirección base del API. Todas las rutas (`/v1/...`) se agregan a ella.
    - `{{TOKEN_URL}}`: dirección del servicio que entrega el token. El token se pide en `{{TOKEN_URL}}/oauth2/token`.

    LogiGho publicará las direcciones definitivas y te las entregará junto con tus credenciales.

## Qué puedes hacer

- Crear un pedido con guía, con o sin contraentrega.
- Consultar el estado de un pedido y listar tus pedidos.
- Descargar la etiqueta (PDF) de una guía ya creada.
- Anular un pedido que la transportadora todavía no recibió.
- Ver el saldo disponible de tus tiendas y sus movimientos.
- Crear varios pedidos en una sola llamada (lotes).

Transportadoras soportadas: `INTERRAPIDISIMO`, `ENVIA`, `TCC` y `SERVIENTREGA`. Cada cuenta solo puede usar las que LogiGho le habilita.

## Qué necesitas

1. Una aplicación creada en **Logi Connect**, el portal de LogiGho para desarrolladores. Al crearla recibes un id de cliente, una llave secreta y una llave de uso (`x-api-key`). Ver [Autenticación](autenticacion.md).
2. Al menos una tienda asignada a tu cuenta, con las transportadoras que vas a usar.
3. Cupo o saldo disponible en esa tienda para crear guías.

## Flujo típico

```mermaid
sequenceDiagram
    autonumber
    participant T as Tu sistema
    participant A as Servicio de token
    participant L as API de LogiGho
    participant C as Transportadora

    T->>A: POST /oauth2/token (client_credentials)
    A-->>T: access_token (con vencimiento)
    T->>L: POST /v1/pedidos + Idempotency-Key
    L->>C: Crea la guía
    alt La guía queda lista a tiempo
        L-->>T: 201 Created (numeroGuia)
    else Tarda más
        L-->>T: 202 Accepted (solicitudId)
        T->>L: GET /v1/pedidos/{id} (repite con pausas)
        L-->>T: 200 (estado CREADA)
    end
    T->>L: GET /v1/guias/{numeroGuia}/etiqueta
    L-->>T: 200 con la URL del PDF (o 202: vuelve en 15 s)
    opt Cancelar el envío
        T->>L: POST /v1/pedidos/{id}/anulacion
        L-->>T: 200 (estado ANULADA)
    end
```

Resumen en palabras:

1. Pides un token con tus credenciales y lo reutilizas hasta que venza.
2. Creas el pedido con una `Idempotency-Key` propia. Si la guía no queda lista en unos segundos, recibes `202` y consultas el pedido.
3. Cuando el pedido está `CREADA`, descargas la etiqueta.
4. Si el paquete todavía no salió, puedes anular el pedido.

## Convenciones

| Tema | Regla |
|---|---|
| Formato | JSON en UTF-8. Cabecera `Content-Type: application/json`. |
| Dinero | Pesos colombianos como número entero plano: `85000`, no `"$85.000"`. |
| Fechas | ISO 8601 en UTC, por ejemplo `2026-12-02T15:30:45Z`. |
| Números | Son números JSON, no texto. Un entero no admite decimales. |
| Campos desconocidos | El esquema es estricto: un campo que no existe en el contrato responde `400` con el código `CAMPO_NO_PERMITIDO`. |
| Idioma | Los mensajes de error están en español. Programa contra el campo `codigo`, no contra el texto. |
| Cabeceras en toda llamada | `Authorization: Bearer <token>` y `x-api-key: <llave de uso>`. |

## Entornos

| Entorno | Para qué sirve | Direcciones |
|---|---|---|
| Pruebas | Practicar sin enviar nada de verdad. | `{{BASE_URL}}` y `{{TOKEN_URL}}` de pruebas, que entrega LogiGho. |
| Producción | Envíos reales. | `{{BASE_URL}}` y `{{TOKEN_URL}}` de producción, que entrega LogiGho. |
<!-- discrepancia: la documentación del portal (front, contenido/documentacion.ts) habla de dos ambientes, "prueba" (con simulador de transportadoras) y "producción". La spec (portal/llms-full.txt, obsoleto) marca el backend del ambiente de pruebas como "por confirmar". No se afirma aquí que el simulador exista; confirmar con Iker antes de publicar. -->

!!! warning "Haz tu primer envío real pequeño"
    Antes de operar a volumen, crea un solo pedido real y compruébalo de punta a punta: guía, etiqueta y, si quieres, anulación.

## Siguientes pasos

- [Autenticación](autenticacion.md): credenciales y token.
- [Pedidos](pedidos.md): cada endpoint con sus campos y ejemplos.
- [Webhooks](webhooks.md): recibe un aviso automático cada vez que cambia un pedido.
- [Estados](estados.md): qué significa cada estado y cuándo se puede anular.
- [Idempotencia y reintentos](idempotencia-y-reintentos.md): cómo reintentar sin duplicar guías.
- [Errores](errores.md): formato y códigos.
- [Límites y paginación](limites-y-paginacion.md)
- [Postman y OpenAPI](postman-y-openapi.md)
