## Autor: Yadilton Torres

Fecha creacion: 2026-12-14

Estado: desarrollo

## Componente: Categorías de costos

**Selector:** `app-categorias-costos`
**Ubicación:** `components/categorias-costos/`
**Tests:** `categorias-costos.component.spec.ts`
**Datos y guardado:** [categorias-costos.service](../services/categorias-costos-service.md)

---

## ¿Qué hace?

Pestaña **Categorías**: una categoría es una **plantilla de precios** (fletes y porcentajes por transportadora y tipo de guía) que se escribe una sola vez y se copia a las tiendas que la usan. Por ejemplo, la categoría «A» o «Especial de 2D».

- Crear o editar una categoría **no cambia ninguna tienda**. Los precios llegan a la tienda cuando se le asigna, se aprueba o se actualiza.
- Los precios reales de cada tienda siguen en `CostosTransporteTienda`. Lo que liquida y cotiza no cambió.

---

## Cómo funciona

```
Operaciones crea la categoría                     → CategoriasCostosTransporte
   │
   ├─ Operaciones la asigna a una tienda          → queda aprobada y se copian los precios
   │
   └─ Comercial la pone desde el Panel comercial  → queda «Por aprobar», los fletes no cambian
          └─ Operaciones la aprueba               → se copian los precios
   │
Alguien cambia la categoría o un costo de la tienda
          └─ la tienda sale con «Valores distintos» → se revisa y se actualiza
```

| Estado de la tienda | Qué significa |
|---|---|
| **Aprobada** | Sus costos son los de su categoría |
| **Por aprobar** | La puso Comercial desde el [Panel comercial](../../../comercial/panel-comercial/panel-comercial.md#estado-y-categoria-de-costos-de-la-tienda). Los fletes no cambian hasta aprobarla |
| **Valores distintos** | Está aprobada, pero algún costo ya no es el de la categoría |
| **Sin categoría** | Sus costos se manejan a mano, como siempre |

Cómo se guarda la categoría en la tienda: [Categoría de una tienda](../../../../core/categoria-tienda.md).

---

## Partes de la pantalla

Una tarjeta por categoría, en orden alfabético:

| Parte | Comportamiento |
|---|---|
| **Cabecera** | Nombre, Id y estado (Activa / Inactiva) |
| **Datos** | Cuántas tiendas la tienen, cuántas están por aprobar, cuántos costos trae y cuándo se actualizó (hora de Colombia) |
| **Aviso** | «Tiendas con valores distintos a los de su categoría: N» y **Revisar y actualizar** |
| **Ver precios** | Plegable: los 9 valores por transportadora y tipo de guía |
| **Editar** | Abre el [formulario](formulario-categoria.md) |
| **Asignar a una tienda** | Abre [Asignar categoría](aplicar-categoria.md) con la categoría ya elegida. Solo si está activa |
| **Ver tiendas** | Abre [Cobertura](cobertura-costos.md) filtrada por esa categoría. Solo si tiene tiendas |

**＋ Nueva categoría** abre el formulario vacío. Al guardar una categoría editada, si alguna tienda quedó con valores distintos se abre sola la ventana para actualizarlas.

Si no se pueden leer los datos, muestra «No se pudieron cargar las categorías.» con **Intentar de nuevo**.

---

## Entradas y salidas

| Salida | Cuándo |
|---|---|
| `cambios` | Cambiaron los costos de alguna tienda: la vista vuelve a leer la tabla |
| `verTiendas` | Id de la categoría: la vista abre Cobertura con ese filtro |

---

## Celular

`styles/categorias-costos.mobile.scss`, cargado de último: tarjetas a todo el ancho, botones de 44 px y los precios en una ficha por transportadora (entrega y devolución juntas) en lugar de la tabla, para no deslizar de lado.

---

## Pruebas

`categorias-costos.component.spec.ts` (base falsa `helpers/categorias-costos.fake.ts`, no toca la base real):

- Muestra las categorías y no guarda nada al abrir.
- Cuenta por categoría sus tiendas, las distintas y las que faltan por aprobar.
- Para celular junta entrega y devolución de cada transportadora.
- Si no se puede leer, muestra el error y deja de cargar.
- Al guardar ofrece actualizar las tiendas solo si alguna quedó distinta.
