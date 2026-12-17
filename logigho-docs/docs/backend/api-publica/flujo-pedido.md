# Flujo de un pedido

## Estados de la solicitud

`Recibida → Reservada → Creando → Creada`. Desde `Creando` puede terminar en `Fallida` o `Incierta`. Una guía creada puede pasar a `Anulada`. **(observado: `Dominio/Solicitudes/EstadoSolicitud.cs`)**

## Crear un pedido

```mermaid
sequenceDiagram
  participant C as Integrador
  participant A as ApiLambdaGuias
  participant M as Mongo
  participant K as Cupo
  participant T as Transportadora
  participant Q as SQS
  participant W as Worker
  C->>A: POST /v1/pedidos (Idempotency-Key)
  A->>M: ¿clave ya existe?
  alt misma clave y mismo cuerpo
    A-->>C: lo guardado, sin revalidar
  else misma clave, otro cuerpo
    A-->>C: 422 IDEMPOTENCY_CONFLICTO
  else clave nueva
    A->>A: valida cuerpo, permisos, cobertura
    A->>M: inserta solicitud (índice único)
    A->>K: reserva cupo (atómico)
    alt camino en línea
      A->>T: crea la guía (1 sola llamada)
      A->>M: guarda resultado
      A-->>C: 201 con número de guía
      A->>Q: encola (después de guardar)
    else camino por cola
      A->>Q: encola
      A->>M: sondeo con backoff hasta ESPERA_RESPUESTA_SEGUNDOS
      A-->>C: 201 si ya hay guía, si no 202
    end
    Q->>W: etiqueta, inventario, ajuste de cupo
  end
```

Orden de `CrearGuia` **(observado: `Aplicacion/CasosUso/CrearGuia.cs`)**:

1. Clave idempotente.
2. Lectura estricta y validación campo por campo.
3. Permisos, catálogos, origen y cobertura (`PrepararGuia`).
4. Registro de la solicitud (la unicidad la impone el índice).
5. Reserva de cupo. Si rechaza, la solicitud queda `Fallida`.
6. `Reservada` y a la cola.

## Idempotencia

- Una `Idempotency-Key` por cliente. El índice único `ux_ApiSolicitudesGuia_Cliente_Key` es lo que impide duplicados.
- La huella del cuerpo incluye los campos de ventas propias (`idVentaDatos`, `origenVenta`, `apiVenta`).
- Misma clave aún procesándose: 409 `SOLICITUD_EN_CURSO`.
- Detalle de diseño: [ADR de idempotencia](../lambdas-dotnet/aplicacion/ServicioPublicoLogigho/Guias/adr-003-idempotencia.md).

## Plazos

La petición dura como máximo 29 s (API Gateway).

| Valor | Defecto | Regla |
|---|---|---|
| `PRESUPUESTO_CREACION_EN_LINEA_SEGUNDOS` | 15 (máx. 20) | `min(esto, 29 − transcurrido − 4)`; con menos de 2 s útiles va por cola |
| `ESPERA_RESPUESTA_SEGUNDOS` | 20 (máx. 25) | Se recorta a lo que quede menos 2 s |
| `LIMITE_CREACION_EN_LINEA` | 20 por transportadora | Lleno = cola |
| `CREACION_EN_LINEA_SOLO_COLA` | `Tcc` | Su peor caso (~70 s) no cabe |

Sondeo: 250 ms, 500 ms, 1 s, 2 s (tope). Tras un `NoEnviada` en línea sigue esperando al worker dentro del mismo tope **(Iker, 2026-12-01, P17)**.

## Sin reintento ciego

La API **nunca reintenta a ciegas** la creación: podría duplicar una guía real que se cobra. Solo se reintenta si la petición no llegó a salir. Resultados de un adaptador:

| Resultado | Cuándo | Efecto |
|---|---|---|
| `Creada` | 2xx con guía válida | Sigue el flujo |
| `Rechazada` | Rechazo de negocio | `Fallida`, libera cupo |
| `Incierta` | Timeout, 5xx, 408, respuesta ilegible | Se conserva la reserva; a las 24 h sin confirmar pasa a `Fallida` con la causa |
| `NoEnviada` | 401/403/429 o sin conexión | Vuelve a `Reservada` |

## Worker

Procesa lotes de SQS. Reporta solo los mensajes fallidos. Un mensaje que falla varias veces termina en la DLQ (la configura Terraform). Peor caso del sticker de Envía: 55 s dentro de los 120 s de la Lambda.

## Reconciliador

Corre cada 5 minutos (regla de EventBridge) y **nunca crea una guía**. **(observado: `Aplicacion/Reconciliacion/Reconciliador.cs`)**

| Situación | Edad | Acción |
|---|---|---|
| `Creando` | > 5 min | Pasa a `Incierta` |
| `Recibida` | > 10 min | `Fallida` y recupera/libera cupo |
| `Reservada` | > 2 min | Reencola |
| Pasos pendientes | > 5 min | Reencola |
| `Incierta` | > 10 min | Intenta resolver; si no, alarma. A las 24 h (`HORAS_CIERRE_INCIERTA`) la pasa a `Fallida` con la causa de su última traza |

Máximo 200 solicitudes por ciclo y categoría. Después corren dos pasos más, cada uno con su presupuesto y sin poder tumbar al reconciliador: el [job de saldo](cupo-y-wallet.md#job-de-saldo) y la reparación del libro.

!!! warning "Reconciliador apagado en producción al nacer"
    El plan de salida lo deja apagado (`reconciliador_habilitado = false`) y se enciende por Terraform tras el CD. Mientras esté apagado, no corren el job de saldo ni la liberación de anuladas. **(observado: `plan-despliegue-prod-2.md`; estado real: hipótesis)**

## Inciertas

Una `Incierta` es un pedido del que no se sabe si la transportadora creó la guía. Ninguna transportadora se puede consultar por referencia, así que el reconciliador no puede confirmarla. Desde la spec 052 (2026-12-16) la cierra sola: a las 24 h pasa a `Fallida` con «Cerrada por LogiGho: <causa>…». Una persona puede revisarla antes de que se cumplan esas 24 h. El procedimiento está en [Operación y runbooks](operacion-y-runbooks.md#solicitudes-inciertas).

Servicio de resolución: `IResolverIncierta` con `ComoCreadaAsync` y `ComoNoCreadaAsync`. **No hay host que lo exponga** (ni endpoint ni comando); está registrado en `DependencyInjection` pero nadie lo llama **(observado: grep en `src/`)**. Bloquea el uso operativo en producción.

## Anular

La anulación corre en la API, no en el worker. Orden **(observado: README, «Anulación»)**:

1. Dueño y solicitud.
2. **Estado en la transportadora** (catálogo `CatalogoEstadosTransportadora`; sin fila = desconocido = no anulable).
3. Anulación en la transportadora, si `AnulacionExterna` está activa (TCC y Servientrega la tienen **apagada** por defecto).
4. Cambio condicional en `PedidosInter`.
5. Solicitud y cupo (liberación una sola vez).

Respuestas: 200 anulado (repetir también da 200), 409 `PEDIDO_NO_ANULABLE` (con `motivo`), 409 `REFERENCIA_AMBIGUA` si el número de guía coincide con varias solicitudes, 503 `TRANSPORTADORA_NO_DISPONIBLE`. Presupuesto total 20 s (`PRESUPUESTO_ANULACION_SEGUNDOS`).

**Anulación divergente:** la transportadora anuló pero el pedido de LogiGho ya había cambiado. La solicitud queda marcada para revisión manual y no libera cupo.

**Anulada desde el sitio:** el job de saldo libera la reserva de guías de la API cuyo pedido figura `Anulada` en `PedidosInter` (hasta 50 por tienda y ciclo).

## Inventario

El worker avisa la salida a `URL_AVISO_INVENTARIO`. Si luego se anula, avisa la anulación (`{"Guias":[n],"Estado":"Anulada"}`). `AVISO_INVENTARIO_ANULACION=false` apaga solo ese aviso. Sin la URL (PreProd) se omite.

## Discrepancias

- La spec dice que `GET /v1/pedidos?numeroGuia=` es una búsqueda aparte. El README (más nuevo) lo trata como alias de `numeropreenvio` de la lista. Gana el README.
- El runbook de inciertas (2026-11-27) y el código coinciden: sigue pendiente el host de resolución.
