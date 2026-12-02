# Cupo y wallet

El cupo limita cuánto puede comprometer cada tienda al crear guías por la API. El **wallet** es el saldo de la tienda que lee el portal.

## Conceptos

**(observado: `Logigho.Guias.Dominio/Cupo/Enums.cs`)**

| Concepto | Valores | Significado |
|---|---|---|
| Modo | `Prepago`, `Credito`, `Bloqueado` | Prepago: solo su saldo (límite 0). Crédito: LogiGho presta hasta `LimiteCredito`. Bloqueado: no crea guías |
| Aplicación | `Observar`, `Aplicar` | Observar: reserva y libera pero no rechaza. Aplicar: rechaza con `CUPO_INSUFICIENTE` |
| Origen de reserva | `Estimado`, `Real` | Antes de crear se estima; después se ajusta con el costo real |
| Movimientos | `Reserva`, `AjusteReserva`, `Liberacion`, `Consumo`, `Correccion`, `Suspension`, `Desbloqueo`, `AjusteLimite`, `CambioModo`, `Recalculo` | Líneas del libro `ApiMovimientosCupo` |

Solo `Reserva`, `AjusteReserva`, `Liberacion` y `Consumo` mueven `Reservado`.

## Fórmula

Aprobada por Iker (2026-11-29):

```
Base       = SaldoConfiable + LimiteCredito − ExposicionExterna − ServiciosPorCobrar
Disponible = Base − Reservado
```

| Cifra | Fuente |
|---|---|
| `SaldoConfiable` | `ResumenSaldoActualLogigho.TotalSaldo` de la tienda |
| `ExposicionExterna` | Guías abiertas en `PedidosInter` creadas por otros canales (las de la API ya reservan) |
| `ServiciosPorCobrar` | Cota conservadora del cobro de servicios (guías `Pendiente` y `PorValidar` más ajuste de cierre) |
| `Reservado` | Solo lo mueven las reservas de la API, de forma atómica |

!!! note "Diverge de la regla RC-003"
    `cupo.md` decía recalcular desde las fuentes y no leer el snapshot. Iker eligió el `TotalSaldo` de la liquidación. Se asumen los límites de ese snapshot (varios escritores).

## Reserva

La reserva estimada usa la columna de flete más cara de la tienda, crecida con el peso facturable, más un margen. `RESERVA_FACTOR_SEGURIDAD` (1.25) aplica si la tienda no trae `MargenEstimacionPct`. El peso sobre un kilo es una **estimación conservadora a confirmar con Iker**. Después de crear la guía se ajusta con el costo real (`CupoAjustado`). Fallo definitivo o anulación: `Liberacion` una sola vez (`_id` determinista `{solicitudId}:Liberacion:1`).

## Job de saldo

Corre como paso del reconciliador, cada 5 min, con presupuesto propio (60 s por defecto). Cada tienda se recalcula cada 15 min (`RECALCULO_CUPO_FRECUENCIA_MINUTOS`).

- **Escritura segura:** un solo `findOneAndUpdate` con guarda `{Version, Base}` y `$inc`. Nunca escribe `Disponible` ni `Reservado` enteros. Hasta 3 reintentos.
- **Fuente no disponible** (falta índice, consulta cortada): conserva el último valor y **no avanza** `Saldo.CalculadoEn`. En `Aplicar`, pasados 60 min el API deja de confiar en el saldo (503).
- **Suspensión:** en `Aplicar`, `Disponible ≤ 0` suspende la tienda; se levanta a mano.
- **Consumo:** cuando una guía de la API se liquida, su reserva se libera con una línea `Consumo` (una vez por guía), solo si la liquidación es anterior al saldo leído.
- **Anuladas fuera de la API:** se libera la reserva de guías cuyo pedido figura `Anulada` en `PedidosInter`.
- **Apagado sin desplegar:** `RECALCULO_CUPO_HABILITADO=false`.

Variables del job: `RECALCULO_CUPO_*`, `EXPOSICION_MARGEN_LIQUIDACION_HORAS` (6), `EXPOSICION_MAX_GUIAS` (20 000). Índices ajenos requeridos: ver [Datos en Mongo](datos-mongo.md#indices-ajenos-indicesapiajenos).

## CRUD del cupo (administración)

Spec `spec-cupo-crud`. Rutas en [Backend del portal](portal-backend.md#administracion-del-cupo).

- Cada cambio escribe en el mismo documento `UltimoCambio` (outbox) y luego las líneas del libro con `_id` `admin:{IdTienda}:{VersionNueva}:{Tipo}`. Si el libro falla, responde 200 y el reconciliador repara (`ReparadorLibroCupo`, cupos de las últimas 24 h, hasta 200).
- Concurrencia optimista con `version`: otra versión da 409 `ESTADO_INVALIDO`.
- **Alta automática:** al crear una aplicación o cambiar sus tiendas, cada tienda sin cupo recibe uno (Prepago, crédito 0, Observar).

## Wallet para el cliente

`GET /v1/cupo` (API) devuelve por tienda solo: `tiendaId`, `nombre`, `saldoWallet`, `cupo`, `sinLiquidar`, `reservado`, `saldoDisponible`. No expone modo, aplicación, base ni servicios por cobrar.

`GET /portal/v1/cupo` devuelve la suma y, por tienda, más campos (`modo`, `aplicacion`, `suspendida`, `saldoCalculadoEn`...). Todas las tiendas del cliente salen, también las sin documento de cupo. Cuando el wallet no está calculado, el portal avisa `walletNoDisponible`: el front **no muestra 0** y pide un respaldo ([Arquitectura del front](../../frontend/logi-connect/arquitectura.md#wallet-de-respaldo)).

## Discrepancias

- La spec 038 (P14) describe `GET /v1/cupo` con `modo`, `aplicacion`, `base`, `utilizacion` y `suspension`. El contrato final de 2026-12-01 es el simple de arriba. **Gana el README/código.** Es un cambio de contrato.
- `GET /v1/cupo/movimientos` usa cursor (`cursor`, `limite`); el README dice "no cambió". Coherente con `CupoEndpoints.cs`.
- `cobroPorGuia` del portal es siempre `null` (no hay fuente fiable de la tarifa). **(observado: README)**
- Pendiente de Iker: `Vencida`, cargos `CadaPeriodo` y el faltante del "mínimo del rango más bajo" no cuentan en `ServiciosPorCobrar`; auditoría nocturna del libro sin programar.
