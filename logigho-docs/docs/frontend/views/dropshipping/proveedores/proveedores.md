---

## Autor: Yadilton Torres

Fecha creacion: 2026-12-22  
Estado: desarrollo  
Tipo: vista

# Vista: Proveedores

**Selector:** `app-proveedores-hub` (clásica), `app-proveedores-aurora` y `app-proveedores-ambar`  
**Ubicación:** `src/app/views/dropshipping/proveedores/` y `src/app/views/dropshipping/hub/vistas/proveedores-hub/`  
**Ruta:** `/app/dropshipping/hub/proveedores` (pestaña de [Dropshipping](../hub/dropshipping-hub.md))  
**Acceso:** el del módulo Dropshipping; cada persona ve solo los proveedores que le corresponden

---

## ¿Qué hace?

Muestra los proveedores de dropshipping y, en la misma página, el catálogo de cada uno: foto, categoría, precios y unidades. Desde la ficha de un producto se puede **generar el pedido**.

El rol `Administrador` ve además si cada proveedor es público o privado y lo cambia desde aquí.

---

## Qué proveedores salen

Una tienda sale en la lista si cumple **todo** esto:

| Condición | Campo de `Tienda` |
| --- | --- |
| Está activa | `Estado` = `ACTIVO` |
| Tiene la integración | `Integracion` = `Interrapidisimo` |
| Es proveedor | `TipoTienda` incluye `Proveedor` |
| La persona la puede ver | La [visibilidad](../../../core/visibilidad-proveedores.md) lo permite |

!!! note "Una tienda nueva no sale de inmediato"
    Las tiendas creadas desde Mi perfil nacen inactivas y **sin integración**. Aunque sean de tipo Proveedor, no aparecen aquí hasta que se activan y se les pone la integración en [Seguimiento de clientes](../../comercial/seguimiento-clientes/seguimiento-clientes.md).

Los productos de cada proveedor son los de `Productos` cuyo `proveedor` es el nombre de la tienda, sin importar mayúsculas ni espacios en los extremos.

---

## Archivos

| Archivo | Responsabilidad |
| --- | --- |
| `proveedores/proveedores.component.ts` | Lógica: carga de proveedores y productos, conteo y buscador (`filtrarTabla`) |
| `hub/vistas/proveedores-hub/proveedores-hub.component.ts` | Versión clásica. Hereda la lógica y agrega solo estado de pantalla |
| `hub/vistas/proveedores-hub/proveedores-mercado.base.ts` | Base de Aurora y Ámbar: destacados, filtros por tamaño y categoría, y perfil del proveedor |
| `proveedores/experiencias/aurora/` y `/ambar/` | Plantilla y estilos de cada experiencia |

---

## Pantalla (clásica)

- **Buscador** por nombre o ID, y filtro **Todos / Con catálogo / Sin catálogo**.
- **Vitrina** (por defecto): la lista a la izquierda y el catálogo del proveedor elegido a la derecha. **Cuadrícula**: tarjetas de proveedores.
- **Catálogo:** buscador propio, primero lo que tiene unidades y al final lo agotado. Se pintan 48 productos y el resto con **Mostrar más**.
- **Copiar ID** del proveedor.
- Si una variación no trae foto, usa la de otra variación del mismo `idproducto`.

### Foto o dibujo de la tienda

Si la tienda tiene `FotoUrl` se muestra su foto (ver [Foto de la tienda](../../../components/foto-tienda.md)). Si no tiene o no carga, sale un dibujo según el tamaño de su catálogo:

| Productos | Dibujo |
| --- | --- |
| Ninguno | Caja cerrada con «PRONTO» |
| 1 a 5 | Puesto de mercado |
| 6 a 30 | Furgoneta |
| Más de 30 | Bodega |

### Producto en grande

Al tocar un producto se abre con su foto, precio del proveedor, precio sugerido, diferencia por unidad, unidades y más productos de la lista. ← y → pasan de uno a otro y Esc cierra.

El botón **Generar pedido** sale si la persona puede pedir ese producto (`sePuedePedir`): es público, es propio de una de sus tiendas o es privado y está asignado a una de ellas.

---

## Público o privado (Administrador)

Solo lo ve el rol `Administrador`. Para los demás el panel queda apagado y no consulta nada.

- **Barra de estados:** cuántos proveedores hay **Públicos**, **Privados** y **Sin definir**. Tocar un estado filtra la lista.
- **Cambiar un proveedor:** al tocar su estado se abre la ventana **Visibilidad del proveedor**.
    - **Público:** lo ven todas las tiendas.
    - **Privado:** se eligen las tiendas una por una o por ecosistema. Marcar un ecosistema marca todas sus tiendas de una vez.
    - Muestra quién hizo el último cambio y cuándo.
- **Publicar por ecosistema:** se elige un ecosistema y salen sus proveedores. Los que están sin definir quedan marcados; los privados se marcan a mano. Se revisan antes de publicar.

Lo que se guarda está en [Campos de AccesoProveedores](../hub/accesoproveedores-campos.md).

---

## Endpoints

| Acción | Llamada |
| --- | --- |
| Proveedores | `consultarGenerico` en `metodoGenerico?coleccion=Tienda&Estado=ACTIVO&Integracion=Interrapidisimo&Tienda=Todas` |
| Productos | `consultarGenerico` en `metodoGenerico?coleccion=Productos&Tienda=Todas` |
| Visibilidad | `consultarGenerico` en `metodoGenerico?coleccion=AccesoProveedores` |
| Tiendas y ecosistemas | `consultarGenericoCacheado` en `metodoGenerico?coleccion=Tienda&Estado=ACTIVO` con `campos: Id,NombreTienda,Ecosistema,TipoTienda` (5 minutos de caché) |

---

## Flujo principal

```
ngOnInit()
  -> fetchTableDataProveedor()   tiendas activas, con integración y tipo Proveedor
       -> filtrarProveedores()   quita las que la persona no puede ver
  -> productos de todos los proveedores
       -> filtrarProductos()     quita los de proveedores que no puede ver
  -> cuenta los productos de cada proveedor
  -> visibilidad.cargar()        solo Administrador
```

---

## Pruebas

`proveedores-aurora.component.spec.ts`, `proveedores-ambar.component.spec.ts` y `hub/vistas/vistas-hub.spec.ts`.

---

## Historial de cambios

| Fecha | Autor | Cambio |
| --- | --- | --- |
| 2026-12-21 | Yadilton Torres | Pestaña de Dropshipping con el catálogo de cada proveedor en la misma página; versiones clásica, Aurora y Ámbar |
| 2026-12-21 | Yadilton Torres | Se consultan todos los proveedores y la visibilidad decide cuáles ve cada persona; panel del Administrador y «Publicar por ecosistema» |
| 2026-12-22 | Yadilton Torres | «Generar pedido» en la ficha del producto y foto de la tienda |

---

## Observaciones

- El filtro de visibilidad se aplica en el navegador: el servidor entrega la lista completa (ver [Visibilidad de proveedores](../../../core/visibilidad-proveedores.md#observaciones)).
- Los productos se unen al proveedor por **nombre**, no por Id: dos tiendas con el mismo nombre compartirían catálogo.
