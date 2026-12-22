---
autor: Yadilton Torres
fecha_creacion: 2026-11-24
ultima_actualizacion: 2026-12-22
estado: desarrollo
nivel: 2
---

# Acceso a módulos (seguridad de rutas)

**Autor:** Yadilton Torres

**Ubicación:** `SitioLogiGho/src/app/core/application/services/guards/acceso-modulos.ts`

**Rama:** `feature/logo-animado` (commit `553a7b71`).

---

## ¿Qué hace?

Una sola regla para saber si el usuario puede abrir una ruta según la colección `module`. La usan:

- El [layout](../layout/default-layout.md) en `validateModuleAccess()`: si no puede, lo manda a login.
- [Logi](../components/logi/seguridad-por-rol.md): no muestra guías, preguntas ni consejos de lo que no puede usar.

---

## El hueco que cerró

Antes, el layout daba acceso si la ruta **empezaba** por la ruta de cualquier módulo del usuario. Un módulo padre abría todas sus hijas aunque tuvieran sus propios roles:

| Rol | Pantalla | Antes | Ahora |
|---|---|---|---|
| Tienda | `/app/tienda/rechazados`, `/app/tienda/flujo-masivo-guias` | Entraba (por Mi Tienda `/app/tienda`) | Bloqueado |
| Jefe Logística | `/app/administracion/permisos` | Entraba (por Administración) | Bloqueado |
| Jefe Logística | `/app/administracion/tiendas` (suya) | Entra | Entra |
| Todos | Inicio y Muro | Entra | Entra |

---

## Regla

1. La ruta se normaliza: sin `/app`, sin `?query` ni `#hash`, sin `/` final y en minúsculas.
2. **Rutas libres** (`RUTAS_LIBRES`): inicio, `/muro-compartido` y `/maps` abren para cualquiera con sesión.
3. Se busca el módulo **ACTIVO más específico** cuya `ruta` contiene a la pedida (prefijo más largo, cortando en `/`).
4. Se permite solo si el usuario tiene un módulo con esa misma ruta. Varios módulos pueden compartirla (ej. Mi Tienda y Pedidos Masivos): basta con uno.
5. Si **ningún** módulo la cubre, se usa la regla anterior (empieza por la ruta de un módulo del usuario). La necesitan las pantallas `/controller/*` sin módulo propio, que entran por «Controller» (ruta `/app/controll` en la colección).

```ts
rutaPermitida('/app/tienda/rechazados', todos, delUsuario) // false para Tienda
rutaPermitida('/app/tienda/detalle/5', todos, delUsuario)  // true: cuelga de Mi Tienda
```

---

## Módulo de Dropshipping

[Dropshipping](../views/dropshipping/hub/dropshipping-hub.md) reúne en un módulo pantallas que antes tenían el suyo. `segunHubDropshipping()` decide con cuál se evalúa cada una:

| ¿Existe `/app/dropshipping/hub` en la colección? | Con qué módulo se evalúa |
|---|---|
| Sí | Con ese, tanto en sus pestañas como en las direcciones de antes (`/dropshipping/proveedores`, `/productos` y `/product-hub`) |
| No | Cada pestaña con el módulo que tenía antes. Administrar comunidades, con `/administracion/administrar-comunidades` |

`/app/administracion/administrar-comunidades` siempre se evalúa con su propio módulo. `rutaEnHubDropshipping(ruta)` convierte una dirección de antes en la de su pestaña; la usa Logi.

---

## API

| Elemento | Qué hace |
|---|---|
| `normalizarRutaModulo(ruta)` | Normaliza como en el paso 1 |
| `esRutaLibre(ruta)` | `true` para inicio, Muro y Maps |
| `rutaPermitida(ruta, todos, delUsuario)` | La regla. `todos` = módulos ACTIVO sin filtrar; `delUsuario` = los de sus roles (o con `Todos`) |
| `AccesoModulosService.registrar(todos, delUsuario)` | Lo llama `PlataformaFacade.publicarModulos(modulos, todos)` al cargar los módulos (desde la integración del 2026-11-25 ya no solo el layout clásico, así que también sirve en Aurora) |
| `AccesoModulosService.puede(ruta)` | `false` mientras no carguen los módulos |

---

## Cambios en el layout

- `fetchModules()` guarda `todosLosModulos` (antes de filtrar por rol) y llama a `accesoModulos.registrar(...)`.
- `validateModuleAccess()` usa `esRutaLibre()` y `rutaPermitida()` en lugar de comparar con `startsWith`.

---

## Pruebas

`acceso-modulos.spec.ts`, con módulos reales de la colección:

- Tienda entra a sus pantallas y a los detalles de Mi Tienda, pero no a Rechazados ni a Flujo Guías.
- Jefe Logística entra a Tiendas pero no a Permisos.
- Respaldo de `/controller/*`, ruta sin módulo, Muro sin módulos y `/tienda` frente a `/tiendas`.
- Dropshipping con y sin su módulo en la colección, y Administrar comunidades.
- El servicio responde `false` hasta que carguen los módulos.

`default-layout.component.spec.ts` agrega: deja pasar a una pantalla propia, saca de una hija con roles propios (va a `/login` y marca `accesoDenegado`), Muro abierto y módulos entregados a Logi.

---

## Observaciones

- Las pantallas de módulos **INACTIVO** (ej. Cotizador, Mi Score) siguen abriendo a mano para quien tenga el módulo padre, porque el layout solo consulta `module?estado=ACTIVO`.
- Lo correcto es arreglar la ruta del módulo «Controller» (`/app/controll` → `/app/controller`) en la colección; entonces el respaldo del paso 5 deja de hacer falta para esas pantallas.
- La validación corre después de navegar (`NavigationEnd`): la pantalla alcanza a cargar antes de sacar al usuario. El backend debe seguir validando el rol en cada servicio.

## Una sola regla en todos los shells (integración 2026-11-25)

Al unir esta regla con el [motor de experiencias](../experiencias/index.md) quedó **una sola** fuente de acceso para Clásica, Aurora y Logi:

- `PlataformaFacade` guarda `todosLosModulos` (los ACTIVO sin filtrar por rol) además de los del usuario y los registra en `AccesoModulosService`.
- `PlataformaFacade.validarAcceso()` (la usan los shells nuevos) y `validateModuleAccess()` del layout clásico usan `rutaPermitida` y `esRutaLibre`. La regla vieja de prefijo (`tieneAccesoARuta`) quedó solo para sus pruebas.
- `DatosBienvenida` (servicio compartido de inicio de sesión) suma `tiendas` y `esInterno` para el formulario Accesos.
- **Efecto a vigilar:** antes toda ruta bajo `/app/` quedaba excluida de la validación; ahora se valida. Una pantalla sin módulo propio en `Modulo` queda cerrada. Revisadas en el código sin enlaces desde el menú: `/dropshipping/correlacion`, `/dropshipping/dashboard`, `/integracion/pedidos-hoko`, `/integracion/cartera-hoko`, `/director-de-operaciones/costostransportetienda`, `/usuario/modulopedidos`.
