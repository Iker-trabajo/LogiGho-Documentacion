---

## Autor: Yadilton Torres

Fecha creacion: 2026-12-28  
Estado: desarrollo  
Tipo: reglas de negocio

# Reglas de cálculo del Resumen de operación

**Ubicación:** `src/app/views/tienda/dashboard-logigho/services/resumen-operacion.rules.ts` y `vista-resumen.ts`  
**Usado por:** [Resumen de operación](resumen-operacion.md) y su [Excel](excel-resumen.md)

---

## ¿Qué hace?

Convierte los pedidos agrupados que entrega el servidor en las cifras de la pantalla. Son funciones puras: no consultan nada, no conocen la pantalla y dan siempre lo mismo con los mismos datos.

---

## Categoría de cada estado (RN-03)

Las transportadoras usan cientos de nombres. Cada uno cae en una de siete categorías con `categoriaDe(estado)`, que se apoya en `obtenerSubLogi` de [Dashboard Sin Despacho](../../logistica/dashboard-sin-despacho/modelos/sin-despacho-models.md).

| Categoría | Estado Logi | Ejemplos |
| --- | --- | --- |
| Entregados | Entregada | Entregada, Digitalizada, Archivada, Pagada, Facturado |
| Devoluciones | Devolución y Devolución Recibida | Devolución ratificada, Devolución regional, Devolución completada |
| En proceso | Transito y Novedad | Centro acopio, Reparto, Reclame en oficina, Telemercadeo |
| Sin despacho | Generada | Creado, En alistamiento del cliente |
| Indemnización | Indemización | En proceso de indemnización, Indemnizada |
| Anulada | Cancelada | Anulada, y «Anulada en {ciudad}» de Envía |
| Sin homologar | Sin clasificar | Un estado nuevo que aún no está en la lista |

- **Las anuladas no cuentan en ninguna cifra**, tampoco en los pedidos creados: se quitan antes de sumar y no salen en ninguna vista.
- Las cuatro primeras categorías siempre se muestran; indemnización y sin homologar, solo si tienen pedidos.

---

## Nombres que se unifican

| Regla | Qué hace |
| --- | --- |
| Transportadora (RN-11) | `D2E`, `D2`, `ENVIA`, `SERVIENTREGA`, `INTERRAPIDISIMO` y `TCC`, sin importar mayúsculas, espacios ni razón social («INTER RAPIDISIMO S.A.»). `D2` y `D2E` son distintas. Una desconocida conserva su nombre; vacía queda «Sin definir» |
| Trayecto (RN-12) | Se compara sin mayúsculas ni tildes; vacío queda «Sin definir» |
| Destino (RN-10) | `1` es dirección y `2` es oficina. Los demás no entran en la gráfica y se avisa cuántos son |
| Tienda (RN-13) | El `Idtienda` del pedido se busca en el `Id` de `Tienda` |

---

## Fórmulas

| Cifra | Cómo se calcula |
| --- | --- |
| Pedidos creados | Todos los pedidos del período, menos los anulados |
| Tasa de entrega (RN-05) | Entregados ÷ pedidos creados |
| % devolución y % en proceso | Devoluciones, o en proceso, ÷ pedidos creados |
| Ventas totales | Suma de `TotalRecaudo`, se haya entregado o no el pedido |
| Dinero en proceso (RN-07) | Ventas de los pedidos en proceso |
| Costo de envío (RN-08, RN-09) | `TotalFlete` + `TotalServicio` + `TotalSobreflete`, en positivo pedido por pedido antes de sumar |
| Riesgo devolución (RN-08) | Costo de envío de los pedidos en proceso × 1,2 (`FACTOR_RIESGO`) |
| Costo promedio por trayecto | Costo de envío ÷ guías con costo. Una guía sin costo no baja el promedio; si ninguna tiene, sale «—» |
| Entregas y devoluciones por mes | Entregas ÷ (entregas + devoluciones): solo pedidos terminados |

**Tasa de entrega y gráfica por mes no dan lo mismo.** Con 100 pedidos creados, 60 entregados, 20 devueltos y 20 en camino, la tasa de entrega es 60 % y la gráfica por mes muestra 75 %.

---

## Cambio frente al período anterior

- Las cantidades y las ventas cambian en **porcentaje**; la tasa de entrega, en **puntos** (pasar de 50 % a 53 % son 3 puntos).
- Si el período anterior no tuvo pedidos no se inventa un porcentaje: sale «Sin datos de … para comparar».
- `mismosDiasAntes(rango)` mueve el rango al mes anterior. Si ese mes es más corto, termina en su último día.

---

## Lectura rápida

- `repartoDeDiez(resumen)` reparte diez cajitas entre las categorías y siempre suma diez: las que faltan por redondeo van a las de mayor fracción.
- La transportadora que mejor entrega y la que más devuelve salen solo entre las que llevan el 5 % de los pedidos o más (`PARTE_MINIMA`), para que una con tres pedidos no gane por casualidad.

---

## Funciones

| Función | Qué devuelve |
| --- | --- |
| `categoriaDe(estado)` | La categoría de un estado |
| `normalizarTransportadora(valor)` / `normalizarTrayecto(valor)` / `destinoDe(tipoEntrega)` | Los nombres unificados |
| `costoEnvio(flete, servicio, sobreflete)` | El costo de un pedido, en positivo |
| `resumir(grupos)` / `resumirPor(grupos, clave)` | Totales de los grupos, completos o por día, mes, transportadora, trayecto o destino |
| `tasaDe(resumen, categoria)` | La parte de una categoría sobre los pedidos creados, en % |
| `dineroEnProceso(resumen)` / `riesgoDevolucion(resumen)` / `fletePromedio(acumulado)` | Las cifras de dinero |
| `variacion(actual, anterior)` / `variacionTasaEntrega(actual, anterior)` | El cambio en % o en puntos; `null` si no hay con qué comparar |
| `filasTransportadoras`, `filasEstados`, `filasTrayectos`, `partesDestino`, `serieDias`, `detalleMes`, `lecturaRapida` | Los datos de cada vista (`vista-resumen.ts`) |

---

## Historial de cambios

| Fecha | Autor | Cambio |
| --- | --- | --- |
| 2026-12-28 | Yadilton Torres | Reglas de estados, nombres y fórmulas del Resumen de operación |

---

## Observaciones

- Tests: `resumen-operacion.rules.spec.ts` (12 pruebas) y `vista-resumen.spec.ts` (18 pruebas).
- Para clasificar un estado nuevo se agrega en `sin-despacho.models.ts`: así cambian a la vez este resumen y Dashboard Sin Despacho.
