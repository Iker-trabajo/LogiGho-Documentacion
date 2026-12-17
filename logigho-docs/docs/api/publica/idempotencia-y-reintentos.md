# Idempotencia y reintentos

Una llamada de creación puede fallar a medias: se corta la red, vence tu tiempo de espera, o la transportadora tarda. Sin protección, repetir la llamada podría crear **dos guías** para el mismo envío. La cabecera `Idempotency-Key` evita eso.

## La cabecera `Idempotency-Key`

Es obligatoria en `POST /v1/pedidos`. En lotes va dentro de cada pedido como `idempotencyKey`.

- Una clave única **por pedido de tu sistema**. Un buen origen es tu número de orden más una versión: `orden-10045-v1`.
- Hasta 255 caracteres, sin caracteres de control. Los espacios al inicio y al final se ignoran.
- La unicidad es por cuenta: la clave de otro cliente no choca con la tuya.
- Guarda la clave junto con tu pedido antes de enviarlo. Así puedes reutilizarla si reintentas.

Sin la cabecera, responde `400` con `errores[]` indicando `Idempotency-Key`.

## Qué pasa al repetir la llamada

LogiGho compara la clave y el contenido del cuerpo. El contenido se compara de forma normalizada: cambiar el orden de las propiedades, los espacios o escribir `1.0` en vez de `1` no cuenta como un cuerpo distinto.

| Situación | Respuesta |
|---|---|
| Primera vez con esa clave | Procesa el pedido (`201` o `202`). |
| Misma clave, mismo cuerpo, pedido ya terminado (`CREADA`, `INCIERTA`, `ANULADA`) | `200 OK` con el pedido guardado. No se crea otra guía. |
| Misma clave, mismo cuerpo, pedido todavía en proceso (`RECIBIDA`, `CREANDO`) | `409 SOLICITUD_EN_CURSO`, con el `solicitudId`. Consúltalo con `GET /v1/pedidos/{id}`. |
| Misma clave, **cuerpo distinto** | `422 IDEMPOTENCY_CONFLICTO`. Para un pedido nuevo usa una clave nueva. |
| Pedido anterior con esa clave quedó `FALLIDA` | La clave se libera: la llamada crea un pedido nuevo. |

## Cómo reintentar

1. **Guarda la clave** antes de la primera llamada.
2. Reintenta con la **misma clave y el mismo cuerpo** cuando:
   - se cortó la conexión o venció tu tiempo de espera;
   - recibiste `500 ERROR_INTERNO`;
   - recibiste `503` (`TRANSPORTADORA_NO_DISPONIBLE`, `CUPO_NO_DISPONIBLE`). Tu pedido no se duplica.
3. Usa espera creciente entre intentos (por ejemplo 1, 2, 4, 8 segundos) y un tope de intentos.
4. **No reintentes** `400`, `403`, `404`, `422` hasta corregir la causa. Con un `422` por cupo, espera a tener cupo.
5. Con `429 LIMITE_DIARIO_ALCANZADO`, espera al día siguiente o pide a LogiGho subir el límite.
6. Si recibes `202` o `409 SOLICITUD_EN_CURSO`, **consulta**, no reenvíes: repite `GET /v1/pedidos/{id}` con pausas hasta que el estado cambie.

Fija en tu cliente un tiempo de espera de al menos 30 segundos para las llamadas de creación. La API puede esperar varios segundos a que la guía quede lista antes de responder.

!!! tip "Si perdiste la respuesta"
    Si enviaste el pedido y no sabes si llegó, repite la llamada con la misma clave y el mismo cuerpo. Si ya se creó, recibes el mismo pedido (`200`). Si no, se crea ahora.

## Pedidos inciertos

Un pedido queda `INCIERTA` cuando LogiGho le pidió la guía a la transportadora y esta no respondió a tiempo (o respondió algo ambiguo). **No se sabe si la guía existe.**

Qué hacer desde tu lado:

- **No lo reenvíes con una clave nueva.** Si la guía sí existía, crearías un duplicado y se cobraría dos veces.
- Repetir la misma clave y cuerpo es seguro: devuelve `200` con el pedido `INCIERTA`, sin crear otra guía.
- Mientras está `INCIERTA`, `motivo` dice qué pasó (por ejemplo, «Interrapidísimo no respondió a tiempo (15 s)» o «respondió con una falla (HTTP 500)»).
- Consulta `GET /v1/pedidos/{id}` cada cierto tiempo. LogiGho intenta confirmarlo y lo pasa a `CREADA` o `FALLIDA`.
- **Si en 24 horas no se confirma**, el pedido pasa a `FALLIDA` con un `motivo` que empieza por «Cerrada por LogiGho:» y cuenta la causa. Antes de reenviarlo con una clave nueva, revisa si esa venta ya tiene guía (por ejemplo, si la reenviaste mientras estaba `INCIERTA`). Este paso no envía webhook: se ve al consultar el pedido.
- Mientras está `INCIERTA` no se libera el cupo reservado; al pasar a `FALLIDA` se libera.
- Si el pedido trae `idVentaDatos` (opcional, propio de las tiendas LogiGho) y esa misma venta ya tiene otro pedido `CREADA` posterior, LogiGho cierra el `INCIERTA` antes, con un `motivo` que indica la guía buena.

!!! info "Falla de arranque de Interrapidísimo"
    Si Interrapidísimo responde con su falla interna de arranque (HTTP 500 «inicializador de tipo … FabricaServicios»), el pedido **no** queda `INCIERTA`: LogiGho lo reintenta solo hasta 5 veces. Si sigue fallando, pasa a `FALLIDA` con `TransportadoraNoDisponible`.

## Anular es idempotente

`POST /v1/pedidos/{id}/anulacion` no necesita clave: anular un pedido ya anulado responde `200` igual que la primera vez, y el cupo se libera una sola vez.
