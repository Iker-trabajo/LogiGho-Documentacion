# Clientes de la tienda (spec 056)

Historia 056. Spec en `specs/056_clientes_api/spec.md` del repo raíz. Fecha: 2026-12-18. Esta página es para el equipo.

!!! info "Estado (2026-12-18)"
    Construido en ramas, **sin desplegar**. El refresco nocturno nace **apagado** (`clientes_refresco_habilitado = false`): encenderlo lo decide Iker. Las 8 rutas `/v1/clientes*` están en `ApiLambdaGuias/Endpoints/ClientesEndpoints.cs` (contrato exacto de los campos: `Logigho.Guias.Aplicacion/ClientesTienda/VistasCliente.cs`). Las aplicaciones de integración reciben el mismo 404 que una ruta inexistente.

## Para qué sirve

Una tienda con Logi Connect consulta por API los clientes que les han comprado a sus tiendas: estadísticas de entrega y devolución, semáforo, búsqueda por nombre, teléfono o documento, historial de pedidos y bloqueo. Con eso decide a quién despachar sin entrar al sitio. **(Iker, 2026-12-18)**

Además, un cliente bloqueado (por API o desde el sitio «Mis clientes») no recibe guía: `POST /v1/guias`, `/v1/pedidos` y cada guía de `/v1/lotes` responden `422 DESTINATARIO_BLOQUEADO`.

Solo cuentan las tiendas de aplicaciones activas de cuentas dueñas (sin `IntegracionId`). Las aplicaciones de una integración no ven `/v1/clientes`.

## Arquitectura

Modelo de lectura precalculado, recalculado **una vez cada noche**. No hay tiempo real: la respuesta trae `actualizadoEn` y los datos tienen hasta 24 h. El bloqueo sí es inmediato. Si algún día hace falta tiempo real, se pasa a eventos (Change Streams) sin cambiar el contrato.

### Por qué no se consulta `PedidosInter` en vivo

Mediciones de prod, solo lectura (2026-12-18, **observado** en la spec):

| Medición | Resultado |
|---|---|
| `PedidosInter` | 1.035.957 documentos |
| Pipeline del front «Mis clientes», tienda más grande (84 k pedidos, 76 k clientes) | 8,6 s la página + 5,7 s los conteos, en cada carga |
| Misma tienda por `{Idtienda,_id}` completa / ventana de 60 días | 3 s / 0,7 s |
| Pedidos que cierran (entrega o devolución) en ≤ 30 d / ≤ 60 d | 99,2 % / 99,86 % |
| Tiendas de aplicaciones dueñas activas | 400 tiendas, 970 mil pedidos (94 % de la colección) |

Por eso: un **histórico congelado** (lo anterior a la ventana) más una **ventana de 60 días** (`CLIENTES_VENTANA_DIAS`). Un pedido casi nunca cambia de estado pasados 60 días, así que el histórico solo se suma una vez.

### Cómo se calcula

- **Todo el cálculo es en C#** con las reglas del dominio. La base solo hace un recorrido de índice (`find` por rango `{Idtienda,_id}`, proyección mínima, lotes de 5.000, `secondaryPreferred`). No hay agregaciones: DocumentDB no queda limitado por operadores.
- **Cálculo completo** para una tienda nueva (sin `CorteHistorico` en su resumen) y **los domingos** (reconciliación). **Noche normal:** suma al histórico solo el tramo de días que sale de la ventana y recalcula la ventana.
- **Idempotencia por corte.** Cada documento guarda su `CorteHistorico`. El tramo se suma solo a los documentos cuyo corte es el anterior, y en la misma escritura pasan al nuevo. Si una corrida muere a la mitad, la siguiente no suma dos veces.
- **Clientes que salen de la ventana:** se recalculan las claves vistas en la ventana más los clientes de la tienda con `EstadisticasRecientes.Total > 0`; a los que ya no tienen pedidos recientes se les deja la ventana en cero.
- **Escrituras:** `bulkWrite` desordenado de 1.000, **solo** de los clientes cuya `Huella` cambió, con pausa entre lotes (`CLIENTES_PAUSA_LOTE_MS`). En el cálculo completo borra los clientes que ya no existen.
- **Autoinvocación hasta terminar.** Con un presupuesto de tiempo (`CLIENTES_PRESUPUESTO_SEGUNDOS`, acotado a lo que le queda a la Lambda menos 60 s) guarda un cursor en `ApiClientesTiendaProceso` y se vuelve a invocar a sí misma con `{"encadenamiento": n}`, hasta `CLIENTES_MAX_ENCADENAMIENTOS` veces. La primera corrida (970 mil pedidos) termina la misma noche; solo entonces cada tienda pasa a `LISTO`.
- **Código postal DANE:** `PedidosInter` no guarda DANE. La noche traduce `Ciudad` y `Departamento` con `LogighoDB.Ciudades` (cargada una vez por corrida). Sin coincidencia, `codigoDane` es `null`.

### Flujo nocturno

```mermaid
flowchart LR
  EB[EventBridge<br/>02:00 Bogota] --> F[ApiLambdaGuiasClientes<br/>RefrescarClientes]
  F -->|find por rango, solo lectura| PI[(PedidosInter)]
  F -->|ultimo evento, solo lectura| BC[(Bloqueocliente)]
  F -->|bulkWrite solo si cambio la huella| CT[(ApiClientesTienda)]
  F --> RS[(ApiClientesTiendaResumen)]
  F <-->|cursor| PR[(ApiClientesTiendaProceso)]
  F -.->|sin tiempo: se reinvoca| F
```

### Flujo de una consulta

```mermaid
flowchart LR
  C[Integrador<br/>GET /v1/clientes] --> A[ApiLambdaGuias]
  A -->|por IdTienda, indice con el orden| CT[(ApiClientesTienda)]
  A -->|conteos sin filtro| RS[(ApiClientesTiendaResumen<br/>cache 60 s)]
  A -->|bloqueado en vivo, max 100 claves| BC[(Bloqueocliente)]
```

Toda lectura empieza por `IdTienda` en un índice que ya trae el orden pedido. Nunca hay `$group` sobre `PedidosInter`: el único acceso a esa colección es el historial de un cliente (`/pedidos`), por índice `Telefono` o `Identificacion(Opcional)` más `Idtienda`.

### Dónde vive

| Pieza | Ubicación |
|---|---|
| Reglas | `Logigho.Guias.Dominio/ClientesTienda/` (`IdentidadCliente`, `NormalizacionCliente`, `ClasificadorEstado`, `SemaforoCliente`, `CalculoClientesTienda`, `HuellaCliente`, `IdClienteTienda`) |
| Proceso nocturno | `Logigho.Guias.Aplicacion/ClientesTienda/RefrescarClientes.cs` y `OpcionesClientes.cs` |
| Acceso a Mongo, autoinvocación, llave | `Logigho.Guias.Infraestructura/ClientesTienda/` |
| Handler | `ApiLambdaGuiasWorker::ApiLambdaGuiasWorker.Function::RefrescarClientes` (mismo paquete del worker, función `ApiLambdaGuiasClientes`) |
| Puerta de lectura y bloqueo | `ApiLambdaGuias`, rutas `/v1/clientes*` |

Las reglas se prueban con los mismos casos de `clientes-tienda.spec.ts` del front (paridad).

## Colecciones e índices

Todas en `LogighoDB`. Los índices están en `MigradorIndices` y los crea `MigrarIndices`. **(observado: `Logigho.Guias.Infraestructura/Persistencia/MigradorIndices.cs`)**

### `ApiClientesTienda` (un documento por cliente por tienda)

| Campo | Detalle |
|---|---|
| `_id` | `cli_` + base64url de HMAC-SHA256(llave, `IdTienda\|TIPO\|numero`), 22 caracteres: el `clienteId` opaco |
| `IdTienda`, `Tienda` | Tienda (el nombre solo se muestra; todo se filtra por `IdTienda`) |
| `TipoIdentificacion` | `TELEFONO` o `DOCUMENTO` |
| `Telefono`, `Documento` | Teléfono de 10 dígitos sin espacios; documento |
| `Nombre`, `NombreBusqueda` | Nombre del pedido más reciente; palabras en minúsculas y sin tildes |
| `CiudadUltimoPedido` | `{ Nombre, Departamento, CodigoDane }` |
| `EstadisticasHistoricas`, `EstadisticasRecientes` | `{ Total, Entregados, Devueltos, EnCamino, UltimoPedido }` |
| `Estadisticas` | Suma de las dos más `Terminados`, `PorcentajeEntregado`, `PorcentajeDevuelto` (1 decimal) |
| `Semaforo`, `Riesgo` | `CONVENIENTE` / `CON_CUIDADO` / `RIESGO_ALTO` / `SIN_HISTORIAL`; `Riesgo` 3, 2, 1, 0 para ordenar |
| `UltimoPedido`, `Bloqueado` | Fecha `yyyy-MM-dd`; bandera |
| `Huella`, `CorteHistorico`, `ActualizadoEn` | Hash de lo calculado; hasta dónde va sumado el histórico; UTC |

Índices (todos de orden terminan en `_id` para que la paginación sea estable):

| Índice | Campos |
|---|---|
| `ix_ApiClientesTienda_Tienda_UltimoPedido` | `IdTienda`, `UltimoPedido` desc, `_id` |
| `ix_ApiClientesTienda_Tienda_Pedidos` | `IdTienda`, `Estadisticas.Total` desc, `UltimoPedido` desc, `_id` |
| `ix_ApiClientesTienda_Tienda_Riesgo` | `IdTienda`, `Riesgo` desc, `Estadisticas.PorcentajeDevuelto` desc, `_id` |
| `ix_ApiClientesTienda_Tienda_Telefono` | `IdTienda`, `Telefono` |
| `ix_ApiClientesTienda_Tienda_Documento` | `IdTienda`, `Documento` |
| `ix_ApiClientesTienda_Tienda_NombreBusqueda` | `IdTienda`, `NombreBusqueda` (multiclave) |
| `ix_ApiClientesTienda_Tienda_Recientes` | `IdTienda`, `EstadisticasRecientes.Total` |

La búsqueda por nombre usa cada palabra como prefijo (`^lizc`); con varias, deben estar todas. **Hipótesis:** DocumentDB usa el índice multiclave para el prefijo; se confirma con `explain` al crear el índice. Si no, la búsqueda recorre solo los clientes de esa tienda.

### `ApiClientesTiendaResumen`

Un documento por tienda, `_id` = `IdTienda`: `Estado` (`PREPARANDO` o `LISTO`), `Conteos` por semáforo, `TotalClientes`, `CorteHistorico`, `UltimoCalculoCompleto`, `ActualizadoEn`. Sin índices extra. De aquí salen `totalRegistros` sin filtros y el resumen.

### `ApiClientesTiendaProceso`

Un solo documento (`_id` = `refresco`): `Inicio`, `Corte`, `Terminada`, `Pendientes` (tiendas que faltan) y `ActualizadoEn`. Es el cursor de la corrida en curso.

### `Bloqueocliente` (colección del sitio, misma forma)

`{ Id, Telefono | Identificacion, NombreCliente, Tienda, Idtienda, Accion: "Bloqueado" | "Desbloqueado", Motivo, Usuario, Fecha }`. El registro solo recibe eventos nuevos y manda el más reciente. Desde la API: `Usuario = "api:<ClienteId>"` y campo nuevo `Origen: "API"` (el sitio no lo lee), de modo que un bloqueo hecho por la API se ve en «Mis clientes».

Índices nuevos: `ix_Bloqueocliente_Tienda_Telefono_Fecha`, `ix_Bloqueocliente_Tienda_Identificacion_Fecha` y `ix_Bloqueocliente_Id` (`Id` desc, **sin** único: decisión P3).

!!! warning "Producción"
    `Bloqueocliente` no existe en prod (nadie ha bloqueado). Se crea con `MigrarIndices` con `incluirAjenos`, en horario valle. Los índices de prod los crea Iker. Prod es DocumentDB y PreProd es Atlas: no confiar en PreProd para operadores ni índices.

## Reglas de negocio

Copia fiel del front (`core/domain/clientes-tienda.ts`).

- **Identidad (RN-02).** El cliente es su teléfono normalizado: 10 dígitos, sin símbolos, sin indicativo 57, si trae dos números el primero, mínimo 7 dígitos. Sin teléfono, su documento (mínimo 5 dígitos, no 0). Sin ninguno no hay cliente. Un cliente es **por tienda**.
- **Clases de estado (RN-03 / RN-10).** Entregado: `digitalizada`, `archivada`, `entregada`, `pagada`, `pagado`, `disposición final`. Anulado (no cuenta): `cancelado`, `cancelada`, `error por saldo`, `anulada`, `preanulado`. Devuelto: empieza por `devoluci`. El resto, en camino.
- **Semáforo (RN-04 / RN-05)** sobre los terminados (entregados + devueltos), con enteros:

| Condición | Semáforo |
|---|---|
| Terminados < 5 | `SIN_HISTORIAL` |
| Devueltos × 100 < 10 × terminados | `CONVENIENTE` |
| Devueltos × 100 ≤ 25 × terminados | `CON_CUIDADO` |
| Otro caso | `RIESGO_ALTO` |

- **Riesgo:** `RIESGO_ALTO` 3, `CON_CUIDADO` 2, `CONVENIENTE` 1, `SIN_HISTORIAL` 0.
- **Bloqueo (RN-06 / RN-09).** Por tienda; manda el evento más reciente. Desde la API: el motivo se recorta (`Trim`); al bloquear es obligatorio (1 a 200); al desbloquear, vacío = «Desbloqueado por API».
- **Efecto (RN-07 / RN-08).** Un bloqueado no recibe guía (422). Un `RIESGO_ALTO` solo avisa: `accion: AVISAR` en la consulta (si además está bloqueado, `BLOQUEAR`).

## Endpoints

Todos en `ApiLambdaGuias`. La lista y el historial de pedidos usan el sobre de `/v1/pedidos` y `/v1/productos` (PascalCase, ver «Forma de las respuestas»); el resto responde el objeto directo, todo en camelCase. **Sin scope nuevo:** leer con `guias:leer`, bloquear con `guias:crear`. **(observado: `rutas.tf`)**

| Ruta | Scope | Descripción |
|---|---|---|
| `GET /v1/clientes` | `guias:leer` | Lista paginada (`idTienda`, `buscar`, `semaforo`, «mostrar solo», fechas, `orden`, `page`, `pageSize` hasta 100) |
| `GET /v1/clientes/resumen` | `guias:leer` | Conteos por semáforo |
| `POST /v1/clientes/consulta` | `guias:leer` | Busca por teléfono o documento (1 a 100 entre ambos) y sugiere acción: `BLOQUEAR` si está bloqueado, `AVISAR` si el semáforo es `RIESGO_ALTO`, `PERMITIR` en los demás casos. Responde `estadoDatos` y un resultado por valor |
| `GET /v1/clientes/{clienteId}` | `guias:leer` | Detalle con estadísticas histórica y reciente y el bloqueo |
| `GET /v1/clientes/{clienteId}/pedidos` | `guias:leer` | Historial de pedidos (consulta puntual a `PedidosInter`, `maxTimeMS` 5 s) |
| `GET /v1/clientes/{clienteId}/bloqueos` | `guias:leer` | Historial de bloqueos (máx. 50; no expone el correo de quien bloqueó) |
| `POST /v1/clientes/{clienteId}/bloqueo` | `guias:crear` | Bloquear. Cuerpo obligatorio con `motivo` de 1 a 200 caracteres. Repetir sobre un bloqueado responde 200 sin evento nuevo |
| `DELETE /v1/clientes/{clienteId}/bloqueo` | `guias:crear` | Desbloquear. El cuerpo `{ "motivo" }` es **opcional**: sin cuerpo, vacío o sin `motivo`, el motivo queda «Desbloqueado por API» (si viene, 1 a 200 caracteres). Repetir sobre un no bloqueado responde 200 sin evento nuevo |

**Consulta por teléfono:** va en el cuerpo de `POST /consulta`, nunca en la URL (las URL quedan en los logs). En `GET /v1/clientes`, `buscar` (3 a 100 caracteres) que sea numérico con **6 o más dígitos** (se admiten espacios, `+`, `-` y paréntesis) busca ese teléfono o documento; si no, busca por las palabras del nombre (prefijo de cada palabra, deben estar todas). Por teléfono se recomienda `POST /consulta`.

**`idTienda`:** en la lista y el resumen es opcional si la aplicación tiene hasta `CLIENTES_MAX_TIENDAS_SIN_FILTRO` tiendas (5); con más es obligatorio (`400 VALIDACION`). `POST /consulta` **no tiene ese tope**: sin `idTienda` busca en todas las tiendas de la aplicación (por índice de tienda y número), y con muchas tiendas puede responder `503 CONSULTA_DEMORADA`.

**`pageSize`:** por defecto 20; un valor mayor que 100 se recorta a 100 (no es error). `page` y `pageSize` inválidos responden `400` con el `campo`.

**Datos todavía sin calcular:** lista vacía con `EstadoDatos: "PREPARANDO"` y `ActualizadoEn: null`. Calculada: `LISTO`. Con varias tiendas, `PREPARANDO` si falta alguna (solo se consultan las ya calculadas) y `ActualizadoEn` es la fecha más antigua. `POST /consulta` también informa `estadoDatos` (`LISTO` solo si todas las tiendas buscadas están calculadas).

**Bloqueo en vivo vs. filtro.** El campo `bloqueado` de cada ítem (lista, consulta y detalle) se sobrepone en vivo con `Bloqueocliente`. En cambio el filtro `bloqueado=true` de `GET /v1/clientes` usa el campo `Bloqueado` guardado en el modelo: un bloqueo hecho por API lo deja al instante (`MarcarBloqueadoAsync`), pero uno hecho en el sitio entra al filtro con el cálculo de la noche.

**Tiempos:** las lecturas de la API se cortan a 20 s como máximo (`CLIENTES_MAXTIME_SEGUNDOS`, tope 20) y el historial de pedidos a 5 s; al cortarse responden `503 CONSULTA_DEMORADA` con `Retry-After: 5`.

### Forma de las respuestas

Nombres exactos (**observado:** `VistasCliente.cs` y `ClientesEndpoints.cs`). La lista y el historial de pedidos van en el sobre PascalCase (con `Mensaje: null` visible); lo demás es camelCase y se serializa sin omitir nulos.

| Ruta | Forma |
|---|---|
| `GET /v1/clientes` | `{ Error, Mensaje, NumeroPaginas, TotalRegistros, EstadoDatos, ActualizadoEn, Resultado: [cliente] }` |
| `GET /v1/clientes/resumen` | `{ estadoDatos, totalClientes, porSemaforo: { CONVENIENTE, CON_CUIDADO, RIESGO_ALTO, SIN_HISTORIAL }, actualizadoEn }` |
| `POST /v1/clientes/consulta` | `{ estadoDatos, resultados: [{ valor, encontrado, clientes: [cliente + accion] }] }` |
| `GET /v1/clientes/{clienteId}` | `cliente` + `estadisticasHistoricas`, `estadisticasRecientes` (`{ total, entregados, devueltos, enCamino, ultimoPedido }`) y `bloqueo` |
| `GET /v1/clientes/{clienteId}/pedidos` | `{ Error, Mensaje, NumeroPaginas, TotalRegistros, Resultado: [pedido] }` |
| `GET /v1/clientes/{clienteId}/bloqueos` | Un **arreglo** (sin sobre) de `{ accion: "BLOQUEADO" \| "DESBLOQUEADO", motivo, fecha, origen }`, el más reciente primero, hasta 50 |
| `POST` y `DELETE /v1/clientes/{clienteId}/bloqueo` | `{ clienteId, bloqueo: { bloqueado, motivo, fecha, origen } }` |

- **`cliente`:** `{ clienteId, nombre, tipoIdentificacion, telefono, documento, ciudadUltimoPedido: { nombre, departamento, codigoDane }, tienda: { idTienda, nombre }, estadisticas: { total, entregados, devueltos, enCamino, terminados, porcentajeEntregado, porcentajeDevuelto }, semaforo, bloqueado, ultimoPedido }`. `telefono` o `documento` va en `null` según `tipoIdentificacion`; `ultimoPedido` es `""` si no tiene.
- **`pedido`:** `{ numeroGuia, estado, fecha, transportadora, ciudad, departamento, direccion, idOrden, formaPago, contraPago, producto, unidades, valor }`.
- **`bloqueo`** es el **último evento** de bloqueo: `bloqueado` dice si hoy está bloqueado; `motivo`, `fecha` y `origen` (`PORTAL` o `API`) son los de ese último evento, también cuando fue un desbloqueo (entonces `bloqueado: false` con los datos del desbloqueo). Sin ningún evento: `{ bloqueado: false, motivo: null, fecha: null, origen: null }`. Repetir la misma acción responde 200 con el bloqueo vigente y **no** escribe evento nuevo.
- **`accion`** (solo en la consulta): `BLOQUEAR` si el cliente está bloqueado, `AVISAR` si su semáforo es `RIESGO_ALTO`, `PERMITIR` en los demás casos. El bloqueo manda sobre el semáforo.

### Errores

| Código | Cuándo |
|---|---|
| `400 VALIDACION` | Valor inválido (con `campo`): parámetro de la lista, cuerpo de `POST /consulta` (sin valores, más de 100, JSON inválido) o `motivo` al bloquear (falta, no es texto o pasa de 200); falta `idTienda` en la lista o el resumen con más de 5 tiendas. En `DELETE .../bloqueo` solo falla si el cuerpo viene y es inválido |
| `403 TIENDA_NO_PERMITIDA` | La tienda no es de la aplicación |
| `404 CLIENTE_NO_ENCONTRADO` | El cliente no existe, el `clienteId` está mal formado **o es de otra tienda** (misma respuesta, para no revelar nada) |
| `404` (ruta inexistente) | Una aplicación de integración en cualquier `/v1/clientes*` |
| `503 CONSULTA_DEMORADA` | La base cortó la lectura por tiempo (lista, resumen, consulta, detalle, pedidos y bloqueos). Trae `Retry-After: 5` |
| `422 DESTINATARIO_BLOQUEADO` | Crear guía, pedido o guía de un lote para un destinatario bloqueado en esa tienda. Detalle: «Este cliente está bloqueado en tu tienda; desbloquéalo para despacharle.» (sin datos personales) |

La regla `DESTINATARIO_BLOQUEADO` corre en `CrearGuia` (núcleo común de guías, pedidos y lotes), después de preparar la guía y **antes** de registrar la solicitud y reservar cupo: no se registra solicitud ni se toca el cupo. En `/v1/lotes` falla esa guía sin tumbar el lote. Un reintento con la misma `Idempotency-Key` de una solicitud ya registrada devuelve lo guardado. Se apaga sin desplegar con `CLIENTES_BLOQUEO_EN_GUIAS_ACTIVO=false`. La consulta de bloqueo se corta a 3 s; si falla o tarda, la guía sigue (fail-open). Interruptor `CLIENTES_BLOQUEO_EN_GUIAS_ACTIVO` (en `OPC_API` del CD): el CD solo AGREGA variables que la función no tiene, así que ponerla en `false` antes del primer despliegue la deja apagada; cambiarla después es un cambio de configuración aparte.

!!! note "Por qué no `CLIENTE_BLOQUEADO`"
    `CLIENTE_BLOQUEADO` (403) ya significa que la **cuenta** de la aplicación está bloqueada o suspendida en LogiGho (`AutorizarLlamada`). Para el destinatario bloqueado en la tienda se usa un código propio, `DESTINATARIO_BLOQUEADO` (422), para que una integración nunca confunda los dos.

## Variables de entorno

Solo nombres y valores por defecto. Terraform pone las de la función `ApiLambdaGuiasClientes` (`variables_clientes`) y las de la API. **(observado: `modules/guias-api/main.tf` y `OpcionesClientes.cs`)**

| Variable | Dónde | Por defecto |
|---|---|---|
| `CLIENTES_REFRESCO_ACTIVO` | Clientes | `true` (solo un `false` explícito la apaga: la Lambda no hace nada) |
| `CLIENTES_VENTANA_DIAS` | Clientes | 60 |
| `CLIENTES_PRESUPUESTO_SEGUNDOS` | Clientes | Terraform: timeout (900) menos 60; en código, 600 |
| `CLIENTES_MAXTIME_SEGUNDOS` | Clientes | 60 en Terraform (30 en código) |
| `CLIENTES_MAX_ENCADENAMIENTOS` | Clientes | 30 |
| `CLIENTES_PAUSA_LOTE_MS` | Clientes | 50 en Terraform (25 en código) |
| `CLIENTES_MAX_TIENDAS_SIN_FILTRO` | API | 5 |
| `CLIENTES_BLOQUEO_EN_GUIAS_ACTIVO` | API | `true` |
| `CLIENTES_LLAVE_ID_SECRETO` | Clientes y API | Llave HMAC de los `clienteId`, cifrada con AES256. **La pone el CD** desde el variable group; Terraform no la lleva y nunca va en git. Llave distinta por entorno |

!!! warning "No rotar la llave sin avisar"
    Rotar la llave HMAC cambia todos los `clienteId`. Los integradores los guardan.

## Operación

### Terraform

Función `ApiLambdaGuiasClientes` (900 s, mismo paquete del worker; en prod concurrencia reservada 1 para que nunca se solapen dos refrescos) y permiso para invocarse a sí misma. Regla `ApiGuias-<entorno>-RefrescarClientes-nocturno` con `clientes_refresco_cron`, por defecto `cron(0 7 * * ? *)` (07:00 UTC = 02:00 de Bogotá). Rutas `/v1/clientes*` en `rutas.tf`.

### Encender el refresco

1. Terraform crea todo con la regla **deshabilitada**.
2. Poner `CLIENTES_LLAVE_ID_SECRETO` en el variable group del entorno y desplegar con el CD.
3. Crear los índices (`MigrarIndices` con `incluirAjenos` para `Bloqueocliente`, en valle).
4. En `terraform.tfvars`: `clientes_refresco_habilitado = true`, `plan -out` y `apply`. La regla pasa a `ENABLED` y se crea la alarma.
5. La primera noche calcula todo y encadena invocaciones hasta terminar. Antes de abrirlo a todos, medir con `explain` y tiempos reales (CA3 y CA4 de la spec son hipótesis hasta entonces).

Subir la frecuencia (por ejemplo cada hora) es solo cambiar `clientes_refresco_cron`.

### Qué mirar en los logs

CloudWatch Logs de `ApiLambdaGuiasClientes`:

- `[RESULT] RefrescarClientes tiendas=… fallidas=… clientesEscritos=… clientesBorrados=… modo=… pendientes=… terminado=… seg=…`. `terminado=true` cierra la noche; `pendientes` > 0 con `terminado=false` es una invocación intermedia.
- `[ERROR] RefrescarClientes idTienda=… falló tipo=…`: una tienda falló y el resto sigue.
- `[WARN] RefrescarClientes llegó al tope de N encadenamientos sin terminar`: la siguiente corrida programada sigue donde quedó.
- `[RESULT] RefrescarClientes apagado (CLIENTES_REFRESCO_ACTIVO=false)`.

### Alarmas

**(observado: `alarmas.tf`)**

| Alarma | Cuándo salta |
|---|---|
| `ApiGuias-<entorno>-refresco-clientes-detenido` | El refresco no corrió en 26 horas. **Solo existe con la regla encendida** |

Los errores de la función los cubre la sección 1 de las alarmas. Los throttles NO llevan alarma: con concurrencia reservada 1 (prod), la autoinvocación ocurre mientras la corrida todavía ocupa su único cupo y Lambda reintenta ese evento, así que un throttle cada noche es normal. La falla real la detectan la alarma de errores y `clientes_detenido` (26 h sin terminar).

### Reversión

- Apagar el refresco: `CLIENTES_REFRESCO_ACTIVO=false` o regla deshabilitada (`clientes_refresco_habilitado = false`).
- Apagar la regla 422 de guías: `CLIENTES_BLOQUEO_EN_GUIAS_ACTIVO=false`. No requiere despliegue.
- Quitar las rutas en Terraform. Las colecciones nuevas se pueden borrar sin afectar a nadie; `Bloqueocliente` sigue sirviendo al sitio.

## Riesgos y pendientes

- Datos de hasta 24 h (se informa `actualizadoEn`).
- La regla 422 cambia el comportamiento de los integradores actuales: hoy un bloqueado recibe guía. Avisar antes.
- **M-634:** normalizar `Telefono` en `PedidosInter`. Hoy el campo mezcla `long` (61,8 %), texto de solo dígitos (37,6 %) y texto con formato (0,46 % del total, 4.795 históricos). Los creadores siguen escribiendo texto, así que migrar todo a `long` no se sostiene sin normalizar primero los creadores. Los de formato pueden no salir en el historial aunque cuenten en las estadísticas.
- **M-635:** migrar el front «Mis clientes» a este modelo (spec aparte).
- Nombre de tienda distinto entre el perfil y `PedidosInter`: al escribir en `Bloqueocliente` se usa el que tienen los pedidos de esa tienda, para que el sitio lo encuentre.
- `Id` de `Bloqueocliente` (máximo + 1) puede chocar con el sitio en el mismo segundo; sin índice único no hay reintento (P3).
- Fuera de alcance: tiempo real, acceso de integraciones, herramientas MCP y webhooks de clientes, riesgo cruzado entre tiendas de distintos dueños.

## Fuentes

- `specs/056_clientes_api/spec.md` y `tasks.md` (repo raíz).
- `DOTNET_API_PUBLICA`: carpetas `ClientesTienda` de Dominio, Aplicación e Infraestructura; `ApiLambdaGuiasWorker/Function.cs`; `MigradorIndices.cs`.
- `Terraform_Infraestructura_Logigho`, `modules/guias-api` (`main.tf`, `rutas.tf`, `alarmas.tf`, `variables.tf`).
