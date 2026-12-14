## Autor: Yadilton Torres

Fecha creacion: 2026-12-14

Estado: desarrollo

## Componente: Aplicar categoría

**Selector:** `app-aplicar-categoria`
**Ubicación:** `components/aplicar-categoria/`
**Tests:** `aplicar-categoria.component.spec.ts`
**Datos y guardado:** [categorias-costos.service](../services/categorias-costos-service.md)

---

## ¿Qué hace?

Ventana que **copia los precios de una categoría a las tiendas**, siempre con vista previa y confirmación. Es la misma para asignar, aprobar, quitar y actualizar.

| Modo | Para qué | Desde dónde se abre |
|---|---|---|
| `asignar` | Elegir tienda y categoría, o «Sin categoría» | **Asignar categoría** (Costos registrados) y **Asignar a una tienda** (Categorías) |
| `asignar` con una tienda por aprobar | El título pasa a «Aprobar categoría»: se aprueba la que puso Comercial, se elige otra o se deja sin categoría | La etiqueta de la tienda en Costos registrados y en Cobertura |
| `actualizar` | Tiendas con valores distintos: se marcan las que deben quedar con los precios de su categoría | **Revisar y actualizar** y la etiqueta de la tienda |

| Entrada / salida | Qué es |
|---|---|
| `modo` | `'asignar'` o `'actualizar'` |
| `idTienda` | Tienda ya elegida (asignar) o solo esa tienda (actualizar) |
| `idCategoria` | Categoría ya elegida (asignar) o solo las tiendas de esa categoría (actualizar) |
| `cerrar` | Se cerró la ventana |
| `guardado` | Se guardó algo: las vistas vuelven a leer |

---

## Elegir tienda y categoría

- La lista de tiendas trae las mismas de **Crear costo**: activas y con integración Interrapidísimo. Busca por nombre o Id, sin importar las tildes.
- Solo salen las categorías **activas**, más «Sin categoría».
- Con una tienda por aprobar, la categoría que puso Comercial ya viene elegida. Si los fletes de hoy son los de otra categoría, lo dice: «Los fletes que tiene hoy son los de la categoría B.».
- Con el teclado: flechas para moverse, Enter elige y pasa a lo siguiente, Esc cierra la lista y luego la ventana.

---

## Vista previa

Por tienda muestra cuántos costos **Se reemplazan**, **Se crean**, **Ya coinciden** y **No se tocan**, y el detalle por transportadora con cada valor antes → ahora.

| Caso | Qué pasa con el costo |
|---|---|
| No existe | Se crea, activo |
| Existe con otros valores | Solo cambian los valores distintos; el estado y la fecha quedan como están |
| Existe y está **inactivo** | Cambian sus valores, pero sigue inactivo |
| Ya coincide | No se toca |
| Está guardado **más de una vez** | No se toca: hay que dejar uno solo y volver a intentarlo |
| La categoría no lo trae | No se toca |

**Sin categoría** quita la categoría de la tienda. Sus costos no se borran ni cambian.

---

## Flujo al guardar

```
Confirmar
  → se relee todo
       └─ si algo cambió desde la vista previa ► «Los datos cambiaron», no se guarda y la vista previa se actualiza
  → 1. se guarda la categoría en la tienda (aprobada)
  → 2. se copian los costos, uno por uno
  → se relee todo y se comprueba contra la base
       ├─ la tienda no guardó la categoría ► «La categoría no quedó asignada»
       ├─ faltó algún costo                ► «Faltan costos por actualizar», con los nombres
       ├─ había costos repetidos           ► aviso para dejar uno solo
       └─ todo bien                        ► «Listo»
```

La categoría va **primero**: si luego falla un costo, la tienda queda con «Valores distintos» y se puede volver a intentar. Los costos van uno por uno porque la auditoría solo registra el primero de un grupo.

Mientras guarda muestra «Guardando… tiendas listas: N de M» y el navegador avisa si se intenta cerrar la página.

---

## Pruebas

8 casos en `aplicar-categoria.component.spec.ts`: no guarda sin tienda o categoría, asignar, aprobar la que puso Comercial, dejar sin categoría sin tocar costos, actualizar solo las distintas, sin confirmar no guarda, aviso si los datos cambiaron y búsqueda sin tildes.
