---
autor: LogiGho
fecha_creacion: 2026-12-02
ultima_actualizacion: 2026-12-02
estado: en producción (beta) · ver "Discrepancias"
---

# API pública de pedidos (`DOTNET_API_PUBLICA`)

API para integradores y portal de clientes (Logi Connect) de LogiGho. Un integrador crea un pedido con guía y contraentrega en Interrapidísimo, Envía, TCC o Servientrega, lo consulta, lo lista y lo anula con credenciales propias. Historia 038.

!!! info "Cómo leer esta documentación"
    Cada afirmación importante lleva una marca: **(observado: ruta)** si salió del código o de un archivo, **(Iker, fecha)** si la explicó Iker, o **(hipótesis)** si falta verificarla. Si la spec y el código difieren, gana el código y la diferencia está en [Discrepancias](#discrepancias).

## Qué es nuevo y qué es anterior

| | API de guías anterior | API pública de pedidos (esta) |
|---|---|---|
| Documentación | [API pública de creación de guías](../lambdas-dotnet/aplicacion/ServicioPublicoLogigho/Guias/ApiPublicaGuias.md) (diseño de 2026-10-22) | Esta carpeta |
| Repositorio | `Lambdas_NET_LogiGho`, rama `feature/api-publica-guias` | `DOTNET_API_PUBLICA` (repo aparte) |
| Origen del código | — | Se trajo sin cambios de lógica desde la rama anterior, commit `802308c8` **(observado: `DOTNET_API_PUBLICA/README.md`, «Origen»)** |
| Transportadoras | Solo Interrapidísimo | Interrapidísimo, Envía, TCC y Servientrega |
| Contraentrega | Fuera de v1 | Incluida: el recaudo es independiente del valor declarado **(Iker, 2026-11-26)** |
| Recurso principal | `/v1/guias` | `/v1/pedidos` (`/v1/guias` y `/v1/lotes` siguen funcionando igual) |
| Portal | No existe | Logi Connect: `/portal/v1` (ver [Backend del portal](portal-backend.md)) |

!!! note "Qué NO se reescribió"
    La documentación anterior (ADR de idempotencia, etiquetas, trazas, MCP, cupo) sigue siendo la referencia de diseño. Esta carpeta describe el **código real** de `DOTNET_API_PUBLICA` a 2026-12-02 y enlaza a la anterior cuando algo no cambió.

## Qué hace, en una frase por pieza

- **API HTTP** (`ApiLambdaGuias`): recibe el pedido, valida, reserva cupo y crea la guía.
- **Worker** (`ApiLambdaGuiasWorker`): completa lo que falta (etiqueta, inventario, ajuste de cupo) desde una cola SQS.
- **Reconciliador**: repara lo que quedó a medias y recalcula el saldo de cada tienda.
- **Portal** (`ApiLambdaPortal`): rutas `/portal/v1` que usa Logi Connect (aplicaciones, cupo, wallet, pedidos, solicitudes).
- **Calculadora de cupo** y **MCP**: funciones auxiliares.

## Arquitectura

```mermaid
flowchart LR
  I[Integrador<br/>token M2M] --> GW[API Gateway<br/>authorizer Cognito + API key]
  U[Usuario de Logi Connect<br/>JWT de Cognito] --> GWP[API Gateway<br/>rutas /portal/v1]
  GW --> API[ApiLambdaGuias<br/>HTTP /v1]
  GWP --> POR[ApiLambdaPortal<br/>valida el JWT él mismo]
  API -->|reserva cupo| CAL[ApiLambdaGuiasCalculadora]
  API -->|encola| SQS[(SQS solicitudes)]
  SQS --> WK[ApiLambdaGuiasWorker]
  REC[Reconciliador<br/>EventBridge cada 5 min] --> MON
  API --> TR[Inter · Envía · TCC · Servientrega]
  WK --> TR
  API --> MON[(MongoDB LogighoDB)]
  WK --> MON
  POR --> MON
  POR --> COG[Cognito integradores<br/>API keys del gateway]
  WK --> S3[(S3: etiquetas y trazas)]
```

**(observado: `DOTNET_API_PUBLICA/README.md`, `specs/038_plataforma_publica/adr/ADR-001-host-del-api.md`)**

## Reglas del equipo que aplican aquí

| Regla | Detalle |
|---|---|
| Clean Architecture estricta | Dominio, Aplicación e Infraestructura separados; se vigila con NetArchTest. Ver [Arquitectura limpia](arquitectura-clean.md) |
| Todo en `net10.0` | Los 18 proyectos del repo apuntan a `net10.0` **(observado: `*.csproj`)**; SDK fijado en `global.json` (10.0.401) |
| IA solo lectura en AWS y base de datos | La IA no escribe en AWS ni en Mongo. Los índices y los despliegues los ejecuta Iker |
| Push y PR | Solo ramas `feature/*`, `fix/*`, `chore/*`, `docs/*`. Nunca `release/*`, `preprod` ni `main` |
| Merge, `apply` y despliegues | Los hace Iker |
| Secretos | Todo secreto va cifrado con AES-256 en el variable group; nunca en git ni en esta documentación |

## Mapa de esta documentación

| Página | Para qué sirve |
|---|---|
| [Arquitectura limpia](arquitectura-clean.md) | Capas, proyectos y reglas de dependencia |
| [Componentes y Lambdas](componentes-y-lambdas.md) | Qué hace cada función y cómo se dispara |
| [Datos en Mongo](datos-mongo.md) | Colecciones, índices y el migrador |
| [Flujo de un pedido](flujo-pedido.md) | Crear, idempotencia, worker, reconciliador, inciertas, anular |
| [Transportadoras](transportadoras.md) | Adaptadores y cómo agregar una |
| [Cupo y wallet](cupo-y-wallet.md) | Fórmula, reservas, job de saldo |
| [Backend del portal](portal-backend.md) | Rutas `/portal/v1` y roles |
| [Seguridad](seguridad.md) | Auth M2M, JWT del portal, cross-tenant |
| [Pruebas](pruebas.md) | Categorías y cómo correrlas, local con Docker |
| [CI/CD y despliegue](ci-cd-y-despliegue.md) | Pipelines, PreProd, producción |
| [Operación y runbooks](operacion-y-runbooks.md) | Monitoreo, alarmas, inciertas |
| [Avisos automáticos (webhooks)](webhooks.md) | Detector, despachador, formatos, reintentos y despliegue (historia 050) |
| [Logi Connect (front)](../../frontend/logi-connect/index.md) | Pantallas, rutas y roles del portal |
| [Changelog dic 2026](../../changelog/api-publica-2026-12.md) | Qué se liberó |

## Fuentes

- `DOTNET_API_PUBLICA/README.md` y `docs/repo_rules.md`.
- `specs/038_plataforma_publica/` (spec, ADR, backend del portal, monitoreo, runbooks, planes de producción).
- `docs/architecture/dominios/plataforma-publica.md` (ficha del dominio).

## Discrepancias

Ver la lista completa al final de cada página. Las que afectan a todo el conjunto:

1. **Número de pruebas.** El README habla de 2 356 pruebas (2026-11-27), la ficha del dominio de ~2 100 y el mapa de testing de ~3 243 casos (2026-12-01). El conteo depende de si se cuentan los `InlineData`. **(hipótesis: son el mismo universo contado distinto)**.
2. **Estado en producción.** Los planes de despliegue están escritos como instrucciones para Iker. Lo que ya corre en producción se afirma en el [changelog](../../changelog/api-publica-2026-12.md) solo con la evidencia que hay en git (PR fusionados a `main`). **(hipótesis hasta que Iker confirme cada despliegue)**.
