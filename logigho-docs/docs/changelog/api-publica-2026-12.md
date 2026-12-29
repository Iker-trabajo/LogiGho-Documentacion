# API pública de pedidos y Logi Connect — diciembre 2026

## [2026-12-29] — Acceso automático a tiendas por aplicación (spec 058)

**Estado:** API construida en rama, sin desplegar. Falta la pantalla del panel administrativo.

- Administración puede dar a una aplicación todas las tiendas, o las de unos ecosistemas; las nuevas entran solas cada 5 minutos.
- Nuevos `GET /portal/v1/admin/ecosistemas` y `PUT /portal/v1/admin/clientes/{id}/aplicaciones/{appId}/acceso-tiendas`.
- `GET /v1/tiendas` suma `soloConsulta`; error nuevo `403 TIENDA_SOLO_CONSULTA`.
- Los webhooks creados por la API sin filtro de tiendas siguen a la aplicación si tiene regla.

Documentación: [Backend del portal](../backend/api-publica/portal-backend.md#acceso-automatico-a-tiendas) · [Avisos automáticos](../backend/api-publica/webhooks.md).

## [2026-12-18] — Clientes de la tienda por API y `pedido.creado` con la etiqueta (spec 056)

**Estado:** construido en ramas, sin desplegar. El refresco nocturno nace apagado (`clientes_refresco_habilitado = false`).

- Nuevos `GET /v1/clientes`, `/v1/clientes/resumen`, `POST /v1/clientes/consulta`, `GET /v1/clientes/{clienteId}` (`/pedidos`, `/bloqueos`) y `POST`/`DELETE /v1/clientes/{clienteId}/bloqueo`. Lectura con `guias:leer`, bloqueo con `guias:crear`; sin scopes nuevos.
- Modelo de lectura recalculado cada noche (02:00 Bogotá): histórico congelado más ventana de 60 días. Datos de hasta 24 h; el bloqueo es inmediato.
- Un cliente bloqueado recibe `422 DESTINATARIO_BLOQUEADO` en `/v1/guias`, `/v1/pedidos` y `/v1/lotes` (interruptor `CLIENTES_BLOQUEO_EN_GUIAS_ACTIVO`).
- Webhook `pedido.creado` de las guías creadas por la API: sale con la etiqueta ya subida (`urlEtiqueta` y `etiquetaLista: true`); si se atrasa más de 120 s sale con la URL fija y `etiquetaLista: false`.

Documentación: [Clientes de la tienda (backend)](../backend/api-publica/clientes.md) · [Avisos automáticos](../backend/api-publica/webhooks.md).

## [2026-12-14] — Anulación de D2E en D2E y paso a devolución (M-548)

**Estado:** construido y probado, sin desplegar. Orden obligatorio: SQL en D2E (tabla `PreEnvio.AnulacionCliente`, proc `PreEnvio.pa_AnularPreenvioCliente`, 4 triggers de bloqueo) → endpoint `AnularPreenvio` en `DOTNET_API_Generacion_Preenvio` → `DOTNET_API_PUBLICA` → datos (`specs/038_plataforma_publica/activar-anulacion-d2e.js`). Si los datos se activan antes, toda anulación D2E responde 409.

- Sin admitir: anulada en D2E y en LogiGho; D2E no la deja admitir ni mover.
- En 1 Admitida: pasa a Devolución ratificada en las dos; D2E cobra; el cupo no se libera.
- Más allá de Admitida: 409 sin cambios.
- La respuesta `200` suma `resultado` (`anulado` | `devolucion`). Detalle en [Transportadoras](../backend/api-publica/transportadoras.md) y [Pedidos](../api/publica/pedidos.md).
- Pendiente aparte: la sincronización de D2E no debe pasar «Devolución Finalizada» a `Devolucion Completada` (solo el escaneo de `ApiLambdaDevolucionesMasivo`).
## [2026-12-16] — Gestionar y solucionar novedades (spec 055)

**Estado:** en desarrollo, sin desplegar. Ramas `feature/2026-12-16-gestion-novedades` (API, front, Terraform).

- `GET /v1/pedidos/{id}/novedad` y `POST /v1/pedidos/{id}/novedad/gestiones` (scope nuevo `novedades:gestionar`): comentario, reintento, redirección y devolución. Envía primero; las demás transportadoras solo aceptan comentario interno hasta que abran su servicio.
- La plataforma usa el mismo caso de uso por `/portal/v1/novedades/{guia}` desde la vista Novedades.
- Sin gestiones «en duda»: si la transportadora no responde, la gestión queda rechazada y se puede reenviar.

Documentación: [Novedades (integradores)](../api/publica/novedades.md) · [Gestión de novedades (backend)](../backend/api-publica/novedades.md).

## [2026-12-02] — Cupo por tienda, wallet, aplicaciones editables y developers.logigho.com

**Estado:** en producción desde 2026-12-02 (observado por Claude en la sesión de salida: `/v1/salud` responde 200, Lambdas y reconciliador desplegados, índices creados con el migrador, `LIMITE_CREACION_EN_LINEA` = 10). Backend PR 833; front PR 835/836, 837 (hotfix landing), 840/841 (idioma + developers) y 846/847. Merge y despliegues los ejecutó Iker.

Documentación: [API pública de pedidos](../backend/api-publica/index.md) · [Cupo y wallet](../backend/api-publica/cupo-y-wallet.md) · [Backend del portal](../backend/api-publica/portal-backend.md) · [CI/CD](../backend/api-publica/ci-cd-y-despliegue.md) · [Logi Connect](../frontend/logi-connect/index.md).

### Commits y PR

| Repo | Referencia | Qué trae |
|---|---|---|
| `DOTNET_API_PUBLICA` | PR 833 (`ef5a141`) | Cupo por tienda, wallet, liberación de anuladas, edición de aplicaciones y ventas propias |
| `DOTNET_API_PUBLICA` | `be0acfa` | El CI corre solo las pruebas críticas; se retira el piso de cobertura |
| `DOTNET_API_PUBLICA` | `19d8cb5` | `Idventadatos`, `OrigenVenta` y `ApiVenta` en `POST /v1/pedidos` |
| `DOTNET_API_PUBLICA` | `ce3f43c`, `1cf09ea` | Editar aplicaciones; reactivar no deja la llave habilitada en la carrera con administración |
| `DOTNET_API_PUBLICA` | `278dd2e`, `22c1df8` | Liberar reservas de guías anuladas fuera de la API; guardar su motivo |
| `DOTNET_API_PUBLICA` | `58ed8e5`, `b539d7d`, `c0fb806`, `9b3de66` | CRUD del cupo, tiendas sin cupo, wallet para toda tienda |
| `DOTNET_API_PUBLICA` | PR 829 | Logi Connect por módulo; administración ve todas las tiendas |
| `Angular SitioLogiGho` | PR 840 y 841 | `developers.logigho.com` abre la página de desarrolladores y selector de idioma |
| `Angular SitioLogiGho` | PR 837 | Hotfix: `logigho.com` vuelve a la landing; `/developers` solo por su ruta |
| `Angular SitioLogiGho` | PR 846 y 847 | Selector de idioma en producción, separado de Experiencia |

### Nuevas funcionalidades

- **Cupo por tienda (administración).** Cuatro endpoints admin: ver, cambiar (modo, crédito, aplicación, parámetros), suspender y dar de alta. Concurrencia por `version`. Cada cambio deja líneas en el libro y se repara solo si falla.
- **Alta automática de cupo.** Al crear una aplicación o cambiar sus tiendas, cada tienda sin cupo recibe uno (Prepago, crédito 0, Observar).
- **Wallet visible.** `GET /portal/v1/cupo` muestra todas las tiendas del cliente. Si el saldo no está calculado, el portal no muestra 0: ofrece un respaldo.
- **Editar aplicaciones.** Permisos, transportadoras, pausar y reactivar. Con guarda de concurrencia `Portal.Version`.
- **Liberación de guías anuladas fuera de la API.** El job de saldo libera su reserva en el siguiente ciclo del reconciliador.
- **Ventas propias.** Tres campos opcionales en `POST /v1/pedidos` y en los lotes.
- **Logi Connect por módulo.** Quien ve el módulo `/app/logi-connect` entra como cliente; administración ve todas las tiendas.
- **developers.logigho.com.** `vercel.json` redirige la raíz del host a `/app/developers` (redirección temporal, `permanent: false`). Muestra la Documentación de Logi Connect sin iniciar sesión.

### Cambios que rompen compatibilidad

!!! warning "Contrato de `GET /v1/cupo`"
    Ahora devuelve por tienda solo `tiendaId`, `nombre`, `saldoWallet`, `cupo`, `sinLiquidar`, `reservado` y `saldoDisponible`. Ya no incluye `modo`, `aplicacion`, `base`, `utilizacion` ni `suspension`. La documentación de OpenAPI y los prompts de IA del front deben seguirlo.

### Requisitos de despliegue

- **Orden:** CD del backend primero, luego Terraform, luego el front. Dentro del CD: migrador, calculadora, worker, reconciliador, API, portal.
- **Índice nuevo:** `ix_ApiCupoTiendas_UltimoCambio_Fecha` (en colección propia). El CD **falla** si falta; se crea a propósito con el migrador (`{"soloListar":false}`).
- **Terraform (lo aplica Iker):** encender el reconciliador (`reconciliador_habilitado = true`) y agregar `cognito-idp:UpdateUserPoolClient` al rol del portal.
- **Índices ajenos** del job de saldo (`LiquidacionesLogigho`, `CobrosServiciosDetalleGuias`): solo con `incluirAjenos`, en horario valle, antes de pasar tiendas a `Aplicar`.
- **Variable group:** `LIMITE_CREACION_EN_LINEA` se corrige a mano en la Lambda (el CD no pisa variables existentes).

### Pendientes

- Decisión de Iker: subir DocumentDB de `t4g.medium` a `t4g.large` (448 conexiones, CPU 96 %).
- Decisión de Iker: pasar la tienda piloto a `Aplicar` y su límite de crédito inicial.
- WAF (M-439): decisión de Iker.
- Host para resolver solicitudes `Incierta` (hoy nadie expone `IResolverIncierta`).
- Anular pedido, etiqueta, soporte y pruebas desde el portal (apagados en el front).
- Validación de beta: crear la aplicación en producción con la tienda piloto, una guía por transportadora, anular la guía de prueba y comprobar que `Reservado` vuelve.

### Discrepancias

- Fecha del release de producción: 2026-12-02 (CD-Prod del front #1245 y #1250; backend desplegado el mismo día).
- La redirección de `vercel.json` apunta a `/app/developers`; `app.routes.ts` registra `developers`. Verificar en producción.

## Antes de diciembre (referencia)

| Fecha | Hito | Evidencia |
|---|---|---|
| 2026-11-26 | Repo `DOTNET_API_PUBLICA` y decisión de Lambda (ADR-001) | `adr/ADR-001-host-del-api.md` |
| 2026-11-28 | Contrato de `POST /v1/pedidos` y stack local con Docker | README |
| 2026-11-29 | Job de saldo del cupo (M-433); PR 827 `release/2026-11-29-plataforma-publica` | `git log` |
| 2026-11-30 | Modo híbrido de creación, sticker de Envía con Chromium, lotes de pedidos y cupo | spec 038 |
| 2026-12-01 | Plan de salida a producción y plan #2; índice `Idtienda` creado por Iker en `PedidosInter` | `plan-produccion.md` |
