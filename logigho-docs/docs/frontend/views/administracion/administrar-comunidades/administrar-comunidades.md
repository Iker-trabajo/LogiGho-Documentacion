# Módulo: Administrar Comunidades

---

## Autor: Adalberto González
Fecha creación: 2026-08-19  
Estado: producción  
Tipo: vista (CEO, Desarrollador y dueños de una tienda Proveedor)

---

## ¿Qué hace? (para el usuario)

Panel de administración para crear y activar/desactivar las comunidades de Product HUB, para los roles `CEO` y `Desarrollador`, que administran todas, y para quien tiene una tienda Proveedor activa, que solo ve y administra las de sus tiendas. Tener «Todas» las tiendas no da este permiso. Es un módulo **independiente**, deliberadamente desacoplado del módulo de usuario final `dropshipping/product-hub` (ver ADR). Muestra:

- Tabla paginada de todas las comunidades (activas e inactivas), con búsqueda por nombre de comunidad/tienda dueña y filtro de estado.
- Botón "Nueva comunidad": elige la tienda dueña (solo tipo `Proveedor`), nombre, descripción y administradores. Opcionalmente crea también una comunidad social vinculada en el muro compartido.
- Edición de nombre/descripción/administradores de una comunidad existente (la tienda dueña no es editable una vez creada).
- Activar/desactivar una comunidad, con confirmación previa.

---

## Ruta

```
administracion/administrar-comunidades
```

También se abre como pestaña de [Dropshipping](../../dropshipping/hub/dropshipping-hub.md) en `dropshipping/hub/comunidades`, donde también entra quien tiene una tienda Proveedor. Esa versión (`app-administrar-comunidades-hub`) hereda de este componente: pinta el listado sin esperar a las tiendas y los usuarios, que solo hacen falta en la ventana de crear y editar.

---

## Decoradores y configuración técnica

```typescript
@Component({
  selector: 'app-administrar-comunidades',
  imports: [CommonModule, ComunidadFormModalComponent, CardComponent, CardBodyComponent],
  templateUrl: './administrar-comunidades.component.html',
  styleUrl: './administrar-comunidades.component.scss',
})
export class AdministrarComunidadesComponent implements OnInit
```

**Ubicación:** `src/app/views/administracion/administrar-comunidades/administrar-comunidades.component.ts`

---

## Propiedades clave

| Propiedad | Tipo | Descripción |
|---|---|---|
| `tieneAcceso` | `boolean` | `true` si `administraTodas` (rol) o si `misProveedoras` tiene alguna tienda; se resuelve al entrar con `comprobarAcceso()` — bloquea toda la vista si es `false` |
| `comunidadesFiltradas` | `Signal<Comunidad[]>` | Aplica búsqueda + filtro de estado sobre todas las comunidades |
| `comunidadesPaginadas` | `Signal<Comunidad[]>` | Slice de `comunidadesFiltradas` según `currentPage`/`pageSize` |
| `formMode` | `Signal<FormMode>` | `'nueva'` o `'edicion'` |
| `form` | `FormGroup` | `idTiendaDuena`, `nombreComunidad`, `descripcionComunidad`, `adminsComunidad`, `crearComunidadSocial` |

---

## Servicios y endpoints

| Método (`AdministrarComunidadesRepository`) | Colección | Descripción |
|---|---|---|
| `administraTodas()` | — | Rol `CEO`/`Desarrollador` (`ROLES_ADMIN_COMUNIDADES`) |
| `idsMisProveedoras()` | `Tienda` | Ids de las tiendas Proveedor activas de la persona, vía `VisibilidadProveedoresRepository.misProveedoras()` |
| `getUsuarios()` | `Users` | Selector de administradores |
| `getTiendas()` | `Tienda` | Se filtra en el componente a `TipoTienda` incluye `'Proveedor'` |
| `getTodasLasComunidades()` | `ProductHubComunidades` | Activas e inactivas, sin filtrar |
| `crearComunidad(...)` | `ProductHubComunidades` | Inserta con `IdComunidad` nuevo (UUID v4) |
| `crearComunidadSocial(...)` | `Comunidades` | Solo si el checkbox del form está marcado |
| `editarComunidad(id, ...)` | `ProductHubComunidades` | Nombre/descripción/admins — no toca tienda dueña |
| `toggleEstadoComunidad(c, activar)` | `ProductHubComunidades` | Activa/desactiva |

Repository propio e independiente de `ProductHubRepository` — ver [ADR-002](../../../arquitectura/decisiones.md) para la razón del desacople.

---

## Flujo principal

```
ngOnInit()
  └─► !tieneAcceso → alerta "Sin permiso", no carga nada
  └─► tieneAcceso  → Promise.all
        ├─► repo.getUsuarios()
        ├─► repo.getTiendas()      → filtra tipo Proveedor
        └─► repo.getTodasLasComunidades()

Usuario crea comunidad
  └─► guardar() [formMode 'nueva']
        ├─► crearComunidadSocial marcado → repo.crearComunidadSocial(...)
        └─► repo.crearComunidad(idTiendaDuena, ..., adminsComunidad)
        └─► refetch completo (el insert no devuelve el _id de Mongo)

Usuario edita comunidad
  └─► guardar() [formMode 'edicion']
        └─► repo.editarComunidad(id, ...) → merge local, sin refetch

Usuario activa/desactiva
  └─► toggleEstadoComunidad(c) → confirmación Swal → repo.toggleEstadoComunidad()
```

---

## Historial de cambios

| Fecha | Autor | Cambio |
|---|---|---|
| 2026-08-19 | Adalberto González | Documentación inicial del módulo, ya en producción |
| 2026-12-22 | Yadilton Torres | También se abre como pestaña de Dropshipping (`dropshipping/hub/comunidades`). `_comunidades` y `repo` pasan de `private` a `protected` para poder heredar |
| 2026-12-22 | Yadilton Torres | Quien tiene una tienda Proveedor crea y administra las comunidades de sus tiendas. `puedeCrearComunidad()` pasa a `administraTodas()` e `idsMisProveedoras()` |

---

## Observaciones

- El `IdComunidad` se genera con `crearIdComunidad()` (UUID v4) en vez de un consecutivo, para evitar condición de carrera entre creaciones simultáneas y no exponer IDs predecibles/enumerables.
- Comparte la colección física `ProductHubComunidades` con el módulo de usuario final, pero no comparte código: modelos y repository están deliberadamente duplicados (~40 líneas), documentado en [ADR-002](../../../arquitectura/decisiones.md).
