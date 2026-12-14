## Autor: Yadilton Torres

Fecha creacion: 2026-12-14

Estado: desarrollo

## Servicio: categorias-costos.service.ts

**Ubicación:** `services/categorias-costos.service.ts`
**Tests:** `categorias-costos.service.spec.ts`

---

## ¿Qué hace?

Datos compartidos por las tres pestañas de [Costos Transporte Tienda](../costostransportetienda.md) y único punto que **guarda** categorías, asignaciones y copias de precios. Las pestañas que ya leen una colección se la entregan con `recibir()`, para no consultarla dos veces.

---

## Colecciones

| Colección | Lee | Escribe |
|---|---|---|
| `CategoriasCostosTransporte` | Categorías | Crear y editar una categoría |
| `Tienda` | Tiendas y su categoría | Solo `IdCategoriaCostos` y `ValidacionCategoria` |
| `CostosTransporteTienda` | Costos de las tiendas | Costos nuevos y valores que cambian |
| `Transportadora` | Ids y nombres | — |

Todas por `ConsumoGenericoService` (`metodoGenerico?coleccion=…`) y **con todas sus páginas**: si se leyera solo la primera, un costo que ya existe parecería faltante y se crearía repetido.

---

## Lo que ofrece

| Nombre | Qué es |
|---|---|
| `disponible` | `true` si las categorías se pudieron leer. Si no, el módulo funciona como siempre, sin nada de categorías |
| `categorias` / `categoriasActivas` | Todas o solo las activas |
| `tiendas` / `transportadoras` | Tiendas con su categoría y transportadoras que se pueden usar |
| `distintas` | Tiendas aprobadas cuyos costos no coinciden con su categoría. Vacía hasta tener todos los datos, para no dar avisos falsos |
| `porAprobar` | Tiendas con una categoría que puso Comercial |
| `categoriaDe(id)` / `esDistinta(id)` / `estaPorAprobar(id)` | Lo mismo, de una tienda |
| `revision(id)` | Qué ventana corresponde: aprobar la categoría o actualizar los valores |
| `plan(tienda, categoria)` | Qué cambiaría en la tienda (ver [planDeTienda](../helpers/categorias-helper.md)) |

---

## Guardado

| Función | Qué hace |
|---|---|
| `guardarCategoria(doc, original)` | Crea con el siguiente Id o edita sin cambiarlo. Si otra persona creó una al mismo tiempo con el mismo número, la última toma otro |
| `asignar(tienda, idCategoria)` | Deja la categoría **aprobada** en la tienda (`''` = sin categoría) |
| `copiarCostos(plan)` | Crea y actualiza los costos del plan, uno por uno. Si uno falla sigue con los demás y devuelve cuántos no se guardaron |

Si la colección todavía no existe (404), la lista queda vacía sin error.

---

## Pruebas

12 casos en `categorias-costos.service.spec.ts`, con la base falsa `helpers/categorias-costos.fake.ts`: distintas y por aprobar separadas, sin avisos hasta tener todos los datos, todas las páginas, 404 y fallas de lectura, Id siguiente y repetido, asignar solo escribe sus dos campos, copiar solo lo que cambia y un costo que falla.
