# ApiLambdaProcesoAutomaticoEnvia

Actualiza en `PedidosInter` el estado de las guías de ENVIA pendientes, consultando a Envía. La ejecuta la Step Function `Step_Procesos_Logigho` cada tres horas. Solo existe en producción.

## Capacidad

| Parámetro | Valor |
| --- | --- |
| Consultas en paralelo | 15 |
| Tope de consultas por segundo | 40 |
| Timeout | 900 s (máximo de Lambda) |
| Memoria | 2 048 MB |

La duración depende casi por completo de la respuesta de Envía: de noche ronda 125 ms y en horario laboral se han medido cerca de 900 ms (2026-12-14). Con 5 en paralelo, unas 4 400 guías no alcanzaban a procesarse en 900 s.

## Cierre de devoluciones

!!! warning "Pendiente de despliegue"
    Esta sección describe el PR 947 de `Lambdas_NET_Logigho` (2026-12-14). Hasta que se despliegue, un pedido en `Devolucion` solo se cierra con el pistoleo de bodega.

El sync no vuelve a consultar los pedidos en `Devolucion`. Por eso, al final de cada corrida hay una segunda pasada con el tiempo que sobra:

1. Toma hasta 2 000 pedidos ENVIA en `Devolucion`, sin `Fecha Entrega`, no revisados en las últimas 20 horas.
2. Envía devuelve el paquete con una guía nueva y la informa en `otra_guia`. La pasada solo la toma si la guía original dice `DEVUELTA` o `DEVOLUCION`, y la guarda en `GuiaDevolucion`. Si Envía reporta otra cosa (por ejemplo, entregada), el pedido no cambia.
3. Si esa guía de devolución figura `ENTREGADA` con fecha, el pedido pasa a `Devolucion Completada` con:
    - `Fecha Dev Completada`: fecha de entrega en bodega, en UTC.
    - `Cierre Devolucion`: `Envia`. El pistoleo no pone esta marca.
    - `Aviso Inventario Devolucion`: `Pendiente` hasta que el inventario recibe el aviso; luego `OK`.
4. Si la guía de devolución sigue en camino, el estado no cambia. Solo se anota `Revision Devolucion Envia`.
5. Avisa al inventario (`/actualizaInventarioLotes` con `Guias`, lotes de 200) para registrar el movimiento de devolución. Si un aviso falla o se acaba el tiempo, el pedido sigue `Pendiente` y se vuelve a avisar en la siguiente corrida.

La guía original no sirve para decidir el cierre: dice `DEVUELTA` desde que el paquete sale de regreso, no cuando llega.

Los pedidos con `Fecha Entrega` quedan fuera. Si salieran de `Devolucion`, entrarían a la liquidación de apalancamiento. La pasada tampoco escribe `Fecha Entrega`.

| Variable (opcional) | Efecto |
| --- | --- |
| `REVISION_DEVOLUCIONES=false` | Apaga la pasada sin desplegar. |
| `MAX_DEVOLUCIONES_POR_CORRIDA` | Cambia el tope de 2 000 por corrida. |

## Logs

- `[REQUEST]`: guías pendientes y concurrencia.
- `[PROGRESO]`: cada 500 guías, con `msEnviaProm` y `msDbProm`.
- `[ERROR]`: una línea por guía fallida; no detiene a las demás.
- `[RESULT]`: totales y duración.
- `[DEVOLUCIONES]`: pedidos pendientes, revisados, cerrados, en camino y fallidos de la segunda pasada (PR 947).

Si una corrida se corta por tiempo no escribe `[RESULT]`; los promedios del último `[PROGRESO]` muestran dónde se iba el tiempo.
