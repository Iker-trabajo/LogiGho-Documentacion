---

## Autor: Yadilton Torres

Fecha creacion: 2026-12-22  
Estado: desarrollo  
Tipo: reglas y servicio compartido

# Visibilidad de proveedores (público o privado)

**Ubicación:** `src/app/core/domain/visibilidad-proveedores.ts` y `src/app/core/application/services/visibilidad-proveedores/visibilidad-proveedores.repository.ts`  
**Colección:** `AccesoProveedores` (ver [sus campos](../views/dropshipping/hub/accesoproveedores-campos.md))  
**Dónde se usa:** [Proveedores](../views/dropshipping/proveedores/proveedores.md), [Productos](../views/dropshipping/productos/productos.md) y las pantallas que crean pedidos

---

## ¿Qué hace?

Decide qué proveedores de dropshipping, y qué productos suyos, ve cada persona. Las reglas están en el dominio y el repositorio es el **único punto** que lee y guarda la colección.

---

## Reglas

| Estado del proveedor | Quién lo ve |
| --- | --- |
| Público | Todos |
| Privado | Las personas que tienen alguna de las tiendas autorizadas |
| Sin definir (sin documento) | Nadie todavía; el Administrador tiene que definirlo |

- **Las tiendas propias** siempre se ven, sea cual sea su estado.
- **El rol `Administrador` y quien tiene «Todas»** las tiendas ven todos los proveedores.
- **Solo el `Administrador`** cambia la visibilidad.
- Un producto de una tienda que **no es proveedor** queda como estaba: esta regla no lo toca.
- Los nombres se comparan sin tildes, mayúsculas ni espacios de más (`nombreComparable`); las autorizaciones, por `Tienda.Id`.

---

## En los pedidos

Al crear pedidos solo se bloquean los proveedores **privados sin autorización**. Los que están **sin definir se pueden pedir**, para no frenar ventas mientras el Administrador los define.

| Pantalla | Qué hace |
| --- | --- |
| [Modal de creación de pedidos](../components/modal-creacion-pedidos.component.md) | Los quita del catálogo. Se siguen pudiendo pedir los de una tienda propia y los autorizados en Product HUB |
| Generar pedido (`app-creacion-pedidos`) | Los quita de la lista de productos |
| [Importación de pedidos](../components/importacion-pedidos.component.md), [Carga-guías](../views/tienda/pedidos-masivo/carga-guias/carga-guias.md) y flujo masivo de guías | `quitarBloqueados()` los saca de los productos con los que se valida cada tienda |

Si la consulta de visibilidad falla, **no se bloquea ninguno**: un pedido no se detiene por esto. En las listas de Proveedores y Productos pasa lo contrario: no se muestra lo que no se pudo comprobar.

---

## API

| Elemento | Qué hace |
| --- | --- |
| `proveedoresVisibles(proveedores, ctx)` | Proveedores que puede ver la persona |
| `productosVisibles(productos, ctx)` | Productos que puede ver según su proveedor |
| `proveedoresBloqueados(ctx)` | Privados sin autorización, para los pedidos |
| `filtrarProveedores(lista)` / `filtrarProductos(lista)` | Lo mismo desde el repositorio, con los datos de la sesión |
| `bloqueadosParaPedido(tienda?)` | Nombres bloqueados para una tienda o para todas las de la persona |
| `quitarBloqueados(productos, tienda)` | Quita de una carga los productos bloqueados para esa tienda |
| `misProveedoras()` | Tiendas Proveedor activas que la persona tiene asignadas. «Todas» no cuenta. La usa Administrar comunidades |
| `guardar(proveedor, cambio)` | Define un proveedor. Lanza error si no es Administrador |
| `publicar(proveedores)` | Deja públicos los proveedores elegidos |

---

## Pruebas

| Archivo | Qué prueba |
| --- | --- |
| `visibilidad-proveedores.spec.ts` | Público, privado, sin definir, tiendas propias y bloqueo en pedidos |
| `visibilidad-proveedores.repository.spec.ts` | Colección vacía, guardar, publicar, permisos y consulta fallida |

---

## Historial de cambios

| Fecha | Autor | Cambio |
| --- | --- | --- |
| 2026-12-21 | Yadilton Torres | Reglas y repositorio de visibilidad; se aplica en Proveedores, Productos y creación de pedidos |
| 2026-12-22 | Yadilton Torres | La colección se llama `AccesoProveedores` y guarda solo tiendas; el ecosistema queda como ayuda para elegirlas |

---

## Observaciones

- **Es una regla de pantalla, no de seguridad.** El servidor entrega todos los proveedores y productos. Para que un proveedor privado quede protegido de verdad, el backend debe aplicar la misma regla.
- **Antes de publicar en producción** hay que definir los proveedores: con la colección vacía, los vendedores no ven ninguno ajeno.
