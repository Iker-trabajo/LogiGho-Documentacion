# Arquitectura limpia

`DOTNET_API_PUBLICA` sigue Clean Architecture **estricta**. Una violación se rechaza en revisión y la detecta el CI con NetArchTest.

## Capas y proyectos

Hay dos módulos: **Guías** (el API `/v1`) y **Portal** (Logi Connect). **(observado: `DOTNET_API_PUBLICA/README.md`, «Estructura»)**

| Capa | Guías | Portal | Qué contiene |
|---|---|---|---|
| Dominio | `Logigho.Guias.Dominio` | `Logigho.Portal.Dominio` | Entidades y reglas puras. Sin dependencias externas |
| Aplicación | `Logigho.Guias.Aplicacion` | `Logigho.Portal.Aplicacion` | Casos de uso, validación y **puertos** (interfaces) |
| Infraestructura | `Logigho.Guias.Infraestructura` | `Logigho.Portal.Infraestructura` | Mongo, SQS, S3, Cognito, adaptadores de transportadoras |
| Host | `ApiLambdaGuias`, `ApiLambdaGuiasWorker`, `ApiLambdaGuiasCalculadora`, `ApiLambdaGuiasMcp` | `ApiLambdaPortal` | HTTP o evento → caso de uso |
| Apoyo | `Logigho.Guias.Liquidacion` (liquidación legacy para el cupo), `Seguridad` (AES-256) | | |
| Solo local | `ApiPublica.Local`, `tools/SimuladorTransportadoras` | | Stack de Docker; ningún host de producción lo referencia |

```mermaid
flowchart TB
  H[Host<br/>endpoints, filtros, errores] --> A[Aplicación<br/>casos de uso + puertos]
  I[Infraestructura<br/>adaptadores] --> A
  A --> D[Dominio]
  H -. solo composición en Program .-> I
```

## Reglas de dependencia

1. El **Dominio** no depende de Aplicación, Infraestructura, hosts ni de MongoDB, Amazon, ASP.NET o `Seguridad`.
2. La **Aplicación** no depende de Infraestructura, hosts ni de las mismas librerías externas.
3. El **host** solo traduce HTTP y llama casos de uso. No toca Mongo ni clases de Infraestructura; la única excepción es `Program`/`ComposicionApi` (espacio global), que registra la inyección de dependencias.
4. **Persistencia** y todo lo compartido de Infraestructura no conocen a ningún adaptador de transportadora. Solo `DependencyInjection` y `PublicacionRegistro` los nombran.
5. Un adaptador **no depende de otro**. Lo común vive en la raíz `Transportadoras/` (`ConsultaHttp`, `ErroresDeRed`...).
6. El **Portal** usa el cupo solo por los puertos de `Logigho.Guias.Aplicacion`. Nada de Guías depende del Portal.
7. Ningún ensamblado de producción conoce el modo local (`ApiPublica.Local`).
8. La fórmula del cupo (`FormulaCupo`) es pura: sin hilos, IO ni red.

**(observado: `test/Logigho.Guias.Tests/Arquitectura/CapasTests.cs`, `CapasPortalTests.cs`, `Local/AislamientoLocalTests.cs`)**

## NetArchTest

Las pruebas incluyen **controles**: comprueban que la regla "muerde" (por ejemplo, que Infraestructura sí depende de MongoDB). Sin ellos una regla mal escrita pasaría siempre.

```powershell
dotnet test "C:\Users\Iker\Desktop\Logigho-repos\DOTNET_API_PUBLICA\test\Logigho.Guias.Tests\Logigho.Guias.Tests.csproj" --filter "FullyQualifiedName~Tests.Arquitectura."
```

## Inyección de dependencias

Cada capa expone un `DependencyInjection` (`AddAplicacionGuias`, `AddInfraestructuraGuias`...). Las capas se hablan por abstracciones registradas en el contenedor de ASP.NET Core **(Iker, 2026-12-02, `docs/repo_rules.md`)**.

## Mismo binario en Lambda y Kestrel

`ApiLambdaGuias` arranca en Lambda con `AddAWSLambdaHosting` y en Kestrel/Docker sin cambios. Es la base del plan B hacia Fargate ([ADR-001](ci-cd-y-despliegue.md#adr-001-donde-corre-el-api)).

## Reglas de código

Clean code, SOLID y KISS; tests solo de lo clave (dinero, auth, reglas, contratos, arquitectura); documentar tras cada cambio **(Iker, 2026-12-02)**.

## Discrepancias

- El README dice que `src/Seguridad` está en `net10.0`; así es. La `Seguridad` fue de `Lambdas_NET_LogiGho` y sigue prohibida para Dominio y Aplicación.
