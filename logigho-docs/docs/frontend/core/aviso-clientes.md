---

## Autor: Yadilton Torres

Fecha creacion: 2026-12-17
Estado: desarrollo
Tipo: servicio

# Servicio: AvisoClientesService

**Ubicación:** `src/app/core/application/services/clientes-tienda/aviso-clientes.service.ts`
**Inyección:** `providedIn: 'root'`
**Usado por:** [Crear pedido 1 a 1](../components/modal-creacion-pedidos.component.md), el flujo masivo (paso Resumen), [Genera guías](../views/tienda/pedidos-masivo/genera-guias/genera-guias.md) y [Generar guías de Pedidos y Hoko](../components/modal-generar-guias.component.md)

---

## ¿Qué hace?

Antes de generar guías, revisa si algún destinatario está **bloqueado** o **en rojo** en su tienda (ver [Clientes de la tienda](clientes-tienda.md)) y muestra el mismo aviso en todas las pantallas que crean guías:

- **Bloqueado:** lo dice, con quién lo bloqueó, cuándo y el motivo. Si el usuario puede desbloquear en esa tienda, deja **desbloquear ahí mismo** y seguir. En cargas masivas también deja **seguir sin los bloqueados**.
- **En rojo:** avisa cuántos pedidos terminados devolvió y deja **seguir igual** o cancelar.

Si la consulta falla, **no frena la guía**: el aviso es una ayuda.

---

## Pantallas que lo usan

| Pantalla | Cómo lo llama | Opciones con bloqueados |
| --- | --- | --- |
| **Crear pedido 1 a 1** (`ModalCreacionPedidosComponent`) | `ofrecerDesbloqueo(...)` cuando `avisoDestinatario` dice «bloqueado» | Desbloquear y crear la guía, o Cambiar destinatario |
| **Flujo masivo**, paso Resumen (`StepResumenComponent`) | `revisarCarga(destinatarios con fila)`; mientras revisa, el botón dice *«Revisando clientes…»* | Desbloquear y seguir, Seguir sin los bloqueados o Cancelar |
| **Genera guías** de la carga antigua (`GeneraGuiasComponent`) | `revisarCarga(destinatarios con fila)` antes de `cargaPreenvios` | Igual que el flujo masivo |
| **Generar guías** de Pedidos y Hoko (`ModalTableComponent`) | `revisarCarga(destinatarios con fila)` en `executeGuideGeneration()` | Igual que el flujo masivo |

El destinatario es `DestinatarioGuia`: `clave` (`T:`/`D:`), `tienda`, `nombre` y, en los masivos, `fila` (la fila de `CargaPedido`). La clave y el nombre de una fila salen de `claveDeFilaCarga` y `nombreDeFilaCarga`.

---

## Aviso de bloqueados

Título *«Este cliente está bloqueado»* (uno) o *«Hay clientes bloqueados»* (varios). Se nombran hasta 8 clientes y el resto va como *«y N más»*. Cada uno con nombre, teléfono o documento, tienda, quién lo bloqueó, cuándo y el motivo.

| Botón | Cuándo sale | Qué hace |
| --- | --- | --- |
| **Desbloquear y crear la guía** (1 a 1) / **Desbloquear y seguir** (masivos) | Si el usuario puede desbloquear en **todas** esas tiendas (`puedeBloquearEn`) | Pide un motivo **opcional** y registra un evento `Desbloqueado` en `Bloqueocliente` por cada cliente; luego sigue con la generación. Si falla: *«No se pudo desbloquear. Intenta de nuevo.»* |
| **Seguir sin los bloqueados** | Solo en masivos, si cada bloqueado trae su fila (`IdCarga` e `IdOrdenPedido`) y queda al menos un pedido por generar | Deja esas filas de `CargaPedido` en `Estado: Rechazado` con `ERROR` *«Cliente bloqueado en la tienda: no se generó la guía.»* y genera las demás. Si falla: *«No se pudieron apartar los pedidos bloqueados. Intenta de nuevo.»* |
| **Cambiar destinatario** (1 a 1) / **Cancelar** | Siempre | No genera nada |
| **Entendido** | Si el usuario no puede desbloquear | No genera nada (*«Solo un usuario de esa tienda puede desbloquearlo…»*). En masivos sigue ofreciendo «Seguir sin los bloqueados» |

Para apartar una fila se usa el método genérico con actualización por filtro:

```
PUT metodoGenerico?coleccion=CargaPedido&blnUpdateAll=true&IdCarga:int={IdCarga}&IdOrdenPedido:int={IdOrdenPedido}
{ "Estado": "Rechazado", "ERROR": "Cliente bloqueado en la tienda: no se generó la guía." }
```

La generación (`cargaPreenvios`) solo recibe `{ IdCarga, TipoEtiqueta, CargarAlarmas }`: el front no puede pasarle qué filas saltar. Por eso las filas apartadas quedan en «Rechazado», el mismo estado de las que rechaza la validación.

---

## Aviso de clientes en rojo

Sale después del de bloqueados y no incluye a los que se apartaron.

- Masivos: *«Clientes con muchas devoluciones»*, con *«devolvió N de M terminados»* por cliente. Botones **Seguir igual** y **Cancelar**.
- 1 a 1: *«Cliente con muchas devoluciones»*, con el % y la tienda. Botones **Crear la guía igual** y cancelar.

---

## API

| Método | Descripción |
| --- | --- |
| `revisarCarga(destinatarios, alRevisar?)` | Revisa una carga masiva. `alRevisar(true/false)` avisa cuándo empieza y termina la consulta. Devuelve `true` si se puede generar |
| `ofrecerDesbloqueo(destinatarios, estados)` | Aviso de bloqueados del 1 a 1 (sin «Seguir sin los bloqueados»). Devuelve `true` si se desbloqueó |

---

## Idioma

Textos en `i18n/componentes/a.{es,en,pt}.json` → `avisoClientes`. El aviso en rojo del 1 a 1 usa `modalCreacionPedidos.avisoCliente` y el texto *«Revisando clientes…»* está en `i18n/tienda/a.*.json` → `stepResumen.clientes.revisando`.

---

## Historial de cambios

| Fecha | Autor | Cambio |
|---|---|---|
| 2026-12-17 | Yadilton Torres | Creación del servicio: el mismo aviso de bloqueados y clientes en rojo en el 1 a 1, el flujo masivo, la carga antigua y Generar guías; desbloquear en el momento y «Seguir sin los bloqueados» en los masivos. |

---

## Observaciones

- Tests: `aviso-clientes.service.spec.ts` (9 pruebas): sin aviso, desbloquear con motivo, seguir sin los bloqueados (URL del `PUT`), cancelar, todos bloqueados (sin «Seguir sin»), usuario que no puede desbloquear, 1 a 1, clientes en rojo y consulta fallida.
- Que una fila en `Rechazado` no reciba guía depende de la lambda `cargaPreenvios`, no del front. Revisarlo en cada prueba de «Seguir sin los bloqueados» y si la lambda cambia.
