# Relación de Despacho (front) — diciembre 2026

## [2026-12-21] — Una relación por transportadora, no por tienda

**Estado:** en la rama `feature/2026-12-21-relacion-por-transportadora` del front (commit `42511da0`), sin subir ni PR. **No está en PreProd ni en producción.** Pruebas del módulo: 174 de 174. Compilación `preprod`, traducciones y arquitectura correctas. Probado en local contra PRE: dos relaciones por transportadora, una con dos tiendas, y la descarga desde el Histórico completa y, simulando una sola tienda, como copia parcial. Falta probar con un usuario de tienda.

### Por qué
Iker pidió no generar una relación por cada tienda: quien despacha a diario productos dropshipping de muchas tiendas tendría que imprimir y firmar una por cada una.

### Cambios
- Sale una relación (PDF y lote) **por transportadora**, con máximo 2.000 guías, aunque las guías sean de varias tiendas. Vale para Exportar PDF y para «Relación de despacho» al generar guías.
- El Histórico muestra «N tiendas» en las relaciones mezcladas y aparecen al filtrar por cualquiera de ellas.
- El detalle y la descarga de un lote traen solo las guías de las tiendas del usuario; si el lote tiene otras, el PDF dice «copia parcial».
- El nombre del archivo lleva la transportadora.
- Con guías marcadas se exporta exactamente esa selección, sin exigir el filtro de tiendas, y se muestra cuántas van por transportadora y de cuántas tiendas (commit `484b4651`).
- El Histórico se vuelve a consultar al abrirlo si se archivó algo después, también si quedó a medias, y conserva sus filtros. Antes había que recargar la página (commit `484b4651`). Con estos dos cambios: 180 de 180 pruebas, y probados en local contra PRE con 4 guías marcadas de 5.

## [2026-12-21] — Límite de 2.000 guías por relación

**Estado:** en la rama `feature/2026-12-19-capacidad-relacion-despacho` del front, sin subir ni PR. **No está en PreProd ni en producción.** Pruebas del módulo: 167 de 167.

### Cambios
- `MAX_GUIAS_POR_RELACION` pasa de 250 a **2.000**, confirmado por Iker. La lógica de división es la misma.
- Con 2.000 guías de una tienda sale un solo PDF y un solo lote. Con 2.001 el flujo avisa «Se generarán 2 relaciones» (2.000 + 1) y genera las dos sin perder ni repetir guías.

### Pendiente
- Medir en PRE el tiempo real del archivado de una relación de 2.000 guías (38 peticiones) y escanear sus códigos con pistola o celular.

## [2026-12-21] — Selección más rápida con muchas guías

**Estado:** en la rama `feature/2026-12-19-capacidad-relacion-despacho` del front (commit `cf4c318d`), sin subir ni PR. **No está en PreProd ni en producción.** El límite sigue en 250. Pruebas del módulo: 166 de 166.

### Cambios
- Marcar guías en Pendientes y en el detalle de un lote ya no recorre la lista completa en cada refresco de pantalla. Con 2.000 guías marcadas, cada refresco cuesta unos 4 a 7 ms más que sin selección (antes, 26 a 58 ms, y crecía con el cuadrado del número de guías).
- Cada fila se identifica igual que antes: dos pedidos con el mismo número de guía se marcan y desmarcan por separado. «Seleccionar todas» sigue respetando los filtros e incluye las demás páginas.

## [2026-12-20] — Guías relacionadas, pedidos repetidos y guardado verificado

**Estado:** en la rama `feature/2026-12-19-capacidad-relacion-despacho` del front (commits `f6775ea0` y `268787f1`), sin subir ni PR todavía. **No está en PreProd ni en producción.** El límite sigue en 250 guías. Pruebas del módulo: 154 de 154. Compilación `preprod` correcta. Capturas con datos ficticios en local, sin tocar el API.

Documentación: [Relación de Despacho](../frontend/views/logistica/relacion-despacho/relacion-despacho.md)

### Cambios
- Una guía que ya salió en una relación **ya no se vuelve a insertar** en Pendientes; se avisa y se puede abrir la relación anterior. Lo que ya estaba en Pendientes no se borra solo. Igual en carga masiva.
- Si el Histórico no responde, no se guarda nada, se informa y se puede reintentar (en carga masiva, sin volver a subir el archivo).
- Si hay varios pedidos con el mismo número, el usuario elige el correcto entre los de sus tiendas; nunca se toma el primero. La carga masiva los rechaza y pide escanearlos solos.
- La fila de una guía aparece solo cuando su guardado está confirmado. Si falla o se pierde la respuesta, se relee el inventario y no se duplica ni se muestra algo no guardado.
- En carga masiva, si el Histórico no responde, el aviso ya no parece un éxito: dice «N guías leídas · 0 guardadas. Reintenta la verificación.», conserva el archivo y ofrece **Reintentar**.
- Los avisos muestran siempre sus botones, y las guías relacionadas de la carga masiva se ven en tarjetas (también en celular).

### Pendiente
- Confirmar con Iker si `Numeropreenvio` es único en `PedidosInter` (no se verificó contra datos reales).
- Medir en PRE el tiempo extra de consultar el Histórico antes de guardar cada escaneo.

## [2026-12-19] — Integridad de guías y del archivado

**Estado:** en la rama `feature/2026-12-19-capacidad-relacion-despacho` del front (commit `ec542ee1`), sin subir ni PR todavía. **No está en PreProd ni en producción.** Pruebas del módulo: 132 de 132. No se probó contra el API.

Documentación: [Relación de Despacho](../frontend/views/logistica/relacion-despacho/relacion-despacho.md)

### Cambios
- Aviso al escanear o cargar una guía que ya salió en una relación, con su detalle y botón «Ver relación».
- La carga masiva resume válidas, duplicadas y ya relacionadas.
- Las guías ya relacionadas quedan fuera de la nueva relación y siguen en Pendientes.
- El PDF imprime el `IdLote` y la fecha guardados, y se descarga solo después de archivar completo.

### Correcciones
- Dos guías con el mismo número y distinta tienda o transportadora se trataban como una: podían desaparecer las dos y salir una sola en el PDF.
- Con un archivado a medias se descargaba igual el PDF.

## [2026-12-19] — Capacidad

**Estado:** en la rama `feature/2026-12-19-capacidad-relacion-despacho` del front (commit `6ae71540`, incluye el PDF vectorial y la corrección del `IdLote`), sin subir ni PR todavía. **No está en PreProd ni en producción.** El límite sigue en 250 guías. Pruebas de lo afectado: 130 de 130. No se probó contra el API.

Documentación: [Relación de Despacho](../frontend/views/logistica/relacion-despacho/relacion-despacho.md)

### Cambios
- El límite de guías por relación se define en un solo sitio (`MAX_GUIAS_POR_RELACION`).
- El PDF se dibuja en un Web Worker, con barra de progreso, y una sola vez.
- Si una tienda supera el límite salen varias relaciones y se avisa antes.
- Antes de generar se excluyen las guías que ya están en el histórico (comportamiento ajustado en la entrada de arriba).
- Los borrados van de uno en uno y la búsqueda en el histórico se hace de 150 en 150 guías.

### Correcciones
- Con las firmas a punto de quedar solas se redibujaba todo el documento.
- Si el archivado fallaba, no se sabía qué había quedado guardado.
- Las guías pendientes de limpiar de un lote se perdían al archivar el siguiente.

### Medición local (datos ficticios, PC de desarrollo, Chrome)
| Guías | Antes: tiempo / pantalla congelada | Después: tiempo / pantalla congelada |
|---|---|---|
| 500 | 2,0 s / 2,0 s | 1,1 s / 0,06 s |
| 1.000 | 3,0 s / 2,9 s | 1,9 s / 0,08 s |
| 2.000 | 2,3 s / 2,3 s | 3,1 s / 0,08 s |
| 3.000 | 3,2 s / 3,2 s | 3,9 s / 0,07 s |

Los tiempos no incluyen guardar en el histórico.

## [2026-12-19] — PDF vectorial

**Estado:** en la rama `feature/2026-12-18-pdf-vectorial` del front (commit `01883f29`, incluye la corrección del `IdLote`), sin subir ni PR todavía. **No está en PreProd ni en producción.** Probado con datos ficticios; no se probó contra el API, con escáner físico ni en celulares o Safari.

Documentación: [Relación de Despacho](../frontend/views/logistica/relacion-despacho/relacion-despacho.md)

### Cambios
- El PDF se dibuja con `jsPDF` y `jspdf-autotable` en vez de capturar la pantalla: texto real y códigos de barras vectoriales.
- Mismo diseño, nombre de archivo y límite de 250 guías. Las filas ya no se cortan entre hojas.
- `crearPdfDespacho()` entrega el documento como `Blob`.
- El generador y la fuente Roboto se descargan solo al pedir un PDF.

### Correcciones
- Con contenido extenso y muchas guías, el PDF salía sin códigos legibles.
- Los datos del pedido ya no se interpretan como HTML al armar el documento.

### Documentación
- Sección de generación del PDF; rutas de los logos y la espera de 1,1 s que ya no existe.

## [2026-12-18] — Identificador de lote único

**Estado:** en la rama `fix/2026-12-18-idlote-relacion-despacho` del front (commit `c8c70a90`), sin subir ni PR todavía. **No está en PreProd ni en producción.** Pruebas unitarias del módulo: 61 de 61. No se probó contra el API.

Documentación: [Relación de Despacho](../frontend/views/logistica/relacion-despacho/relacion-despacho.md)

### Cambios
- **Formato del `IdLote`:** `DESP-<tienda>-<AAMMDDHHmmss>-<12 hex>`. Los lotes anteriores no cambian.
- **Histórico:** el `IdLote` se lee en 1 a 3 líneas y el nombre de la tienda puede ocupar varias. Hasta 1340 px de ancho, «Descargar PDF» queda solo con el ícono.
- **Generar desde Pedidos:** se quitó la espera de 1,1 s entre PDF de una misma tienda; ya no hace falta.

### Correcciones
- Dos PDF de la misma tienda generados en el mismo segundo quedaban registrados como un solo lote.

### Documentación
- Formato del `IdLote` y cómo se muestra en el histórico.
