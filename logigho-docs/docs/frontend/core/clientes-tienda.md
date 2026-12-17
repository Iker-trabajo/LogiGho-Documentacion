---

## Autor: Yadilton Torres

Fecha creacion: 2026-12-15
Estado: desarrollo

# Módulo de dominio: clientes-tienda.ts

**Ubicación:** `src/app/core/domain/clientes-tienda.ts`
**Consultas:** `src/app/core/application/services/clientes-tienda/clientes-tienda.pipeline.ts`
**Repositorio:** `src/app/core/application/services/clientes-tienda/clientes-tienda.repository.ts` (`ClientesTiendaRepository`)
**Usado por:** [Mis clientes](../views/tienda/mis-clientes/mis-clientes.md) y los [Avisos al crear guías](aviso-clientes.md)

---

## ¿Qué hace?

Reglas **puras** de los clientes de una tienda: quién es un cliente, cómo se cuentan sus pedidos, de qué color es su semáforo, si está bloqueado y quién puede bloquearlo. Aquí no hay HTTP; por eso cada regla se prueba sin pintar nada, igual que [cliente-anterior.ts](cliente-anterior.md).

Las mismas reglas se repiten **dentro de Mongo** en `clientes-tienda.pipeline.ts`, para que el servidor agrupe los pedidos y el navegador reciba solo una página ya calculada. Si cambia una regla, cambian las dos.

---

## Quién es un cliente

- Un cliente es la persona que le compró a **una tienda**. El mismo cliente en dos tiendas son dos filas.
- Se reconoce por su **teléfono**. El documento solo se usa si el pedido no trae teléfono (muchas veces es el mismo número).
- La clave es `T:<teléfono>` o `D:<documento>`, siempre solo dígitos.
- **Teléfono:** se lee como número, texto o `{ $numberLong }`. Se quita el indicativo 57 de un celular y, si el campo trae dos números pegados, se queda con los 10 primeros. Con menos de 7 dígitos se toma como «sin teléfono».
- **Documento** (`Identificacion(Opcional)`): con menos de 5 dígitos o en 0 se toma como «sin documento».
- Un pedido sin teléfono ni documento no cuenta para ningún cliente.
- En las cargas masivas las columnas pueden venir como en el Excel (`TELEFONO`, `IDENTIFICACION (OPCIONAL)`, `NOMBRE COMPLETO`) o como en `PedidosInter`: se buscan sin importar mayúsculas, tildes ni símbolos (`claveDeFilaCarga`, `nombreDeFilaCarga`).

---

## Pedidos y semáforo

Los estados se agrupan igual que en la vista de Pedidos:

| Grupo | Estados |
| --- | --- |
| Entregado | `digitalizada`, `archivada`, `entregada`, `pagada`, `pagado`, `disposición final` |
| Devuelto | Todo estado que empieza por «devoluci» (*Devolución ratificada*, *Devolucion Regional*…) |
| Anulado | `cancelado`, `cancelada`, `error por saldo`, `anulada`, `preanulado` |
| En camino | Cualquier otro (creado, en camino, en novedad…) |

- Los **anulados no cuentan** en ninguna cifra; en el historial del detalle sí se ven.
- **Terminados** = entregados + devueltos. Los porcentajes y el semáforo salen solo de los terminados: un pedido en camino todavía no dice nada del cliente.
- Los porcentajes llevan un decimal y se calculan multiplicando antes de dividir.

| Semáforo | Regla (sobre los terminados) |
| --- | --- |
| Sin historial | Menos de 5 terminados (`MIN_PEDIDOS_SEMAFORO`) |
| Verde | Devuelve **menos del 10 %** (`LIMITE_VERDE`) |
| Amarillo | Del 10 % **al 25 % incluido** (`LIMITE_AMARILLO`) |
| Rojo | Más del 25 % |

El semáforo se decide con números enteros (devueltos × 100 frente a terminados × límite), así que es exacto en el borde: 1 de 10 (10 %) es amarillo, 5 de 20 (25 %) sigue amarillo y 6 de 20 (30 %) es rojo.

---

## Bloqueo

- El bloqueo es **por tienda** y se guarda como eventos en `Bloqueocliente` (ver [Campos de Bloqueocliente](../views/tienda/mis-clientes/bloqueocliente-campos.md)).
- El estado actual de un cliente en una tienda es el de su **evento más reciente** (`estadoBloqueoDe`). Si es `Desbloqueado`, o no hay eventos, el cliente funciona normal.
- **Quién puede bloquear o desbloquear** (`puedeBloquearEn`):
    - quien tiene esa tienda **con su nombre** en `tiendas_asignadas`;
    - quien tiene **«Todas»** y además el rol **`Desarrollador`**, en cualquier tienda.
    - Con «Todas» pero sin ese rol, solo en las tiendas que tenga con nombre.

---

## Aviso al crear una guía

`avisoDestinatario(bloqueo, metricas)` decide qué aviso sale al crear una guía:

1. **Bloqueado** si el cliente está bloqueado en esa tienda.
2. Si no, **rojo** si su semáforo es rojo.
3. Si no, ninguno.

Cómo se muestra cada aviso: [Avisos al crear guías](aviso-clientes.md).

---

## API del módulo

| Función | Descripción |
| --- | --- |
| `digitosDe(valor)` | Solo los dígitos de un número, texto o `{ $numberLong }` |
| `normalizarTelefono(valor)` / `normalizarDocumento(valor)` | Teléfono y documento limpios, o `""` si no sirven |
| `claveDelPedido(pedido)` / `claveDeDestinatario(documento, telefono)` / `claveDeFilaCarga(fila)` | Clave `T:`/`D:` del cliente, o `null` |
| `nombreDeFilaCarga(fila)` | Nombre del destinatario de una fila de carga masiva |
| `clasificarEstado(estado)` | `'entregado'`, `'devuelto'`, `'anulado'` u `'otro'` |
| `calcularMetricas(estados)` / `armarMetricas(total, entregados, devueltos)` | `MetricasCliente`: total, entregados, devueltos, terminados, en camino y porcentajes |
| `porcentajeDe(parte, total)` | Porcentaje con un decimal |
| `semaforoDe(metricas)` | `'verde'`, `'amarillo'`, `'rojo'` o `'sin-historial'` |
| `campoDeClave(clave)` / `claveDeEvento(evento)` | Paso entre la clave del cliente y los campos `Telefono` / `Identificacion` de `Bloqueocliente` |
| `estadoBloqueoDe(eventos)` | `EstadoBloqueo`: bloqueado, motivo, usuario, fecha, `idTienda` y nombre del cliente |
| `tiendasDe(texto)` / `tieneTodasLasTiendas(tiendas)` | Tiendas del usuario y si tiene «Todas» |
| `esUsuarioDeTienda(tiendas, tienda)` / `puedeBloquearEn(tiendas, roles, tienda)` | Si es de la tienda y si puede bloquear |
| `avisoDestinatario(bloqueo, metricas)` | Qué aviso mostrar al crear una guía |
| `soloFecha(valor)` | `AAAA-MM-DD` de una fecha guardada |

---

## Consultas

`clientes-tienda.pipeline.ts` arma las agregaciones que se envían con `consultarConPipeline`. Son funciones puras.

| Función | Qué devuelve |
| --- | --- |
| `pipelineListaClientes(filtros, pagina, tamano)` | Una página de clientes con métricas y semáforo, en el orden elegido |
| `pipelineConteosClientes(filtros)` | Cuántos clientes hay de cada color con la búsqueda actual |
| `pipelineResumenCliente(clave, tienda)` | Métricas de un cliente en una tienda |
| `pipelineClientesEnRojo(claves, tiendas)` | Cuáles de esos clientes están en rojo (cargas masivas) |
| `pipelinePedidosCliente(clave, tienda, limite)` | Pedidos de un cliente en una tienda, anulados incluidos |
| `pipelineBloqueos(claves, tiendas)` | Último evento de bloqueo por cliente y tienda |
| `pipelineBloqueadosDeTiendas(tiendas, tienda)` | Los que siguen bloqueados en esas tiendas |
| `pipelineHistorialBloqueos(clave, tienda, limite)` | Eventos de bloqueo de un cliente en una tienda |
| `pipelineUltimoIdBloqueo()` | El mayor `Id` de `Bloqueocliente` |

Cómo se arma la lista:

1. **Tiendas:** con «Todas» no se filtra; con una tienda elegida, solo esa; si no, `Tienda $in` las del usuario. Sin tiendas no pasa nada.
2. **Campos mínimos** y estado en minúsculas; teléfono y documento como entero (`$convert` a `long`), sin el 57 y con el largo mínimo.
3. **Clave** del cliente y fuera los anulados.
4. **«Bloqueados»** (si se pidió): solo los pedidos de clientes bloqueados en esa misma tienda.
5. **Agrupar** por clave y tienda: total, entregados, devueltos, último pedido, `Idtienda` y los datos del pedido más reciente (nombre, ciudad, teléfono y documento).
6. **Métricas** y semáforo con las reglas de arriba.
7. **Búsqueda:** con 6 dígitos o más (y solo dígitos y separadores) busca en teléfono y documento; si no, en el nombre sin tildes (`regexSinTildes`).
8. **«Mostrar solo»** y fecha del último pedido: en camino `> 0`, devueltos `> 0`, total `≥ 2` y `ultimoPedido` entre las fechas (el día «hasta» entra completo).
9. **Color, orden y página** (`$skip` / `$limit`).

Producción corre sobre **Amazon DocumentDB**: solo se usan `$match`, `$project`, `$addFields`, `$group`, `$sort`, `$skip`, `$limit`, `$cond`, `$convert`, `$substrCP`, `$split`, `$arrayElemAt` y operadores básicos. No se usa `$facet`, `$round`, `$lookup`, `$regexFindAll`, `$regexMatch`, `$reduce`, `$let`, `$switch`, `$trim` ni `$replaceRoot`; una prueba lo revisa.

---

## Repositorio

`ClientesTiendaRepository` (`providedIn: 'root'`) es el único punto que habla con el backend.

| Método | Qué hace |
| --- | --- |
| `tiendasDelUsuario()` / `rolesDelUsuario()` / `usuarioActual()` | Tiendas, roles y correo de la sesión |
| `tiendasActivas()` | Tiendas activas con su `Ecosistema` (caché de 5 minutos) |
| `listar(filtros, pagina, tamano)` | Página y cantidades por color en paralelo, más el estado de bloqueo de cada cliente |
| `pedidosDe(clave, tienda)` | Historial de pedidos (hasta 100, `LIMITE_HISTORIAL`) |
| `historialBloqueos(clave, tienda)` | Eventos de bloqueo (hasta 50, `LIMITE_EVENTOS`) |
| `registrar(cliente, accion, motivo)` | Agrega un evento a `Bloqueocliente` con el siguiente `Id` |
| `resumenDestinatario(clave, tienda)` | Bloqueo y métricas de un destinatario (1 a 1); espera hasta 8 s (`ESPERA_AVISO_MS`) |
| `bloqueosDe(claves, tiendas)` | Estado de bloqueo de varios clientes |
| `revisarCarga(destinatarios)` | Bloqueados y clientes en rojo de una carga masiva, en tandas de 100 (`TANDA`) |

---

## Historial de cambios

| Fecha | Autor | Cambio |
|---|---|---|
| 2026-12-15 | Yadilton Torres | Creación del módulo: cliente por teléfono, métricas sobre pedidos terminados, semáforo y consultas para DocumentDB. |
| 2026-12-16 | Yadilton Torres | Bloqueos en `Bloqueocliente` con `Id` propio, `puedeBloquearEn`, «Mostrar solo», fecha del último pedido y filtro de bloqueados. |
| 2026-12-17 | Yadilton Torres | Clave y nombre desde las filas de carga masiva, para los avisos al crear guías. |

---

## Observaciones

- Tests: `clientes-tienda.spec.ts` (29 pruebas) y `clientes-tienda.pipeline.spec.ts` (25 pruebas).
- El pipeline viaja en la URL de la consulta: por eso las cargas masivas se revisan en tandas.
