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

## Logs

- `[REQUEST]`: guías pendientes y concurrencia.
- `[PROGRESO]`: cada 500 guías, con `msEnviaProm` y `msDbProm`.
- `[ERROR]`: una línea por guía fallida; no detiene a las demás.
- `[RESULT]`: totales y duración.

Si una corrida se corta por tiempo no escribe `[RESULT]`; los promedios del último `[PROGRESO]` muestran dónde se iba el tiempo.
