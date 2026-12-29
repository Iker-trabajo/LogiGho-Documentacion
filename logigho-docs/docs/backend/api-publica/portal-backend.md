# Backend del portal (`/portal/v1`)

`ApiLambdaPortal` sirve a Logi Connect. Lo llaman **personas** con su token de Cognito, no integradores M2M. Módulos: `Logigho.Portal.Dominio`, `.Aplicacion`, `.Infraestructura`. **(observado: `DOTNET_API_PUBLICA/README.md`, «Portal Logi Connect»)**

## Roles

El rol sale de `Users.roles` (por `sub` verificado). **Nunca** del request ni del token. **(observado: `Logigho.Portal.Dominio/Roles.cs`)**

| Rol | Qué puede |
|---|---|
| `Logi Connect Cliente` | Pantallas de cliente |
| Cualquier rol del módulo `/app/logi-connect` (`Modulo` ID 174) | Pantallas de cliente (acceso por módulo, Iker 2026-12-01). Sin roles de módulo solo entra el cliente (falla cerrado) |
| `Logi Connect Administrador`, `Administrador`, `CEO` | Administración completa |
| `Desarrollador` | Administración, **solo lectura del cupo**; atiende solicitudes de desarrollo |
| `Controller` | Solo finanzas (solicitudes de más cupo). Puede cambiar el cupo. No inactiva cuentas ni aplicaciones |

Cambiar cupo: `Logi Connect Administrador`, `Administrador`, `CEO`, `Controller`. Quitar una suspensión puesta por el sistema: solo los tres primeros.

## Rutas del cliente

| Ruta | Respuesta |
|---|---|
| `GET /portal/v1/salud` | Público |
| `GET /cuenta` | Cuenta y tiendas. La cuenta nace sola en el primer acceso |
| `GET /cupo`, `GET /cupo/movimientos?pagina&tamano` | Cupo y libro (10 por defecto, 50 máx.) |
| `GET /solicitudes`, `POST /solicitudes` | Solicitudes de la cuenta |
| `GET /pedidos`, `GET /pedidos/{id}` | Pedidos de sus aplicaciones y tiendas, con ciclo de estados y origen |
| `GET /aplicaciones`, `GET /aplicaciones/{id}` | Nunca traen secreto ni llave |
| `POST /aplicaciones` | 201 con `entrega` (secreto y llave **una sola vez**). `Idempotency-Key` opcional |
| `POST /aplicaciones/{id}/rotar`, `/revocar`, `/pausar`, `/reactivar` | Ver abajo |
| `PATCH /aplicaciones/{id}/tiendas`, `/permisos`, `/transportadoras` | Edición |
| `GET /uso?periodo=7\|30\|90`, `GET /uso/actividad` | Resumen y actividad sin datos personales |

## Rutas de administración

| Ruta | Quién |
|---|---|
| `GET /admin/resumen` | Administración |
| `GET /admin/clientes`, `/{id}`, `/{id}/cupo`, `/{id}/aplicaciones` | Administración (incluye `Controller`, solo lectura) |
| `PUT /admin/clientes/{id}/tope-aplicaciones` (1 a 100), `PUT .../estado`, `POST .../aplicaciones/{appId}/inactivar` | Administración completa (no `Controller`) |
| `GET /admin/ecosistemas` | Administración. Ecosistemas con tiendas activas, tal como están escritos |
| `PUT /admin/clientes/{id}/aplicaciones/{appId}/acceso-tiendas` | Administración completa. Ver [Acceso automático a tiendas](#acceso-automatico-a-tiendas) |
| `GET /admin/pedidos`, `/{id}` | Todos los pedidos del API, con cliente |
| `GET /admin/solicitudes`, `POST .../{id}/revision`, `POST .../{id}/resolver` | Administración; el área se filtra antes de paginar |

### Administración del cupo

| Ruta | Quién |
|---|---|
| `GET /admin/clientes/{id}/cupo/tiendas` | Administración. Tiendas sin documento salen con `sinCupo: true` |
| `PUT .../cupo/tiendas/{tiendaId}` | Quien cambia cupo. `motivo` y `version` obligatorios |
| `POST .../cupo/tiendas/{tiendaId}/suspension` | Quien cambia cupo |
| `POST .../cupo/tiendas/{tiendaId}/alta` | Quien cambia cupo. Idempotente |
| `GET .../cupo/movimientos?tiendaId&pagina&tamano` | Administración (20 por defecto, 100 máx.) |

## Reglas clave

- Cliente, tiendas y aplicaciones salen del `sub` y de `Users`/`ApiClientes`. Lo ajeno responde 404 (una tienda ajena al crear: 403 `TIENDA_NO_ASIGNADA`).
- Listas: página desde 1, 10 por defecto, 50 máximo, profundidad máxima 5 000 (más: 400). Toda consulta con `MaxTime` de 10 s.
- Errores: ProblemDetails con `codigo` estable y `traceId`: `NO_AUTENTICADO` 401, `SIN_ACCESO_PORTAL` y `CUENTA_INACTIVA` 403, `NO_ENCONTRADO` 404, `VALIDACION` 400/422, `ESTADO_INVALIDO` 409, `CREDENCIALES_NO_DISPONIBLES` 503.

## Aplicaciones (credenciales)

- Cada app client de Cognito es **una fila de `ApiClientes`** con subdocumento `Portal`. Solo `client_credentials` y solo los scopes de la plantilla.
- **Plantillas:** `solo-consultar` (`guias:leer`), `operar-todo` (`guias:leer`, `guias:crear`, `guias:anular`) y `personalizado`. `guias:leer` implica `cupo:leer`.
- **Crear:** reserva un lugar bajo el tope, inserta en "creando" (BLOQUEADO), crea el app client y la API key, la asocia al plan de uso y activa. Cualquier fallo compensa en orden inverso.
- **Rotar = otro `client_id`.** Cognito no rota secretos en sitio. La anterior sirve hasta `VigenteHasta` y se revoca sola en la siguiente lectura.
- **Pausar y reactivar:** el cliente solo reactiva lo que él pausó (`InactivadaPor`). Si administración inactiva, gana administración.
- **Guarda de concurrencia:** toda escritura filtra `{ClienteId, Portal.Version}` y hace `$inc` en un solo `findOneAndUpdate`.
- El secreto y la llave pasan por memoria hacia la respuesta: no se guardan ni van a logs ni a auditoría.
- Tope de aplicaciones por defecto: 10.
- En producción sin pool de pruebas **no** se crean credenciales de "prueba" (crearían guías reales).

## Acceso automático a tiendas {#acceso-automatico-a-tiendas}

Regla por aplicación para que reciba sola las tiendas nuevas (spec 058). Se guarda en `ApiClientes.AccesoTiendas`; sin el campo, la aplicación es manual.

```json
{ "modo": "ecosistemas", "ecosistemas": ["BTK"], "operar": false }
```

| Campo | Regla |
|---|---|
| `modo` | `manual`, `ecosistemas` o `todas` |
| `ecosistemas` | Solo con `ecosistemas`: de 1 a 100. La comparación es exacta: «PRUEBAS» y «Pruebas» son dos |
| `operar` | Obligatorio si no es manual. `false`: en las tiendas automáticas solo consulta. `true` no agrega permisos: los scopes siguen mandando |

- El reconciliador agrega las tiendas activas que cumplen, cada 5 minutos, y también al guardar la regla. Las marca con `Tiendas[].Origen = "auto"`.
- Sale la tienda automática que cambia de ecosistema. La que pasa a inactiva se queda, para seguir consultando sus pedidos.
- Las elegidas a mano no se tocan. El dueño de la aplicación solo cambia esas.
- Volver a `manual` quita las automáticas. Todo cambio de regla queda en la auditoría como `aplicacion.acceso-tiendas`.
- Las tiendas quedan en la aplicación, nunca en el usuario (`Users.tiendas`).

!!! warning "Antes de volver a una versión anterior"
    Pasa a `manual` las aplicaciones con regla. El código anterior no conoce `Origen` y dejaría operar en las tiendas de solo consulta.

## Solicitudes

Más cupo → área finanzas (`Controller`). Permisos, aplicaciones y tiendas → desarrollo. Aprobar más cupo suma al crédito de la tienda por el puerto `IAdministracionCupo` y deja `AjusteLimite` en el libro. La resolución primero "reclama" el estado con una operación condicionada; si el efecto falla, la solicitud vuelve a quedar abierta. Se notifica en `NotificacionesPlataforma` (`SOLICITUD_LOGI_CONNECT`) con reintento y reenvío en lecturas.

## Mantenimiento perezoso

No hay tarea programada. La limpieza (vencer llaves anteriores, terminar revocaciones, descartar creaciones a medias, reenviar notificaciones) corre al leer aplicaciones o solicitudes. Sin disparador programado, el app client y la llave de AWS pueden tardar en borrarse si el cliente no vuelve; la API ya bloquea la credencial vencida. **(pregunta abierta de Iker)**

## Variables de entorno

Ninguna es secreta: `COGNITO_REGION`, `COGNITO_USER_POOL_ID`, `COGNITO_CLIENT_IDS`, `DATABASE_NAME`, `ENTORNO`, `MONGO_MAX_POOL`, `COGNITO_POOL_INTEGRADORES_ID`, `COGNITO_POOL_INTEGRADORES_PRUEBA_ID` (opcional), `COGNITO_RESOURCE_SERVER_ID` (`logigho`), `APIGATEWAY_PLAN_USO_ID`, `PORTAL_ENTORNOS_APLICACION`, `PORTAL_TRANSPORTADORAS_APP`. Sin pool de integradores y plan de uso, crear y rotar responden 503.

## Permisos IAM (para Terraform, lo aplica Iker)

`cognito-idp:CreateUserPoolClient`, `DeleteUserPoolClient`, `DescribeUserPoolClient`, `UpdateUserPoolClient` sobre el pool de integradores; `apigateway:POST`, `DELETE`, `PATCH` sobre `/apikeys` y `/usageplans/<plan>/keys`.

## Pendiente en el portal

Anular un pedido y descargar su etiqueta desde el portal (necesitan credenciales de transportadoras), pruebas y guías de ejemplo (sandbox), soporte. En el front esas capacidades están en `false`.

## Discrepancias

- **Días de convivencia al rotar:** el backend usa 1 por defecto (rango 1 a 14, `ConvivenciaMinimaDias`). El front define `DIAS_CONVIVENCIA_DEFECTO = 7`. **(hipótesis: la UI manda 7; verificar)**
- El README del portal aún dice "ajustar cupo desde administración" como pendiente; ya existe (cupo-crud, 2026-12-01). Gana el código.
- La spec del portal habla de CORS en la Lambda; el gateway no tiene authorizer en estas rutas, la Lambda valida el JWT. Ver [Seguridad](seguridad.md).
