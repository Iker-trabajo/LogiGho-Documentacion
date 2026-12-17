## Autor: Yadilton Torres

Fecha creacion: 2026-11-24

Estado: preprod

## Modelos: costos-transporte.models.ts

**Ubicación:** `models/costos-transporte.models.ts`

---

| Tipo | Qué es |
|---|---|
| `Modulo` | Formulario del modal de crear. Mismos campos y tipos que usaba el componente (no se cambiaron para no tocar el envío) |
| `CampoNumero` | `{ key, titulo }` de un flete o porcentaje |
| `TipoCelda` | `'dinero' \| 'porcentaje' \| 'estado' \| 'tienda' \| 'texto'` |
| `ClaveCosto` | `IdTienda`, `IdTransportadora`, `EstadoGuia`: lo que hace único a un costo |

El ejemplo de cómo se guarda un registro está en la [vista](../costostransportetienda.md#como-se-guarda-un-registro).

---

## Modelos: categorias-costos.models.ts

**Ubicación:** `models/categorias-costos.models.ts`

---

| Tipo | Qué es |
|---|---|
| `ClaveNumero` | Los 9 valores de un costo (6 fletes y 3 porcentajes) |
| `BloqueCosto` | Precios de una categoría para una transportadora y un tipo de guía, tal como se guardan |
| `CategoriaCostos` | Categoría leída: `_id`, Id enumerado, nombre, estado, fechas y costos |
| `DocumentoCategoria` | Lo que se envía a `CategoriasCostosTransporte` |
| `TiendaCategoria` | Lo que se necesita de una tienda para asignarle una categoría, con `validada` |
| `PasoCosto` | Qué pasa con un costo de la tienda: `crear`, `actualizar`, `igual` o `duplicado` |
| `PlanTienda` | Todos los pasos de una tienda con una categoría. De ahí salen la vista previa y el aviso de valores distintos |
| `RevisionTienda` | Qué ventana abrir para una tienda: `asignar` (aprobar) o `actualizar` |
| `FormularioCategoria` / `CambioFormulario` / `ProblemaFormulario` | Formulario de la categoría, lo que cambió y lo que impide guardar |

El ejemplo de cómo se guarda una categoría está en [Categoría de una tienda](../../../../core/categoria-tienda.md#coleccion-categoriascostostransporte).
