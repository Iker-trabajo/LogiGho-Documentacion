# Arquitectura de `core/logi-connect`

Patrón de **puertos y adaptadores**. Las pantallas solo conocen **puertos** (interfaces). Los **adaptadores** los implementan contra el backend o en memoria. **(observado: `SitioLogiGho/src/app/core/logi-connect/`)**

```mermaid
flowchart LR
  P[Pantallas<br/>views/logi-connect] --> S[LogiConnectStore<br/>signals]
  P --> PU[Puertos<br/>puertos.ts]
  S --> PU
  PU --> H[Adaptadores HTTP<br/>adaptadores/http]
  PU --> M[Adaptadores simulados<br/>adaptadores/simulado]
  H --> PH[PortalHttp<br/>portal/v1]
  PH --> CG[ConsumoGenericoService<br/>Token + headersecurity]
```

## Carpetas

| Carpeta o archivo | Qué contiene |
|---|---|
| `dominio/` | Modelos, errores, reglas y constantes. TypeScript puro |
| `puertos/puertos.ts` | Interfaces y `InjectionToken` de cada puerto |
| `adaptadores/http/` | Adaptadores contra `/portal/v1`, `PortalHttp`, mapeos y `wallet-respaldo.ts` |
| `adaptadores/simulado/` | Datos y adaptadores en memoria, perfiles de demostración |
| `adaptadores/local/pruebas-local.ts` | Pruebas y Consola locales (no dependen del backend) |
| `logi-connect.providers.ts` | `provideLogiConnect()`: elige HTTP o simulado por puerto |
| `logi-connect.store.ts` | Estado: cliente, tiendas, entorno, rol |
| `capacidades-portal.ts` | Banderas de lo que el backend ya sabe hacer |
| `contenido/` | Documentación, OpenAPI, Postman, prompts de IA, errores en lenguaje humano |
| `utilidades/` | Portapapeles, PDF de etiqueta |

## Puertos

| Token | Puerto | Para qué |
|---|---|---|
| `CUENTA_PUERTO` | `CuentaPuerto` | Quién soy y mis tiendas |
| `APLICACIONES_PUERTO` | `AplicacionesPuerto` | Crear, rotar, revocar, pausar, permisos, transportadoras, tiendas |
| `PEDIDOS_PUERTO` | `PedidosPuerto` | Listar y detallar; anular y etiqueta (apagados) |
| `USO_PUERTO` | `UsoPuerto` | Resumen y actividad |
| `CUPO_PUERTO` | `CupoPuerto` | Cupo, movimientos y `respaldoWallet` |
| `SOLICITUDES_PUERTO` | `SolicitudesPuerto` | Listar y crear |
| `SOPORTE_PUERTO` | `SoportePuerto` | Reportes (apagado) |
| `PRUEBAS_PUERTO` | `PruebasPuerto` | Guías de ejemplo y resumen (local) |
| `ADMIN_PUERTO` | `AdminPuerto` | Todo lo de administración |

Regla: **todo lo que lista, pagina.** Los errores de negocio salen como `ErrorLogiConnect` con un texto para una persona.

## Selección de adaptador

`provideLogiConnect(config)` mira `environment.logiConnect`:

- `simulado: false` → todo HTTP.
- `simulado: true` → todo en memoria, salvo las partes de `reales` (`cuenta`, `cupo`, `solicitudes`, `admin`, `admin-solicitudes`, `aplicaciones`, `pedidos`, `uso`, `pruebas`, `soporte`).

Se declara **una sola vez**, en la ruta raíz del área, para que pantallas y store compartan instancia. `Pruebas` es siempre local.

## Store

`LogiConnectStore` usa **signals** (sin NgRx): `cliente`, `tiendas`, `entorno` (`prueba` o `produccion`, guardado en `sessionStorage`), `esAdmin`, `estadoCarga`, `revision`.

- `iniciar()` comparte una sola carga entre llamadas simultáneas.
- `asegurar()` espera la carga y falla con un mensaje claro si no se pudo; así una pantalla no cree que "no hay tiendas".
- `esAdmin` solo muestra u oculta "Administración".

## Errores

`PortalHttp` traduce cualquier falla a `ErrorLogiConnect`. Códigos del servidor mapeados: `SIN_ACCESO_PORTAL`, `NO_ENCONTRADO`, `VALIDACION`, `TIENDA_NO_ASIGNADA`, `TOPE_ALCANZADO`, `NOMBRE_REPETIDO`, `CUENTA_INACTIVA`, `CREDENCIALES_NO_DISPONIBLES`, `ESTADO_INVALIDO`, entre otros. Reglas por estado HTTP:

| HTTP | Resultado |
|---|---|
| 0 o 5xx | `no-disponible` con texto genérico (salvo códigos con mensaje propio) |
| 401 | "Tu sesión venció" |
| 403, 404, 409, 400, 422 | Código propio con el `detail` del servidor |

Nunca se muestra texto técnico. Los textos viven en `contenido/errores-humanos.ts`.

## Paginación

- El backend pagina siempre (página desde 1; 10 por defecto, 50 máximo en el portal).
- Las listas de tiendas usan el componente `app-lgc-paginacion`: "Mostrando 1–10 de 86", Anterior, Siguiente. Solo aparece con más de una página. Enlaza con `[(pagina)]`.
- El tamaño de página se pide explícito.

## Wallet de respaldo

El backend avisa `walletNoDisponible` cuando no pudo leer el saldo (base lenta). El front **no muestra 0**. **(observado: `adaptadores/http/wallet-respaldo.ts`, `pantallas/cupo/cupo.component.ts`)**

1. La pantalla pide el saldo solo de las tiendas de la **página visible** (máximo 10).
2. `consultarRespaldo` las consulta **de una en una** con el método genérico del sitio (`metodoGenerico`, colección `ResumenSaldoActualLogigho`, filtro por `Idtienda`).
3. Cada consulta tiene un tope de 3 s (`TIEMPO_RESPALDO_MS`). Al primer fallo o tardanza **se corta** y no se intentan las demás (`fallo: true`).
4. La pantalla dice "no disponible" y ofrece reintentar.

Se hace así para no amplificar la carga justo cuando la base está lenta.

Administración usa además `saldosWalletGenerico` y `tiendasActivasGenerico`, que leen colecciones enteras (`ResumenSaldoActualLogigho`, `Tienda` con `Estado=ACTIVO`) por páginas de 200, con tope de 20 páginas y caché en memoria de 5 minutos.

## Mapeos

`mapeo-cupo-tienda.ts` traduce el cupo del backend al modelo del front (`ConfigCupoTienda`, `CambioCupoTienda`). Los códigos de transportadora del backend (`ENVIA`) se guardan en minúsculas en el front y se envían en mayúsculas.

## Compartido de vistas

`views/logi-connect/compartido/`: `modal-secreto` (el secreto se ve **una vez**), `valor-copiable`, `paginacion-tabla`, insignias de entorno y estado, gráficos de barras y categorías, `etiqueta-muestra`, `origen-pedido`.

## Discrepancias

- `adaptadores/local/pruebas-local.ts` y el adaptador HTTP de pruebas ("pendiente") conviven. El primero sirve para la Consola, hoy oculta.
- `AdminSolicitudesReales` (modo mixto) existe para trabajar con solo las solicitudes reales; con `simulado: false` no se usa.
