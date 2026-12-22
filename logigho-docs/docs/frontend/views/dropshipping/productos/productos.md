---

## Autor: Yadilton Torres

Fecha creacion: 2026-12-22  
Estado: desarrollo  
Tipo: vista

# Vista: Productos (dropshipping)

**Selector:** `app-productos-hub` (clásica), `app-productos-aurora` y `app-productos-ambar`  
**Ubicación:** `src/app/views/dropshipping/productos/` y `src/app/views/dropshipping/hub/vistas/productos-hub/`  
**Ruta:** `/app/dropshipping/hub/productos` (pestaña de [Dropshipping](../hub/dropshipping-hub.md))  
**Acceso:** el del módulo Dropshipping; los productos dependen de las tiendas de la persona (`tiendas_asignadas`)

---

## ¿Qué hace?

Muestra los productos que las tiendas de la persona pueden vender, con el precio del proveedor, el precio sugerido y las unidades. Se filtran por tienda y categoría, se ven en grande y se genera el pedido.

---

## Qué productos salen

Se revisa cada tienda de la persona (activa y con integración `Interrapidisimo`) y se suman los productos que le tocan. **Cuenta el primer tipo que cumpla**, en este orden:

| `TipoTienda` incluye | Productos que suma |
| --- | --- |
| `Propia` | Los de perfil `Propio` de esa tienda y todos los de perfil `Publico` |
| `Dropshipping` | Los de perfil `Publico` y los `Privado` que son de la tienda o la tienen en `TiendasAsignadas` |
| `Proveedor` | Los de la misma tienda |

Después se quitan los de proveedores que la persona no puede ver (ver [Visibilidad de proveedores](../../../core/visibilidad-proveedores.md)).

!!! note "Tienda Propia y Proveedor a la vez"
    Entra por la regla de `Propia`: ve los suyos de perfil `Propio` y los públicos, pero sus productos de perfil `Privado` no salen en esta pestaña.

---

## Archivos

| Archivo | Responsabilidad |
| --- | --- |
| `productos/productos.component.ts` | Lógica: tiendas, productos, reglas por tipo, buscador, filtros y ventana de pedido |
| `productos/visibilidad-privados.ts` | `esPrivadoVisiblePara` (privado asignado a una tienda), `visibleParaPropia` (lo que ve una tienda Propia) y `sePuedePedir` (si se muestra «Generar pedido») |
| `hub/vistas/productos-hub/` | Versión clásica. **Solo pinta**: cada control llama al mismo método |
| `productos/experiencias/aurora/` y `/ambar/` | Versiones de cada experiencia. Heredan de `ProductosHubComponent` |

---

## Pantalla (clásica)

- **Buscador** por nombre y filtros de **tienda** y **categoría**. En celular van en la hoja **Filtros**.
- **Tarjeta:** foto, etiqueta (Público, Privado, Propio o Agotado), precio del proveedor, «Véndelo en», diferencia por unidad y unidades. Un precio vacío o en 0 se muestra «—».
- 24 productos y el resto con **Mostrar más**.
- **Vista en grande:** agrega peso y medidas si el producto los trae; ← y → pasan de uno a otro.
- **Generar pedido:** abre `app-creacion-pedidos`.

Aurora permite ver la misma lista en **tarjetas** o en **tabla**.

---

## Endpoints

| Acción | Llamada |
| --- | --- |
| Tiendas de la persona | `consultarGenerico` en `metodoGenerico?coleccion=Tienda&Estado=ACTIVO&Integracion=Interrapidisimo&NombreTienda=<tiendas>` |
| Productos | `consultarGenerico` en `metodoGenerico?coleccion=Productos` |
| Visibilidad | `VisibilidadProveedoresRepository.filtrarProductos()` |

---

## Pruebas

`visibilidad-privados.spec.ts`, `productos-aurora.component.spec.ts`, `productos-aurora.helpers.spec.ts`, `productos-ambar.component.spec.ts` y `hub/vistas/vistas-hub.spec.ts`.

---

## Historial de cambios

| Fecha | Autor | Cambio |
| --- | --- | --- |
| 2026-12-21 | Yadilton Torres | Pestaña de Dropshipping con versiones clásica, Aurora y Ámbar; se quitan los productos de proveedores que la persona no puede ver |
| 2026-12-22 | Yadilton Torres | Un producto sin `perfilproducto` ya no detiene la carga (*«Cannot read properties of undefined (reading 'trim')»*); se trata como no público |
| 2026-12-22 | Yadilton Torres | Las tiendas `Propia` también ven los productos públicos, en la lista y en el filtro por tienda |

---

## Observaciones

- La consulta trae toda la colección `Productos` y el filtro se hace en el navegador.
- `filtrarPorProveedor` y `ordenarPor` están declarados sin contenido.
- Al filtrar por una tienda de tipo `Proveedor` se compara `perfilproducto` con el nombre del producto, por lo que ese filtro no devuelve resultados.
