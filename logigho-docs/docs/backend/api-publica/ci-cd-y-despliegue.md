# CI/CD y despliegue

## Quién hace qué

| Acción | Quién |
|---|---|
| Código y PR | IA o Iker, solo ramas `feature/*`, `fix/*`, `chore/*`, `docs/*` |
| Merge | Iker |
| `terraform apply` | Iker |
| CD y aprobación de `produccion` | Iker |
| Lectura de AWS y Mongo | IA, solo lectura |

Un push dispara CI y avisos a Slack. Por eso un solo push final con la suite local en verde (Iker).

## Pipelines (Azure DevOps)

**(observado: `pipelines/plataforma-publica/README.md`)**

| Pipeline | Archivo | Qué hace |
|---|---|---|
| `ApiPublica-CI` | `ci.yml` | Valida y empaqueta **una sola vez**. Nunca usa AWS |
| `ApiPublica-CD-PreProd` | `cd-preprod.yml` | Al terminar bien el CI en `release/*`. Despliega ese artefacto y corre pruebas de contrato |
| `ApiPublica-CD-Prod` | `cd-prod.yml` | Tras el CI en `main` solo hace **ensayo** (`soloEnsayo=true`). El real es a mano, con aprobación del entorno `produccion` |

El CI: pruebas de los scripts, escaneo de secretos, Mongo 7 como replica set, build Release, paquetes vulnerables (fallan High/Critical), pruebas, imagen Docker de producción (no se publica), zips de cada función, `manifiesto.json` (commit y SHA-256) y artefacto `plataforma-publica`.

### Orden del despliegue (PreProd y producción)

1. Verificar artefacto: el commit del manifiesto y el SHA-256 de cada zip.
2. **Migrador** e índices (`soloListar`). Falla si falta alguno. Solo PreProd puede crearlos (`crearIndices=true`).
3. **Calculadora, worker y reconciliador**, antes que la API.
4. **API**. Con alias, despliegue gradual.
5. **MCP** (si `desplegarMcp`).
6. **Portal** (`desplegarPortal`; `true` en PreProd, `false` por defecto en producción) con su propia service connection de mínimo privilegio.
7. Contrato (PreProd) o segunda prueba de humo (producción).

!!! warning "Orden por trazabilidad"
    La API nueva guarda `IpOrigen`, `UserAgent`, `TraceId` e `Historial`. Un worker viejo reescribe la solicitud entera y los borra. Por eso el worker va antes. **Un rollback solo del worker pierde esos campos**: se revierte primero la API y luego el worker.

### Despliegue gradual en producción

Con alias `vivo`: 10 % de tráfico durante 10 minutos al canario. Cada 30 s mira las alarmas `ApiGuias-prod-*` (`api-5xx`, `pedidos-latencia-p95`, `throttles`). Una alarma nueva revierte. Si ninguna alarma coincide con el patrón, el despliegue **falla antes de mover tráfico**.

### Funciones del CD

Por función: sube el zip, respalda el código previo, **agrega** variables que faltan (nunca pisa una existente), actualiza el código, verifica estado y SHA. `LIMITE_CREACION_EN_LINEA` mal puesto en una Lambda se corrige **a mano** (el CD no pisa).

## PreProd

- Ramas `release/AAAA-MM-DD-dominio`. Nunca se empuja a `release/*` desde la IA.
- Variable groups: `ApiPublica-PreProd-Secretos`, `ApiPublica-PreProd-Contrato`, `slack-notificaciones`.
- Pruebas de contrato (`scripts/contrato.py`): salud, 401 sin token, forma de la lista, parámetros inválidos ignorados, 404 de pedido inexistente, dos `POST` inválidos que deben dar 400. Todo `POST` lleva `peso: -1` como salvaguarda para no crear guías reales.
- PreProd es Atlas. Éxito allí no prueba DocumentDB.

## Producción

Plan de salida (2026-12-01) y plan #2 **(observado: `plan-produccion.md`, `plan-despliegue-prod-2.md`)**:

1. PR de Terraform y un solo plan (guías y portal).
2. Azure DevOps: service connections, variable group `ApiPublica-Prod-Secretos`, pipeline y aprobación.
3. PR del API a `main`, CI en `main`, luego CD de producción.
4. Publicar el deployment del REST compartido con la API de Waichat y comprobar que Waichat no cambió.
5. Portal: deployment, CD con `desplegarPortal`.
6. Front, luego beta con un cliente.
7. Terraform del reconciliador **después** del CD, para que el job de saldo corra con la versión final.

**Primeros 15 minutos con el reconciliador:** revisar `Saldo.CalculadoEn` y `Saldo.Confiable` de la tienda piloto, alarmas, y `DatabaseConnections`. Solo entonces pasar la tienda a `Aplicar` (decisión de Iker).

!!! danger "Waichat no se toca"
    La API de Waichat vive en el mismo REST de producción. La API nueva solo **suma** `/v1/*`. Antes de publicar el deployment se compara `get-resources` con el último: solo deben aparecer rutas `/v1/*` nuevas. **(Iker, 2026-12-01)**

### Concurrencia y conexiones

DocumentDB `t4g.medium` ya llegó a 448 conexiones. Medidas: concurrencia reservada baja, `MONGO_MAX_POOL=1` en la API (2 en el portal). Conexiones ≈ (contenedores de API + worker) × `MONGO_MAX_POOL`. Subir concurrencia solo midiendo `DatabaseConnections`. Subir la instancia es decisión de Iker.

## ADR-001: dónde corre el API

Decisión (Iker, 2026-11-26): salir con **Lambda** (API y worker) sobre la infraestructura existente, con el código listo para mudar el API a **Fargate** sin tocar casos de uso. **(observado: `adr/ADR-001-host-del-api.md`)**

Disparadores para mudar a Fargate: throttles en la concurrencia del API, más de 5 % de `POST` en 202 por espera agotada, p95 de `POST` > 3 s por arranque en frío, o costo de Lambda mayor que el de Fargate a 10 000 guías/día. El worker se queda en Lambda. Pasos y costos en `runbook-migracion-fargate.md`.

Imagen lista: `Dockerfile` en la raíz (multi-etapa, usuario `app`, puerto 8080, health `GET /v1/salud`, sin secretos). Estado: probada en local. No hay Terraform de Fargate.

## Variables y secretos

Lista canónica en `pipelines/plataforma-publica/plantillas/claves.yml`. Todo secreto va con AES-256 y marcado como secreto en Azure. No se imprimen valores. En producción nunca debe aparecer `TCC_PERMITIR_LIQUIDACION_FALLIDA`.

## Rollback

- **Con alias:** automático en el canario, o `operaciones_aws.py alias-revertir`.
- **Sin alias:** el paso "Comandos de reversión" imprime el `update-function-code` desde `respaldo/<función>/<fecha>-previo.zip`.
- **Variables:** cada despliegue imprime las claves que agregó para quitarlas con `lambda_release.py quitar-variables`.
- **Índices:** no hay reversión; quitar uno es decisión manual.

## Discrepancias

- README de pipelines: "El CI corre pruebas completas con cobertura y compuerta del 94,25 %". `ci.yml` (2026-12-01) corre un subconjunto crítico y retiró la compuerta. Gana `ci.yml`.
- El README de pipelines dice que no se ejecutaron en Azure; los planes de producción los describen como ya usados. **(hipótesis: el README quedó atrás)**
- API Gateway: la API pública (`/v1`) cuelga del REST de Waichat en producción; el portal, del REST principal del sitio. Los ids aparecen en los planes; no los copio aquí.
