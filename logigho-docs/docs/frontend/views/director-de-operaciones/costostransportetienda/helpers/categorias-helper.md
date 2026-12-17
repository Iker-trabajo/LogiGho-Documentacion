## Autor: Yadilton Torres

Fecha creacion: 2026-12-14

Estado: desarrollo

## Helper: categorias.helper.ts

**Ubicación:** `helpers/categorias.helper.ts`
**Tests:** `categorias.helper.spec.ts` — funciones puras, sin Angular ni HTTP

---

## ¿Qué hace?

Reglas de las [Categorías](../components/categorias-costos.md): leer lo guardado sin asumir que viene limpio, comparar una categoría con los costos de una tienda y armar exactamente lo que se guarda, con los mismos campos y tipos de `CostosTransporteTienda`.

---

## Funciones

### Lectura

| Función | Qué hace |
|---|---|
| `leerCategorias(docs)` | Categorías ordenadas por nombre. Un bloque de precios incompleto no se usa: nunca se copia a una tienda |
| `leerTiendas(docs)` | Tiendas con su categoría, sin las tarifas genéricas `00000` |
| `transportadorasDeCategoria(docs, info)` | Las mismas 4 transportadoras de [Cobertura](cobertura-helper.md) que existan en la colección |
| `fechaColombia(valor)` | Fecha universal → hora de Colombia |

### Comparar

| Función | Qué hace |
|---|---|
| `planDeTienda(tienda, categoria, costos, info)` | Un paso por costo de la categoría: `crear`, `actualizar`, `igual` o `duplicado`, con cada valor antes y después. `4` y `"4"` valen lo mismo |
| `huellaPlan(plan)` | Texto que resume el plan: si cambia entre la vista previa y el guardado, alguien modificó los datos |

### Lo que se guarda

| Función | Qué hace |
|---|---|
| `costoNuevo(tienda, bloque)` | Costo activo con los mismos campos y en el mismo orden que el modal de crear |
| `valoresQueCambian(paso)` | Solo los valores distintos |
| `documentoCategoria(...)` | La categoría con números y fechas en hora universal. Conserva los precios de una transportadora que hoy no se puede editar |
| `siguienteId(categorias)` | El Id mayor + 1 |
| `debeRenumerarse(categoria, categorias)` | Si dos quedaron con el mismo Id, `true` para la última que se guardó |

### Formulario

| Función | Qué hace |
|---|---|
| `formularioDe(categoria, info)` | Categoría → formulario (vacío si es nueva) |
| `errorValor(campo, valor)` | Las mismas reglas de [crear-costo.rules](crear-costo-rules.md), y además el kilo adicional va en enteros |
| `problemasFormulario(...)` | Lo que impide guardar: sin nombre, nombre repetido, sin precios, incompleto o valores por corregir |
| `cambiosFormulario(antes, ahora)` | Qué cambió. Escribir un valor y dejarlo como estaba no cuenta |
| `bloqueDe(categoria, transportadora, guia)` | Precios para llenar el modal de **Crear costo** |

---

## Pruebas

16 casos en `categorias.helper.spec.ts`: lectura de tiendas y aprobación, Ids, crear y actualizar, porcentajes guardados como texto, costos repetidos, validaciones, documento que se guarda, fechas y cambios del formulario.
