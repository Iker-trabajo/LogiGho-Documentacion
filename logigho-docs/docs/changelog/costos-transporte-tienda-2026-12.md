# Costos transporte tienda: categorías, Excel y búsqueda — diciembre 2026

## [2026-12-14] — Categorías de costos por tienda

**Estado:** en la rama `feature/costos-transporte-tienda` del front (commits `cbec03e1`, merge con `main` `93b6da2e` y `fbd36df5`), subida a Azure DevOps. **No está en PreProd ni en producción.** Sin PR todavía.

Documentación: [Categorías](../frontend/views/director-de-operaciones/costostransportetienda/components/categorias-costos.md) · [Formulario de categoría](../frontend/views/director-de-operaciones/costostransportetienda/components/formulario-categoria.md) · [Aplicar categoría](../frontend/views/director-de-operaciones/costostransportetienda/components/aplicar-categoria.md) · [Servicio](../frontend/views/director-de-operaciones/costostransportetienda/services/categorias-costos-service.md) · [Reglas](../frontend/views/director-de-operaciones/costostransportetienda/helpers/categorias-helper.md) · [Categoría de una tienda](../frontend/core/categoria-tienda.md) · [Cobertura](../frontend/views/director-de-operaciones/costostransportetienda/components/cobertura-costos.md) · [Panel comercial](../frontend/views/comercial/panel-comercial/panel-comercial.md#estado-y-categoria-de-costos-de-la-tienda).

### Nuevas funcionalidades
- **Pestaña «Categorías»:** plantillas de fletes y porcentajes que se escriben una vez y se copian a las tiendas. Crear, editar, ver precios, asignar y ver sus tiendas. Colección nueva `CategoriasCostosTransporte`.
- **Asignar, aprobar, quitar y actualizar** en una sola ventana, siempre con vista previa (qué se reemplaza, qué se crea y qué no se toca) y confirmación. Antes de guardar se relee todo; al terminar se comprueba contra la base.
- **Panel comercial:** Comercial pone la **categoría de costos** de cada tienda, que queda **por aprobar** y no cambia los fletes, y puede **activar o inactivar** la tienda.
- **Avisos** en Costos registrados y Cobertura: tiendas por aprobar y tiendas con valores distintos a los de su categoría.
- **Cobertura:** filtro y columna de categoría, con el color de su estado (verde aprobada, amarillo por aprobar, rojo valores distintos) y su explicación en el encabezado. El Excel lleva la categoría.
- **Crear costo:** opción de llenar los precios con los de una categoría; siguen siendo editables.
- **Tour guiado** en el formulario de la categoría.
- **Logi:** 4 guías (crear, asignar o aprobar, poner la categoría desde Comercial y activar o inactivar una tienda) y consejos de las dos pantallas.

### Cambios
- Los filtros «Transportadora» y «Transp. (estado)» de Cobertura quedan en **una sola lista**, y cada opción de tienda, categoría y cobertura dice cuántas tiendas trae.
- Los buscadores del módulo no tienen en cuenta las tildes.
- Los fletes se escriben con puntos de miles (`lgPesos`); se guarda el número.
- Celular, modo claro y oscuro, Aurora y Ámbar; textos en español, inglés y portugués.

### Correcciones
- **Avisos de las cabeceras:** con una o dos filas estiraban la página, que empezaba a saltar. Ahora van en la capa superior del navegador (`appAvisoCabecera`), no ocupan espacio y salen abajo, arriba o a un lado según quepan.
- Cobertura lee **todas las páginas** de tiendas, costos y transportadoras (antes solo la primera).

### Sin cambios
- `CostosTransporteTienda` conserva sus campos y tipos: ahí siguen los precios reales de cada tienda. Cotización y liquidación no cambian.

### Pruebas
- Pruebas del módulo, Panel comercial, Logi y `categoria-tienda`: **275 de 275** en verde antes del merge con `main`. Falta correr las 4 de `aviso-cabecera.directive.spec.ts` y repetir las demás con la rama al día.

### Pendientes
- **Backend:** validar que el rol Comercial no pueda escribir en `CostosTransporteTienda`, y confirmar que ningún proceso reescribe la tienda completa sin `IdCategoriaCostos` y `ValidacionCategoria`.
- Probar en PreProd y abrir el PR de `feature/costos-transporte-tienda`.

### Documentación
- Nuevos: `categorias-costos.md`, `formulario-categoria.md`, `aplicar-categoria.md`, `categorias-costos-service.md`, `categorias-helper.md`, `exportar-cobertura-helper.md`, `aviso-cabecera-directive.md` y `frontend/core/categoria-tienda.md`. Actualizados: vista, Cobertura, helpers y modelos de Costos transporte tienda, `panel-comercial.md`, `forma-tienda.md`, `guided-tour.md`, `logi.md` y `conocimiento.md`.

---

## [2026-12-11] — Exportar Cobertura a Excel, buscar varios Id y colores de Aurora

**Estado:** en `main` y en **PreProd** (PR 923, commits `afdf1a77` y `8e921f59`).

Documentación: [Excel de Cobertura](../frontend/views/director-de-operaciones/costostransportetienda/helpers/exportar-cobertura-helper.md) · [Cobertura](../frontend/views/director-de-operaciones/costostransportetienda/components/cobertura-costos.md).

### Nuevas funcionalidades
- **Exportar Excel** en la cabecera, con el número de tiendas que salen. Respeta los filtros y trae las hojas Cobertura, Pendientes y EXPLICACION.
- **Buscar varias tiendas:** al pegar una columna de Id desde Excel se unen con comas y se busca cada uno exacto. El buscador explica cómo al pasar el mouse.

### Cambios
- **Aurora:** los azules del módulo pasan al verde lima, con cabeceras de tabla blancas. Clásica conserva los suyos.
