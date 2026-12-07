# Crear pedido 1 a 1 y Pedidos (front) — diciembre 2026

## [2026-12-06] — 1 a 1 reorganizado, Logi callado y ajustes de Pedidos

**Estado:** en la rama `feature/mi-tienda-pedidos-1a1` del front (commit `73dae643`), subida a Azure DevOps. **No está en PreProd ni en producción.** Sin PR todavía. Pruebas unitarias de los archivos tocados en verde; falta probarlo en la app.

Documentación: [Modal de creación de pedidos](../frontend/components/modal-creacion-pedidos.component.md) · [Paso Cliente](../frontend/components/paso-cliente.md) · [cliente-anterior.ts](../frontend/core/cliente-anterior.md) · [Paso Cotización](../frontend/components/paso-cotizacion.md) · [Reglas de modalidad de pago](../frontend/core/reglas-modalidad-pago.md) · [Logi](../frontend/components/logi/logi.md#solo-habla-si-falla-la-guia) · [Pedidos](../frontend/views/tienda/pedidos/pedidos.md) · [Experiencia Aurora](../frontend/experiencias/experiencia-aurora.md).

### Nuevas funcionalidades
- **Paso Cliente con autollenado:** al escribir el teléfono o la cédula de alguien que ya compró, se llenan su nombre, ciudad, tipo de entrega y dirección del último pedido. Se pueden elegir otras direcciones suyas, marcar «No es este cliente», y en el paso 2 se ofrece lo que pidió antes. Solo lee `PedidosInter`.
- **Ventana «Creando tu guía…»** con fases y, al terminar, **resultado en dos columnas**: la guía con «Copiar» y la relación de despacho a la izquierda, y el detalle del pedido, el PDF, «Crear otro pedido» y «Finalizar» a la derecha.
- **Aviso amable cuando el PDF no está listo:** «No pudimos traer el PDF todavía», con lo que pasó y que lo intente más tarde. La guía sí quedó creada. En el 1 a 1 clásico y en Aurora.
- **Aurora:** el 1 a 1 es una página propia en Pedidos (`NuevoPedidoAuroraComponent`), con cotización automática y el PDF junto a «Copiar».

### Cambios
- **Orden del 1 a 1:** Cliente → Qué envías → Transportadora → Confirmar. Pasos en tarjetas con ✓ y detalle, resumen siempre a la vista, tienda recordada y Enter para avanzar (no en el paso 4).
- **«Transportadora y cobro»:** la forma de cobro de la guía va en el mismo bloque de las transportadoras, con píldora Contado/Crédito por tarjeta y cuánto más cuesta frente a la más económica.
- **Avisos fijos** en lugar de ventanas emergentes, y se quitan en cuanto el usuario corrige un dato.
- **Campos:** etiquetas «Opcional» alineadas y ejemplos con «Ej:» en cursiva que no parecen datos llenos. Lista de ciudades propia.
- **Relación de despacho:** el botón pasa a la columna de la guía, y su ayuda y el globo «Nuevo» salen debajo para no tapar «Copiar».
- **Logi** sale en pantalla pero solo habla cuando falla la creación de una guía, y dice el mismo error que ve el usuario.
- **Pedidos (clásica):** «Más funciones» agrupa importar y exportar, «Anular guías» queda a la vista, chip de registros centrado, buscador único Actuales/Histórico, fechas en un solo calendario y filtros plegables en celular.
- **Integración Hoko:** «Generar guías» con ícono de código de barras.

### Correcciones
- El aviso «Atención con la modalidad de pago» ya no sale si todavía no se ha cotizado; solo cuando la forma de cobro de la guía es distinta a la cotizada (`cobroDistintoAlCotizado()`).
- El aviso de validación ya no se queda pegado después de corregir el dato.

### Pruebas
| Archivo | Pruebas |
|---|---|
| `core/domain/cliente-anterior.spec.ts` | 28 |
| `core/domain/reglas-modalidad-pago.spec.ts` | 21 (nuevas: `cobroDistintoAlCotizado`) |
| `paso-cotizacion.component.spec.ts` | 21 (nuevas: `diferenciaConMasEconomica`, `etiquetaCobroGuia`) |
| `logi.service.spec.ts` | 12 (nuevas: `falloGuia`) |
| `logi-assistant.component.spec.ts` | 13 (nuevas: modo callado) |
| `guia-pdf.spec.ts` | 3 |
| `pedidos-aurora.permisos.spec.ts` | 2 (ajustadas a la cabecera nueva) |

Los cuatro archivos que se tocaron en la última entrega (reglas, paso de cotización y los dos de Logi) corrieron juntos: **67 de 67 en verde**.

### Pendiente
- Probar en la app el 1 a 1 completo (clásico y Aurora), incluido el autollenado con clientes reales y el aviso del PDF.
- Abrir el PR de `feature/mi-tienda-pedidos-1a1`.

### Documentación
- Nuevos: [Paso Cliente](../frontend/components/paso-cliente.md), [cliente-anterior.ts](../frontend/core/cliente-anterior.md) y [Pedidos](../frontend/views/tienda/pedidos/pedidos.md).
- Actualizados: [Modal de creación de pedidos](../frontend/components/modal-creacion-pedidos.component.md), [Paso Cotización](../frontend/components/paso-cotizacion.md), [Reglas de modalidad de pago](../frontend/core/reglas-modalidad-pago.md), [Logi](../frontend/components/logi/logi.md), [Servicios de Logi](../frontend/components/logi/services.md) y [Experiencia Aurora](../frontend/experiencias/experiencia-aurora.md).
