## Autor: Yadilton Torres

Fecha creacion: 2026-12-14

Estado: desarrollo

## Componente: Formulario de categoría

**Selector:** `app-formulario-categoria`
**Ubicación:** `components/formulario-categoria/`
**Tests:** `formulario-categoria.component.spec.ts`
**Reglas:** [categorias.helper](../helpers/categorias-helper.md)

---

## ¿Qué hace?

Ventana para **crear o editar una categoría**: nombre, estado y precios por transportadora y tipo de guía. Se abre desde [Categorías](categorias-costos.md).

| Entrada / salida | Qué es |
|---|---|
| `categoria` | La que se edita; `null` = nueva |
| `cerrar` | Se cerró sin guardar |
| `guardada` | Se guardó: la pestaña vuelve a leer |

---

## Partes de la ventana

| Parte | Comportamiento |
|---|---|
| **Nombre** | Hasta 60 letras. No se puede repetir (`"A"` y `" a "` son el mismo) |
| **Estado** | Activa / Inactiva. Una inactiva no se puede asignar a más tiendas; las que ya la tienen la conservan |
| **Transportadoras** | Un botón por transportadora con su logo y cómo va: «Sin precios», «Faltan: N», «Por corregir: N», «Solo entrega», «Solo devolución» o «Entrega y devolución» |
| **Fletes** | 6 valores en pesos. Los puntos de miles son solo visuales (`lgPesos`): se guarda el número |
| **Porcentajes** | Kilo adicional sin decimales; recaudo y seguro hasta 2 |
| **Flecha →** | Pasa los valores de entrega a devolución. Hay una para fletes y otra para porcentajes. Si va a reemplazar algo ya escrito, pregunta antes |
| **Pie** | En una nueva, «Transportadoras listas: N de M»; al editar, «Cambios sin guardar: N» |
| **Tour guiado** | 7 pasos con [GuidedTour](../../../../components/guided-tour.md) |

Solo se llenan las transportadoras que se quieran incluir. Cada tipo de guía va **completo (9 valores) o vacío**.

El error sale como letrero encima del valor, así nada se mueve, y no se marca en rojo mientras se está escribiendo. Al editar, los valores cambiados quedan marcados.

---

## Teclado

- **Enter** baja por la columna de entrega, sigue con la de devolución y termina en **Guardar categoría**.
- **Esc** cierra. Si hay cambios, pregunta «¿Salir sin guardar?» con el foco en «Seguir editando».
- Recargar o cerrar la pestaña del navegador también avisa si hay algo sin guardar.

---

## Flujo al guardar

```
Guardar categoría
  → ¿falta algo? ──sí──► «Revisa antes de guardar» con la lista, y el foco va al primer dato por corregir
  → al editar sin cambios ► se cierra
  → confirmación: en una nueva, el resumen; al editar, cada valor antes → ahora
  → se releen las categorías
       ├─ otra persona cambió esta categoría ► «Esta categoría cambió», no se guarda
       └─ otra persona creó el mismo nombre  ► vuelve a la lista de problemas
  → guarda y avisa «La categoría A quedó guardada.»
```

Las tiendas con esa categoría **no cambian solas**: al terminar, la pestaña ofrece actualizarlas.

---

## Pruebas

9 casos en `formulario-categoria.component.spec.ts`: abre en la transportadora que ya tiene precios, qué falta, nombre repetido, crea con el siguiente Id y con números, revisar en la confirmación no guarda, aviso si otra persona la cambió, la flecha con y sin reemplazo y salir con cambios.
