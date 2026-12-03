# Límites y paginación

## Tamaños máximos

| Qué | Límite |
|---|---|
| Cuerpo de `POST /v1/pedidos` | 64 KB. Más responde `413`. |
| Cuerpo de `POST /v1/lotes` | 1 MB. Más responde `413`. |
| Pedidos por lote | 50 por defecto (se puede ajustar por cuenta). Más responde `422 LOTE_DEMASIADO_GRANDE`. |
| Cuerpo de la anulación | 4 KB. |
| `comentario` de anulación | 250 caracteres. |
| `Idempotency-Key` | 255 caracteres. |
| Líneas de `productos` por pedido | 18. |
| `pageSize` en `GET /v1/pedidos` | 500 (100 por defecto). |
| `limite` en `GET /v1/cupo/movimientos` | 100 (50 por defecto). |

Los límites de texto por campo y por transportadora están en [Pedidos](pedidos.md).

## Paginación de la lista de pedidos

`GET /v1/pedidos` pagina por número de página.

```bash
curl "{{BASE_URL}}/v1/pedidos?page=2&pageSize=100&fechaDesde=2026-12-01&fechaHasta=2026-12-02" \
  -H "Authorization: Bearer $TOKEN" -H "x-api-key: $API_KEY"
```

- `page` empieza en 1. `NumeroPaginas` y `TotalRegistros` vienen en la respuesta.
- El orden es del más reciente al más antiguo y estable entre páginas.
- Un valor inválido de `page` o `pageSize` se ignora y se usa el valor por defecto; no hay error.
- LogiGho define una fecha mínima de consulta: no verás pedidos anteriores a ella aunque pidas un `fechaDesde` menor.
- Si la búsqueda es muy grande, la base la corta y responde `503 CONSULTA_DEMORADA` con `Retry-After: 5`. Acótala con un rango de fechas más corto y más filtros.

!!! tip
    Para sincronizar todo, recorre `page` desde 1 hasta `NumeroPaginas` con un rango de fechas acotado. Para saber de un pedido concreto, usa `GET /v1/pedidos/{id}`: es más rápido y no depende de la lista.

## Paginación de movimientos del saldo

`GET /v1/cupo/movimientos` pagina con **cursor**, no con número de página.

1. Pide la primera página con `tiendaId` (obligatorio) y, si quieres, `limite` (1 a 100).
2. La respuesta trae `siguienteCursor`.
3. Envíalo como `cursor` para pedir la página siguiente.
4. Cuando `siguienteCursor` es `null`, no hay más.

```bash
curl "{{BASE_URL}}/v1/cupo/movimientos?tiendaId=9001&limite=50&cursor=$CURSOR" \
  -H "Authorization: Bearer $TOKEN" -H "x-api-key: $API_KEY"
```

El cursor es opaco: no lo construyas ni lo modifiques. Uno inválido responde `400 VALIDACION`. Si la consulta tarda demasiado, `503 CONSULTA_DEMORADA`: reintenta con un `limite` menor.

## Límites de uso

- **Límite diario de guías.** Tu cuenta o tus tiendas pueden tener un tope de guías por día. Al alcanzarlo, `429 LIMITE_DIARIO_ALCANZADO`.
- **Plan de uso del API Gateway.** La llave de uso (`x-api-key`) está asociada a un plan con límite de peticiones por segundo y cuota diaria. Si lo superas recibes `429`. Valores iniciales: 20 peticiones por segundo, ráfaga de 40 y 20 000 por día por llave. LogiGho puede ajustarlos por cliente.
<!-- discrepancia: los valores del plan de uso salen de specs/038_plataforma_publica/analisis.md (tabla de variables.tf, "20 req/s, ráfaga 40, 20 000/día por llave") y se describen allí como valores por defecto a recalcular por cliente; no se verificaron contra la infraestructura desplegada. Hipótesis: confirmar el valor definitivo antes de publicar. -->
- **Creación en línea.** La API puede esperar varios segundos antes de responder la creación y nunca pasa del plazo del gateway (29 s). Con mucho tráfico o en lotes, responde `202` enseguida y la guía se crea en segundo plano.

!!! note "Recomendaciones de cliente"
    - Pon un tiempo de espera de al menos 30 segundos en las llamadas de creación.
    - Ante `429` o `503`, espera con retroceso creciente y no lances reintentos en paralelo.
    - Usa `Retry-After` cuando venga (5 s en consultas demoradas, 15 s en etiquetas pendientes).
