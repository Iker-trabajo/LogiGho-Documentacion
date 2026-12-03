# Pruebas

Regla de Iker (2026-12-02): tests solo de lo clave. Dinero y cupos, autenticación y scopes, reglas de negocio, contratos con transportadoras y arquitectura. Nada por cobertura. Al tocar una sección con muchos tests, se ordena: quedan los que validan la funcionalidad. **(observado: `docs/repo_rules.md`)**

## Proyectos de prueba

| Proyecto | Qué contiene |
|---|---|
| `test/Logigho.Guias.Tests` | Unitarias, integración con Mongo, arquitectura, carga, Chromium, local |
| `test/Logigho.Guias.E2E` | Extremo a extremo contra el stack local (se omiten sin `E2E_BASE_URL`) |
| `test/SmokeStickerLambda` | Prueba de humo del sticker con Chromium dentro de la imagen de Lambda (la corre el CI) |
| `pipelines/**/scripts/test_*.py` | Pruebas de los scripts del pipeline (AWS CLI falso) |

Carpetas de `Logigho.Guias.Tests` **(observado)**: `Api`, `Aplicacion`, `Arquitectura`, `Carga`, `Cupo`, `Datos`, `Dobles`, `Dominio`, `Integracion`, `Liquidacion`, `Local`, `Mcp`, `Persistencia`, `Portal`, `Transportadoras`, `Validacion`, `Worker`.

## Categorías

Se filtran con el rasgo `Categoria`.

| Categoría | Qué es | Cuándo corre |
|---|---|---|
| (sin categoría) | Unitarias con dobles escritos a mano | Siempre |
| Mongo (carpeta `Integracion/`) | Escrituras reales, concurrencia | Con Mongo en `localhost:27017` o `MONGO_TEST_URI`; si no, se omiten. Hoy **no** tiene rasgo propio: se filtra por nombre de clase (el mapa de testing propone un rasgo `Categoria=Mongo`, aún no hecho) |
| Arquitectura (`Tests.Arquitectura.`) | NetArchTest | Siempre; se filtra por espacio de nombres |
| `Carga` | 10 pedidos/s con WireMock, ~1,5 min | Manual (`LOGIGHO_PRUEBA_CARGA=1`) |
| `Chromium` | Sticker de Envía con un Chromium real | Manual y antes de liberar el worker |
| `E2E` | Contra el stack local | Manual |

## Qué es crítico y no se toca

**(observado: `mapa-testing.md`)** Dinero y cupo (`GestorCupoMongoTests`, `RecalculoCupoMongoTests`, `CupoCrudMongoTests`, `Cupo/*`, golden de liquidaciones), idempotencia, seguridad y roles (cross-tenant), flujo y estados, contratos por transportadora, escrituras de integración y arquitectura.

## Cómo correrlas

```powershell
# Todo (omite lo que necesita Mongo si no hay)
dotnet test "C:\Users\Iker\Desktop\Logigho-repos\DOTNET_API_PUBLICA\DOTNET_API_PUBLICA.slnx"

# Solo arquitectura
dotnet test "C:\Users\Iker\Desktop\Logigho-repos\DOTNET_API_PUBLICA\test\Logigho.Guias.Tests\Logigho.Guias.Tests.csproj" --filter "FullyQualifiedName~Tests.Arquitectura."

# Carga
$env:LOGIGHO_PRUEBA_CARGA = "1"
dotnet test "C:\Users\Iker\Desktop\Logigho-repos\DOTNET_API_PUBLICA\test\Logigho.Guias.Tests\Logigho.Guias.Tests.csproj" -c Release --filter "Categoria=Carga" --logger "console;verbosity=detailed"

# Chromium
dotnet test "C:\Users\Iker\Desktop\Logigho-repos\DOTNET_API_PUBLICA\test\Logigho.Guias.Tests\Logigho.Guias.Tests.csproj" --filter "Categoria=Chromium"

# Scripts del pipeline
python -m unittest discover -s "C:\Users\Iker\Desktop\Logigho-repos\DOTNET_API_PUBLICA\pipelines\scripts" -p "test_*.py"
```

## Stack local con Docker

Regla permanente (Iker, 2026-11-28): todo trabajo se prueba primero aquí. Iker lo ejecuta con sus manos. La IA explica cada paso y **no** corre scripts por él.

| Servicio | Puerto |
|---|---|
| `api-local` (API y worker en un proceso) | 5080 |
| `simulador` de las 4 transportadoras | 5090 |
| Mongo (replica set `rs0`, base `LogighoLocal`) | 27027 |
| S3 local (SeaweedFS) | 8334 |

```powershell
cd "C:\Users\Iker\Desktop\Logigho-repos\DOTNET_API_PUBLICA"
.\scripts\local\levantar.ps1              # sube todo y espera a que esté sano
.\scripts\local\levantar.ps1 -Resembrar   # deja los cupos en su saldo inicial
.\scripts\local\probar.ps1 -Postman       # E2E y colección de Postman
.\scripts\local\bajar.ps1                 # baja todo y borra los datos
```

Herramientas de validación:

- **Docker Desktop** (grupo `logigho-api-local`: Logs, Inspect, Exec).
- **MongoDB Compass**: `localhost:27027`, base `LogighoLocal`. Revisa `ApiSolicitudesGuia`, `PedidosInter`, `CargaPedido`, `ApiCupoTiendas`, `ApiMovimientosCupo`.
- **Postman**: `postman/ApiPublica-Local.postman_collection.json` y su entorno. Carpeta **PORTAL Logi Connect** para el portal.

Autenticación local: cabeceras `X-Local-Cliente` y `X-Local-Scopes` (API) y `X-Local-Sub` (portal).

La semilla es ficticia: `cliente-local-uno` (tiendas 9001, 9002, 9003 dropshipping), `cliente-local-dos` (9101, prueba de aislamiento), cupos en modo Observar.

### Simulador de transportadoras

Control en `http://localhost:5090/_control/`. Escenarios por regla: `exito`, `rechazo`, `timeout`, `5xx`, `sin-respuesta`. Estados de guía: `no-recibida`, `recibida`, `anulada`.

!!! warning "Qué no prueba el stack local"
    El simulador no es la transportadora real (horarios, textos de `Descripcion`, estados nuevos solo se ven en PreProd). Mongo local no es DocumentDB. Los cupos en Observar no prueban `CUPO_INSUFICIENTE` en Aplicar (eso lo cubre `GestorCupoMongoTests`).

### Aislamiento de AWS

`GuardaModoLocal` exige `ENTORNO=Local` y sale con código 78 si ve variables de Lambda o ECS. Mongo, S3 y simulador solo aceptan `localhost` o un nombre de servicio sin puntos. `AislamientoLocalTests` lo vigila.

## PreProd

Después del local, Iker prueba en PreProd: guías reales por transportadora que él anula en cada portal. Las pruebas de contrato del CD (`scripts/contrato.py`) no crean guías.

## Discrepancias

- El README indica que el CI corre la suite completa con piso de cobertura de 94,25 %. El commit `be0acfa` (2026-12-01) cambió el CI: corre solo el subconjunto crítico y **retiró el piso**. Gana `ci.yml`. Ver [CI/CD](ci-cd-y-despliegue.md).
- El mapa de testing propone niveles de pipeline (rápido, completo, manual) y rasgos `Mongo`, `Local`, `Lento`. En el código solo existen los rasgos `Carga` y `Chromium`; la propuesta no está implementada **(observado: grep de `Trait` en `test/`)**.
