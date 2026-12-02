---
autor: LogiGho
fecha_creacion: 2026-12-02
ultima_actualizacion: 2026-12-02
estado: en producción (beta)
---

# Logi Connect (front)

Portal para que un cliente de LogiGho administre sus **aplicaciones** (credenciales del API público), vea sus **pedidos**, su **uso** y su **saldo** (cupo y wallet), y pida cambios. Hay además una **administración interna** para el equipo.

Vive en el repo `Angular SitioLogiGho`, carpeta `SitioLogiGho/src/app`. Backend: [Backend del portal](../../backend/api-publica/portal-backend.md). Visión general: [API pública de pedidos](../../backend/api-publica/index.md).

!!! info "Fuente de esta página"
    Leída de `origin/preprod` del front el 2026-12-02. `origin/main` tiene el mismo contenido de Logi Connect **(observado: `git diff --stat` vacío en `core/logi-connect` y `views/logi-connect`)**.

## Dónde se monta

| Ruta | Qué es | Archivo |
|---|---|---|
| `/app/logi-connect` | Portal del cliente | `views/logi-connect/routes.ts` |
| `/app/administracion/logi-connect` | Administración interna (hija del módulo Administración) | `views/administracion/logi-connect/routes.ts` |
| `/developers` | Página pública de desarrolladores, **sin iniciar sesión** | `views/developers/` y `app.routes.ts` |
| `developers.logigho.com` | Redirige a `/app/developers` | `vercel.json` |

!!! warning "Discrepancia en la redirección"
    `vercel.json` redirige `developers.logigho.com/` a `/app/developers`. Todas las rutas de `app.routes.ts` cuelgan de `/app` (`provideRouter([{ path: 'app', children: routes }])` en `app.config.ts`), por eso `developers` responde en `/app/developers`. Verificado en producción el 2026-12-02 (307 a `/app/developers`). El hotfix 837 hizo que `logigho.com` volviera a la landing y `/developers` solo abra por su ruta.

La redirección es `permanent: false` y solo aplica cuando el host es `developers.logigho.com` y la ruta es `/`.

## Pantallas del portal del cliente

**(observado: `views/logi-connect/routes.ts` y `navegacion.ts`)**

| Ruta bajo `/app/logi-connect` | Pantalla | Notas |
|---|---|---|
| `inicio` | Inicio | Entrada por defecto |
| `conecta-tu-ia` | Conéctate | Archivos y prompts para IA, MCP |
| `uso` | Uso | Resumen 7/30/90 días y actividad |
| `cupo` | Saldo disponible | Cupo y wallet por tienda, movimientos |
| `aplicaciones` | Aplicaciones | Lista; `nueva` (asistente) y `:id` (detalle) |
| `pedidos` | Pedidos | Lista paginada; `:id` detalle con ciclo y origen |
| `solicitudes` | Solicitudes | Más cupo, más aplicaciones, permisos, tiendas |
| `documentacion` | Documentación | Guía, OpenAPI, archivos para IA, Postman (la misma que `/developers`) |
| `consola` | Consola de pruebas | **Oculta** (`capacidades.consola = false`) |
| `soporte` | Soporte técnico | **Oculta** (`capacidades.soporte = false`); vuelve a Inicio |

Navegación principal (4 puertas): Inicio, Conéctate, Uso, Saldo. El resto va plegado en "Opciones avanzadas": Aplicaciones, Consola, Documentación, Pedidos, Solicitudes, Soporte. Decisión de gerencia (2026-11-30): "lo más fácil posible".

## Pantallas de administración

**(observado: `views/administracion/logi-connect/routes.ts`)**

| Ruta bajo `/app/administracion/logi-connect` | Pantalla |
|---|---|
| `` | Resumen |
| `clientes`, `clientes/:id`, `clientes/:id/aplicaciones/:appId` | Clientes API, detalle (incluye cupo por tienda) y aplicación |
| `pedidos`, `pedidos/:id` | Pedidos de todos los clientes del API |
| `solicitudes` | Bandeja de solicitudes |

## Roles

La autorización real la hace el backend. El front solo oculta o muestra (UX). **(observado: `core/domain/roles.ts`)**

| Constante | Roles | Uso |
|---|---|---|
| `ROL_LOGI_CONNECT_CLIENTE` | `Logi Connect Cliente` | Portal |
| `ROLES_LOGI_CONNECT_ADMIN` | `Logi Connect Administrador`, `Administrador`, `CEO`, `Desarrollador`, `Controller` | Administración; guarda `logiConnectAdminGuard` |
| `ROLES_LOGI_CONNECT_ADMIN_COMPLETA` | `Logi Connect Administrador`, `Administrador`, `CEO` | Administración completa |
| `ROLES_LOGI_CONNECT_CUPO_CAMBIAR` | Los tres anteriores y `Controller` | Cambiar cupo (`Desarrollador` solo lee) |

Acceso del cliente por módulo: quien ve el módulo `/app/logi-connect` en el menú entra a las pantallas de cliente (Iker, 2026-12-01).

`logiConnectAdminGuard` carga los roles si hace falta (URL directa o F5). Sin rol de administración vuelve a `/app/logi-connect/inicio`.

## Idioma

Hay textos en `src/i18n/logiconnect/` (`es`, `pt`, `en`). El selector de idioma se encendió en producción el 2026-12-02 (PR 846). Español es el idioma por defecto.

## Capacidades apagadas

**(observado: `core/logi-connect/capacidades-portal.ts`)** Todas en `false`: `anularPedido`, `etiquetaPedido`, `soporte`, `consola`. Se encienden con un cambio de una línea cuando el backend publique la ruta. Las pruebas y guías de ejemplo siguen "pendientes" en el adaptador HTTP.

Mientras la consola está apagada no se exige una "prueba exitosa" para crear aplicaciones de producción.

## Entorno y configuración

`environment.logiConnect = { simulado: false, reales: [] }` en `environment.ts` y `environment.preprod.ts`: todo va al backend real. `simulado: true` solo sirve para trabajar sin backend en local y nunca en un entorno que se publica.

El cliente HTTP llama a `environment.apiUrlRest + 'portal/v1' + ruta`, con las cabeceras `Token` (id_token de Cognito) y `headersecurity`.

## Pruebas del front

40 specs bajo `logi-connect` en `origin/preprod`. Son **bloqueantes**: entran en `npm run test:criticos`, que el CI del front exige verde en cada PR (observado `package.json`, 2026-12-02).

## Discrepancias

- **Días de convivencia al rotar:** front `DIAS_CONVIVENCIA_DEFECTO = 7`; backend 1 por defecto (1 a 14). Ver [Backend del portal](../../backend/api-publica/portal-backend.md).
- El comentario de `environment.ts` aún dice "cuando el backend de portal exista"; ya existe.
- Rutas de la administración de pedidos y clientes dicen en la spec "solo simulado" en etapas previas. Hoy `provideLogiConnect` usa HTTP para todo si `simulado: false`.
