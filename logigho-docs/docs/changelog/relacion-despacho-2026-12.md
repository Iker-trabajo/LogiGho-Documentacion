# Relación de Despacho (front) — diciembre 2026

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
