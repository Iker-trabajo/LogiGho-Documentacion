## Autor: Yadilton Torres

Fecha creacion: 2026-12-14

Estado: preprod

## Helper: exportar-cobertura.helper.ts

**Ubicación:** `helpers/exportar-cobertura.helper.ts`
**Tests:** `exportar-cobertura.helper.spec.ts` — funciones puras, sin Angular ni XLSX

---

## ¿Qué hace?

Arma el Excel de [Cobertura por tienda](../components/cobertura-costos.md) con lo que está filtrado en pantalla, y las reglas del buscador con varios Id. El componente solo convierte las hojas en `.xlsx`.

El texto del archivo va en español, como los demás reportes.

---

## Hojas

| Hoja | Qué trae |
|---|---|
| `Cobertura` | Una fila por tienda: estado, **categoría** (con «(por aprobar)» si falta), cada costo como Activo / Inactivo / Falta, costos activos y requeridos, resultado y los registrados más de una vez |
| `Pendientes` | La lista de trabajo: una fila por cada costo que falta o está inactivo, con qué hacer |
| `EXPLICACION` | Siempre al final: fecha, quién descargó, filtros usados, cómo quedó cada transportadora y qué significa cada columna |

- Solo salen las tiendas y transportadoras visibles: si se filtra Envía, el archivo trae solo Envía.
- Si las categorías no se pudieron leer, el archivo sale sin esa columna.
- Nombre: `Cobertura_costos_2026-12-14.xlsx`, o `Cobertura_costos_Envia_2026-12-14.xlsx` con una sola transportadora.

---

## Funciones

| Función | Qué hace |
|---|---|
| `construirExcelCobertura(ctx)` | Las 3 hojas con sus celdas y anchos |
| `nombreArchivoCobertura(transportadoras, fecha)` | Nombre del archivo con el día de Colombia |
| `describirFiltros(filtros, transportadoras)` | Los filtros en palabras, para que nadie confunda el archivo con el cuadro completo |
| `unirPegado(texto)` | Una columna pegada de Excel → `"156963, 157103, 157220"` |
| `terminosBusqueda(texto)` | Separa por coma, punto y coma o salto de línea |
| `coincideBusqueda(fila, terminos)` | Con un término, nombre o Id que lo contenga. Con varios, el Id debe ser **exacto** o el nombre contener alguno |

---

## Pruebas

6 casos en `exportar-cobertura.helper.spec.ts`: columna Categoría con y sin datos, una fila por costo pendiente, filtros en palabras, búsqueda sin tildes y con varios Id, y nombre del archivo.
