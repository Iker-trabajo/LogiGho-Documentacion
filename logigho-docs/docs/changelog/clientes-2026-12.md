# Mis clientes y bloqueo de clientes (front) — diciembre 2026

## [2026-12-17] — Mis clientes, bloqueo por tienda y aviso al crear guías

**Estado:** en la rama `feature/mis-clientes` del front (commit `9625a34d`), subida a Azure DevOps. **No está en PreProd ni en producción.** Sin PR todavía. Probado en la app contra PreProd: carga de pedidos en el flujo masivo con un cliente bloqueado y desbloqueo desde el aviso.

Documentación: [Mis clientes](../frontend/views/tienda/mis-clientes/mis-clientes.md) · [Campos de Bloqueocliente](../frontend/views/tienda/mis-clientes/bloqueocliente-campos.md) · [Clientes de la tienda](../frontend/core/clientes-tienda.md) · [Avisos al crear guías](../frontend/core/aviso-clientes.md) · [Modal de creación de pedidos](../frontend/components/modal-creacion-pedidos.component.md) · [Generar guías](../frontend/components/modal-generar-guias.component.md) · [Genera guías](../frontend/views/tienda/pedidos-masivo/genera-guias/genera-guias.md) · [Logi](../frontend/components/logi/logi.md).

### Nuevas funcionalidades
- **Mis clientes** (`/app/tienda/mis-clientes`, menú Mi Tienda): los clientes de cada tienda salen de `PedidosInter`, reconocidos por su teléfono, con pedidos, entregados, devueltos y en camino. El servidor agrupa y pagina (20 por página); el navegador nunca recibe todos los pedidos.
- **Semáforo de confianza** sobre los pedidos terminados: verde (menos del 10 % devuelto), amarillo (10 % a 25 %), rojo (más del 25 %) y sin historial (menos de 5 terminados). Tarjetas por color que filtran.
- **Filtros:** buscador por nombre, teléfono o documento; orden por reciente, riesgo o pedidos; **«Mostrar solo»** bloqueados, en camino, con devoluciones y recurrentes; fecha del último pedido; ecosistema y tienda con buscador.
- **Detalle del cliente:** contacto para copiar y WhatsApp, **«Cómo le ha ido»** con termómetro de devoluciones, historial de pedidos (5 a la vista y «Ver más») y registro de bloqueos. Panel redimensionable en la clásica, ficha con pestañas en Aurora y ventana en Ámbar.
- **Bloqueo por tienda** en la colección `Bloqueocliente`: cada bloqueo o desbloqueo es un registro nuevo con `Id` propio y motivo opcional. Bloquea quien tiene la tienda en su perfil, o quien tiene «Todas» y el rol Desarrollador.
- **Aviso al crear guías** en el 1 a 1, el flujo masivo, la carga antigua y Generar guías de Pedidos y Hoko: cliente bloqueado (desbloquear en el momento, seguir sin los bloqueados en los masivos o cancelar) y cliente en rojo (seguir igual o cancelar).

### Cambios
- Celular: hoja de filtros a pantalla completa con su pie, tarjetas en vez de tabla y detalle a pantalla completa, sin deslizar de lado. Estilos de la clásica en `styles/mis-clientes.scss` y `styles/mis-clientes.mobile.scss`, como Panel comercial.
- Logi: frase del menú, consejo, recorrido «Muéstrame cómo» y tres guías de Mis clientes y del aviso, con su traducción en inglés y portugués.
- Traducciones es / en / pt de la pantalla, los avisos y el nombre del menú (`layout.modulos.mis_clientes`).

### Pruebas
| Archivo | Pruebas |
|---|---|
| `core/domain/clientes-tienda.spec.ts` | 29 |
| `clientes-tienda.pipeline.spec.ts` | 25 |
| `aviso-clientes.service.spec.ts` | 9 |
| `mis-clientes.component.spec.ts` | 18 |
| `mis-clientes.models.spec.ts` | 5 |
| `resumen-entregas.component.spec.ts` | 3 |

Con las de Logi, corrieron juntas: **186 de 186 en verde**.

### Pendiente
- Insertar el registro del módulo en `Modulo` (Mi Tienda → Mis clientes, mismos roles que Pedidos).
- Revisar que `cargaPreenvios` no genere guía a las filas que quedan en `Rechazado` con «Seguir sin los bloqueados».
- Crear los índices de `Bloqueocliente`.
- Abrir el PR de `feature/mis-clientes`.

### Documentación
- Nuevos: [Mis clientes](../frontend/views/tienda/mis-clientes/mis-clientes.md), [Campos de Bloqueocliente](../frontend/views/tienda/mis-clientes/bloqueocliente-campos.md), [Clientes de la tienda](../frontend/core/clientes-tienda.md) y [Avisos al crear guías](../frontend/core/aviso-clientes.md).
- Actualizados: [Modal de creación de pedidos](../frontend/components/modal-creacion-pedidos.component.md), [Generar guías](../frontend/components/modal-generar-guias.component.md), [Genera guías](../frontend/views/tienda/pedidos-masivo/genera-guias/genera-guias.md), [Logi](../frontend/components/logi/logi.md) y [Logi: conocimiento](../frontend/components/logi/conocimiento.md).
