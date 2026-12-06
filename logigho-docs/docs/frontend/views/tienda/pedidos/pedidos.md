---
autor: Yadilton Torres
fecha_creacion: 2026-12-06
ultima_actualizacion: 2026-12-06
estado: desarrollo
nivel: 2
---

# Vista: Pedidos (cabecera, buscador y filtros)

**Autor:** Yadilton Torres
**Selector:** `app-pedidos`
**Ubicación:** `SitioLogiGho/src/app/views/tienda/pedidos`

---

## ¿Qué hace?

Lista los pedidos de las tiendas del usuario con sus guías, filtros y acciones (crear pedido, importar, exportar, anular guías). Esta doc cubre el **reorganizado de la vista clásica** de diciembre 2026: cabecera, buscador y filtros. La tabla, los manejadores y los servicios son los de siempre. La versión Aurora (`experiencias/aurora/pedidos-aurora.component`) no usa estos métodos y su comportamiento no cambia, salvo el 1 a 1 (ver abajo).

---

## Cabecera

Antes eran botones redondos con tooltip. Ahora son acciones con nombre, en este orden:

| Elemento | Qué hace |
|---|---|
| Título «Pedidos» y chip «N registros» | El chip queda centrado con el título |
| **Más funciones** (menú, ícono de capas) | Todo lo de importar y exportar en un solo menú: Cargar pedidos, Generar guías, Exportar PDF y, separado, Procesos Logigho (solo rol Logigho) |
| **Anular guías** | A la vista, fuera del menú (como estaba antes). Botón con colores de error. Solo con permiso (`canAnularGuias`) |
| **Crear pedido** | Abre el [1 a 1](../../../components/modal-creacion-pedidos.component.md) |

En celular, «Más funciones» ocupa toda la fila cuando va seguido de «Crear pedido».

| Método | Qué hace |
|---|---|
| `elegirAccion('carga' \| 'generar' \| 'export')` | Cierra la lista y llama al mismo `onOptionSelected` de siempre |
| `abrirAnularGuias()` | Cierra las listas y abre el mismo modal de siempre (`openImportInveModal`) |
| `recargarLogigho()` | Cierra las listas y llama a `showButtons()` (Procesos Logigho) |

---

## Buscador y filtros

- **Buscador único** con dos modos (`modoBusqueda`):
    - «Actuales»: filtra lo cargado mientras se escribe (`filterPedidos()`).
    - «Histórico»: busca por campo, también en el servidor (`app-dynamic-filter-dropdown`, el mismo de antes).
- **Fechas en un solo calendario:** el primer clic es el inicio y el segundo el fin (`elegirFecha()`). Mientras se elige el fin, el rango provisional se pinta al pasar el puntero (`fechaHover`, `enRango()`). «Quitar fechas» limpia el rango (`limpiarFechas()`).
- **Tienda, Producto, Estado y Transportadora** son listas desplegables. Solo una queda abierta a la vez (`cerrarListas()`, `alternarLista()`, `alternarBuscador()`). Un clic afuera las cierra; se revisa la ruta del evento porque al elegir una opción el `*ngIf` ya la sacó del DOM.
- **En celular** los filtros se pliegan detrás del botón «Filtros», con un contador de filtros activos.
- **Estados:** pestañas con conteo y porcentaje. Los subestados salen debajo del estado elegido (`estadosVista`: Activo, En tránsito y Finalizados, cada uno con sus subestados y su tono).

---

## Crear pedido en Aurora

En Pedidos de Aurora, «Crear pedido» ya no abre el modal clásico: muestra `NuevoPedidoAuroraComponent` como página propia en el lugar de la lista. La lista solo se oculta (`[hidden]`), así sus filtros y la tabla conservan su estado. Ver [Versión Aurora](../../../components/modal-creacion-pedidos.component.md#version-aurora-nuevopedidoauroracomponent).

---

## Integración Hoko

En `views/integracion/pedidos-hoko`, la opción «Generar guías» del menú usa el ícono de código de barras, y los íconos del menú quedan alineados (mismo ancho).

---

## Historial de cambios

| Fecha | Autor | Cambio |
|---|---|---|
| 2026-12-06 | Yadilton Torres | Creación de la doc. Cabecera con «Más funciones» (importar y exportar), «Anular guías» a la vista y chip de registros centrado; buscador único Actuales/Histórico, fechas en un solo calendario, una sola lista abierta a la vez, filtros plegables en celular y estados con subestados. En Aurora, el 1 a 1 como página propia. |

---

## Observaciones

- Todo es presentación: cada acción llama al mismo manejador de antes y los modales (`app-anular-guias`, `app-creacion-pedidos`, `app-modal-creacion-pedidos`) son los mismos.
- Textos nuevos en `src/i18n/tienda/a.{es,en,pt}.json` bajo `tienda.pedidos` (`mas`, `actuales`, `historico`, `filtros`, `fechas`, `limpiarFiltros`…).
- Pruebas: `pedidos-aurora.permisos.spec.ts` revisa que Clásica y Aurora muestren las mismas acciones a cada rol. Con la cabecera nueva busca las acciones por su nombre y abre «Más funciones» antes de mirar.
