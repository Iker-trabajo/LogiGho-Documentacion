---

## Autor: Yadilton Torres

Fecha creacion: 2026-12-15  
Estado: desarrollo  
Tipo: vista

# Vista: Mis clientes

**Selector:** `app-mis-clientes` (clásica), `app-mis-clientes-aurora` y `app-mis-clientes-ambar`  
**Ubicación:** `src/app/views/tienda/mis-clientes/`  
**Ruta:** `/app/tienda/mis-clientes` (menú **Mi Tienda → Mis clientes**)  
**Acceso:** módulo de la colección `Modulo` con los mismos roles que Pedidos; cada usuario ve solo los clientes de sus tiendas

---

## ¿Qué hace?

Muestra a las personas que les han comprado a las tiendas del usuario y cómo les ha ido con sus entregas. Los clientes **no se guardan en ninguna colección**: salen de los pedidos de `PedidosInter`, agrupados por el servidor, y cada uno se reconoce por su **teléfono** (o por su documento si el pedido no trae teléfono).

Por cada cliente se ve cuántos pedidos tiene, cuántos recibió, cuántos devolvió y cuántos van en camino, con un **semáforo de confianza**. Desde el detalle, un usuario de la tienda puede **bloquear** al cliente: mientras esté bloqueado, esa tienda no puede generarle guías nuevas (ver [Avisos al crear guías](../../../core/aviso-clientes.md)).

| Colección | Qué aporta |
| --- | --- |
| `PedidosInter` | Los pedidos: estado, teléfono, documento, nombre, ciudad, fecha y datos de la guía |
| `Bloqueocliente` | El registro de bloqueos y desbloqueos por tienda (ver [Campos de Bloqueocliente](bloqueocliente-campos.md)) |
| `Tienda` | Tiendas activas y su `Ecosistema`, para la lista de tiendas y el filtro por ecosistema |

Las reglas (quién es un cliente, cómo se cuentan los pedidos, el semáforo y quién puede bloquear) están en [Clientes de la tienda](../../../core/clientes-tienda.md).

---

## Archivos

```
tienda/mis-clientes/
  mis-clientes.component.ts / .html / .spec.ts
  components/resumen-entregas/resumen-entregas.component.ts / .html / .scss / .spec.ts
  experiencias/aurora/mis-clientes-aurora.component.ts / .html / .scss
  experiencias/ambar/mis-clientes-ambar.component.ts / .html / .scss
  models/mis-clientes.models.ts (+ .spec.ts)
  styles/mis-clientes.scss, mis-clientes.mobile.scss

core/domain/clientes-tienda.ts (+ .spec.ts)
core/application/services/clientes-tienda/
  clientes-tienda.pipeline.ts (+ .spec.ts)
  clientes-tienda.repository.ts
  aviso-clientes.service.ts (+ .spec.ts)
```

| Archivo | Responsabilidad |
| --- | --- |
| `mis-clientes.component.ts` / `.html` | Pantalla clásica y toda la lógica: filtros, lista, paginación, detalle, bloqueo, foco y teclado |
| `experiencias/aurora/` | Experiencia «aurora». **Solo pinta**: hereda de `MisClientesComponent` y cada control llama al mismo manejador |
| `experiencias/ambar/` | Experiencia «ámbar». **Solo pinta**, igual que aurora |
| `components/resumen-entregas/` | `app-resumen-entregas`: bloque **«Cómo le ha ido»** que usan las tres experiencias |
| `models/mis-clientes.models.ts` | Constantes y ayudas de pantalla: `TAMANO_PAGINA`, `MAX_MOTIVO`, `SEMAFOROS`, `ORDENES`, fechas, iniciales, ecosistemas, `repartoPorcentual` y el termómetro |
| `styles/mis-clientes.scss` / `.mobile.scss` | Estilos de la clásica: PC y, aparte, tablet y celular |
| `core/domain/clientes-tienda.ts` | Reglas puras del cliente, las métricas, el semáforo y el bloqueo |
| `clientes-tienda.pipeline.ts` | Consultas de Mongo (agregaciones) que repiten esas reglas en el servidor |
| `clientes-tienda.repository.ts` | Único punto que habla con el backend: lista, detalle, bloqueos y revisión de cargas |
| `aviso-clientes.service.ts` | Aviso de cliente bloqueado o en rojo en las pantallas que crean guías |

La ruta usa `VistaHostComponent` con las tres versiones (`clasica`, `aurora` y `ambar`), como las demás vistas con experiencias (ver [Experiencias](../../../experiencias/index.md)).

Componentes compartidos que usa: [Lista de opciones](../../../components/lista-opciones.md) (con buscador desde 8 opciones), [Filtro de fechas](../../../components/filtro-fechas.md) y la directiva `appPanelRedimensionable` (panel lateral que se agranda arrastrando el borde).

### Pruebas (89)

| Archivo | Qué prueba |
| --- | --- |
| `core/domain/clientes-tienda.spec.ts` (29) | Teléfono y documento en todos sus formatos, clave del cliente, estados, métricas, semáforo en los bordes, bloqueo por eventos, `puedeBloquearEn` y fila de carga masiva |
| `clientes-tienda.pipeline.spec.ts` (25) | Filtro de tiendas, búsqueda, «Mostrar solo», fechas, bloqueados, siguiente `Id` y que solo se usen operadores que DocumentDB tiene |
| `aviso-clientes.service.spec.ts` (9) | Desbloquear, seguir sin los bloqueados, cancelar, quien no puede desbloquear, 1 a 1, clientes en rojo y consulta fallida |
| `mis-clientes.component.spec.ts` (18) | Lista, semáforo, filtros, respuestas viejas, error con reintentar, ecosistema, «Cómo le ha ido», historial con «Ver más», bloquear con y sin motivo, quién puede hacerlo, Escape y la ficha de aurora con sus pestañas |
| `models/mis-clientes.models.spec.ts` (5) | Reparto que siempre suma 100 y posición en el termómetro |
| `resumen-entregas.component.spec.ts` (3) | % entregado y devuelto, cliente sin historial y barra de avance |

---

## Quién ve qué

- Cada usuario ve los clientes de las tiendas de `sessionStorage.tiendas_asignadas`. Sin tiendas, la lista queda vacía y no se consulta nada.
- Quien tiene **«Todas»** debe **elegir una tienda** antes de ver la lista: agrupar los pedidos de todas las tiendas a la vez sería demasiado pesado. La lista ofrece las tiendas activas de la plataforma.
- **Nombre y teléfono** se ven completos para todo el que ve al cliente.
- **Bloquear y desbloquear** solo lo puede hacer quien tiene esa tienda en su perfil, o quien tiene «Todas» **y** el rol `Desarrollador` (`puedeBloquearEn`). A los demás les sale *«Solo un usuario de esta tienda puede bloquearlo o desbloquearlo.»*

---

## Pantalla (clásica)

### Encabezado

- Título, subtítulo y, con la lista cargada, la cantidad de clientes (*«1 cliente»*, *«20 clientes»*).
- En la misma fila del título: **«Actualizado HH:mm»** y el botón para volver a cargar.
- A la derecha, siempre en el mismo lugar:
    - **Ecosistema:** solo si las tiendas del usuario están en dos ecosistemas o más (`Tienda.Ecosistema`). Incluye *«Sin ecosistema»* para las tiendas que no tienen uno. Al elegir un ecosistema, la lista de tiendas se limita a las suyas y, sin tienda elegida, se ven los clientes de todas ellas. Si el ecosistema tiene más de 40 tiendas (`MAX_TIENDAS_ECOSISTEMA`) hay que elegir una.
    - **Tienda:** *«Elige una tienda»* (con «Todas»), *«Todas mis tiendas»* o una tienda. Con muchas tiendas tiene buscador.

### Tarjetas del semáforo

Una tarjeta por color con la cantidad de clientes, su parte del total en % y qué significa. Tocar una tarjeta filtra la lista por ese color; tocarla otra vez quita el filtro.

| Color | Significa |
| --- | --- |
| Verde | Devuelve menos del 10 % de sus pedidos terminados |
| Amarillo | Devuelve del 10 % al 25 % |
| Rojo | Devuelve más del 25 % |
| Sin historial | Tiene menos de 5 pedidos terminados |

Los colores siempre van con ícono y texto, nunca solos.

### Barra, «Mostrar solo» y fechas

- **Buscador:** con 6 dígitos o más busca por teléfono o documento; si no, por nombre, sin importar tildes ni mayúsculas. Busca al dejar de escribir o con Enter.
- **Ordenar por:** más reciente (último pedido), mayor riesgo (rojo primero) o más pedidos.
- **Mostrar solo:** se pueden marcar varios y se suman a la búsqueda y al color.

| Opción | Muestra |
| --- | --- |
| Bloqueados | Clientes bloqueados en su tienda |
| En camino | Con algún pedido que todavía no termina |
| Con devoluciones | Con al menos una devolución |
| Recurrentes | Con 2 pedidos o más |

- **Último pedido:** [Filtro de fechas](../../../components/filtro-fechas.md) sobre la fecha del pedido más reciente del cliente.
- **Limpiar filtros** quita búsqueda, color, «Mostrar solo», fechas, ecosistema y tienda. Quien tiene «Todas» conserva la tienda, porque sin ella no hay lista.

### Lista

- 20 clientes por página (`TAMANO_PAGINA`). El servidor agrupa, cuenta y pagina: el navegador nunca recibe todos los pedidos.
- Columnas: cliente (iniciales en un círculo del color del semáforo, nombre, teléfono o documento, ciudad y etiqueta **Bloqueado**), tienda, pedidos (con los que van en camino y una barra mini del reparto), entregados y devueltos (con su %), semáforo, último pedido y **Ver detalle**.
- Paginación con 5 páginas alrededor de la actual.

### Detalle del cliente

Panel lateral sobre la página oscurecida, que se agranda arrastrando su borde (doble clic: ancho o normal). Esc lo cierra y el foco no sale del panel mientras está abierto. Arriba dice **«N de M»** y tiene **Cliente anterior / siguiente** para recorrer la página sin cerrarlo.

1. **Encabezado:** iniciales, nombre, último pedido y etiqueta **Bloqueado** si lo está.
2. **Cifras:** pedidos, entregados, devueltos y en camino.
3. **Contacto:** **Copiar teléfono**, **Escribir por WhatsApp** (celulares colombianos de 10 dígitos) y **Copiar documento**. Al copiar sale *«Copiado»*.
4. **Cómo le ha ido** (`app-resumen-entregas`):
    - con historial, el % entregado y el % devuelto de sus pedidos terminados y un **termómetro de devoluciones** con las zonas del semáforo y una marca donde está el cliente (la escala llega a 50 %; más allá la marca queda al final);
    - sin historial, cuántos pedidos terminados lleva de los 5 que se necesitan, con una barra de avance;
    - siempre, el reparto de **todos** sus pedidos (entregados, devueltos y en camino) en % que suman exactamente 100.
5. **Bloqueo en esta tienda:** el estado actual, quién lo bloqueó y cuándo, y el botón **Bloquear cliente** o **Desbloquear cliente** (ver [abajo](#bloquear-y-desbloquear)).
6. **Historial de pedidos:** guía (con **Copiar guía**), estado, fecha, transportadora y ciudad, del más reciente al más antiguo. Se ven **5** y **«Ver N más» / «Ver menos»** para el resto. Trae hasta 100 pedidos (*«Se muestran los 100 pedidos más recientes.»*). Los anulados se ven marcados *«no cuenta en las métricas»*.
7. **Registro de bloqueos:** cada bloqueo y desbloqueo de ese cliente en esa tienda, con fecha, usuario y motivo (hasta 50).

---

## Bloquear y desbloquear

- El botón abre una confirmación dentro del detalle que dice qué va a pasar: *«Mientras esté bloqueado, {tienda} no podrá generarle guías nuevas.»* o *«{tienda} podrá volver a generarle guías.»*
- **El motivo es opcional** (hasta 200 caracteres, `MAX_MOTIVO`). Si no se escribe, se guarda vacío.
- Al confirmar se **agrega un registro** a `Bloqueocliente` con `Accion` «Bloqueado» o «Desbloqueado». Nunca se edita ni se borra uno anterior: el estado actual es el del registro más reciente de ese cliente en esa tienda.
- La lista y el detalle se actualizan sin volver a consultar y sale *«Cliente bloqueado.»* o *«Cliente desbloqueado.»*
- El bloqueo es **por tienda**: el mismo cliente puede estar bloqueado en una tienda y no en otra.
- También se puede desbloquear desde las pantallas que crean guías, en el momento de generarlas (ver [Avisos al crear guías](../../../core/aviso-clientes.md)).

---

## Celular y tablet

Mismo enfoque que [Novedades](../../logistica/novedades/novedades.md) y [Panel comercial](../../comercial/panel-comercial/panel-comercial.md): nada se desliza de lado.

| Tamaño | Cómo queda |
| --- | --- |
| ≤1100 px | Tarjetas del semáforo 2 por fila |
| ≤768 px | La vista llega a los bordes (12 px a cada lado) y sin cajas dentro de cajas. Encabezado compacto, listas a lo ancho. Buscador y botón **Filtros** en una fila: el botón muestra cuántos filtros hay puestos y abre una **hoja a pantalla completa** con el orden, «Mostrar solo» y las fechas, y un pie fijo con **Limpiar** y **«Ver N clientes»**. La tabla pasa a **tarjetas** (barra del color del semáforo, nombre, teléfono y ciudad, las cuatro cifras en una fila, tienda y último pedido); tocar la tarjeta abre el detalle a pantalla completa. Botones de 44 px y campos de 16 px para que el iPhone no haga zoom |
| ≤400 px | Sin subtítulo ni notas de las tarjetas y cifras de la tarjeta en 2 × 2 |

---

## Experiencias aurora y ámbar

Las dos heredan de `MisClientesComponent`: mismas consultas, filtros, orden, paginación, detalle y bloqueo. Solo cambia la presentación.

| | Aurora | Ámbar |
| --- | --- | --- |
| Semáforo | Pestañas con su cantidad (en celular se acomodan en dos filas) | Lista de colores con su cantidad |
| Lista | Filas con celdas compuestas y barra de entregas | Tarjetas por cliente |
| Filtros | Barra con buscador, ecosistema, tienda y orden; «Mostrar solo» debajo | Caja de filtros que en celular se pliega (botón **Filtros** con su número); «Mostrar solo» se pliega con ella |
| Detalle | **Ficha** que ocupa el lugar de la lista, con **«Regresar a clientes»**: datos y ubicación a la izquierda y pestañas **Métricas**, **Pedidos** y **Bloqueos** a la derecha. En Pedidos, la forma de pago lleva la etiqueta **«Contra entrega»** cuando aplica | Ventana central; en celular, hoja desde abajo |

---

## Endpoints

| Acción | Llamada |
| --- | --- |
| Lista de clientes (una página) | `consultarConPipeline('PedidosInter', pipelineListaClientes(...))` |
| Cantidades por color | `consultarConPipeline('PedidosInter', pipelineConteosClientes(...))`, en paralelo con la lista |
| Clientes bloqueados (filtro «Bloqueados») | `consultarConPipeline('Bloqueocliente', pipelineBloqueadosDeTiendas(...))` antes de la lista |
| Estado de bloqueo de la página | `consultarConPipeline('Bloqueocliente', pipelineBloqueos(...))` |
| Historial de pedidos | `consultarConPipeline('PedidosInter', pipelinePedidosCliente(...))` (hasta 100) |
| Registro de bloqueos | `consultarConPipeline('Bloqueocliente', pipelineHistorialBloqueos(...))` (hasta 50) |
| Bloquear o desbloquear | `consultarConPipeline('Bloqueocliente', pipelineUltimoIdBloqueo())` para el siguiente `Id` y `insertarGenerico` en `metodoGenerico?coleccion=Bloqueocliente` |
| Tiendas activas y ecosistemas | `consultarGenericoCacheado` en `metodoGenerico?coleccion=Tienda&Estado=ACTIVO` con `campos: NombreTienda,Ecosistema` (5 minutos de caché) |

Todas las consultas son de solo lectura salvo el registro de bloqueos. Detalle de cada consulta en [Clientes de la tienda](../../../core/clientes-tienda.md#consultas).

---

## Idioma

Textos en `i18n/tienda/b.{es,en,pt}.json` → `misClientes`. El nombre del menú es `layout.modulos.mis_clientes` en `i18n/{es,en,pt}.json` (*Mis clientes*, *My Customers*, *Meus clientes*). Los avisos al crear guías están en `i18n/componentes/a.{es,en,pt}.json` → `avisoClientes`. Ver [Idioma](../../../idioma/index.md).

Logi conoce la pantalla: frase del menú, consejo al entrar, recorrido «Muéstrame cómo» y tres guías (*¿Cómo veo a mis clientes…?*, *¿Cómo bloqueo o desbloqueo a un cliente?* y *¿Por qué me sale «Este cliente está bloqueado»…?*). Ver [Logi: conocimiento](../../../components/logi/conocimiento.md).

---

## Fechas

`PedidosInter.FechaCarga` viene como texto `AAAA-MM-DD HH:mm:ss` y se muestra `dd/mm/aaaa`. `Bloqueocliente.Fecha` se guarda en ISO UTC y se muestra en hora local (`dd/mm/aaaa HH:mm`).

---

## Historial de cambios

| Fecha | Autor | Cambio |
| --- | --- | --- |
| 2026-12-15 | Yadilton Torres | Creación de Mis clientes: clientes desde `PedidosInter` por teléfono, semáforo sobre pedidos terminados, lista paginada en el servidor, detalle lateral redimensionable y tres experiencias |
| 2026-12-16 | Yadilton Torres | Registro de bloqueos `Bloqueocliente` con `Id` propio; quién puede bloquear (`puedeBloquearEn`); listas con buscador; «Mostrar solo» (bloqueados, en camino, con devoluciones, recurrentes) y fecha del último pedido; motivo opcional |
| 2026-12-17 | Yadilton Torres | Aviso con opción de desbloquear en todas las pantallas que crean guías; historial con 5 pedidos y «Ver más»; versión de celular con hoja de filtros y tarjetas; filtro por ecosistema; «Cómo le ha ido» con termómetro; hora y recarga junto al título; Logi y traducciones es / en / pt |

---

## Observaciones

- **Producción corre sobre Amazon DocumentDB:** las consultas usan solo etapas y operadores que DocumentDB tiene. No se puede usar `$facet`, `$round`, `$lookup`, `$regexMatch`, `$reduce`, `$let`, `$switch`, `$trim` ni `$replaceRoot`. Por eso la página y las cantidades van en dos consultas y los bloqueados se leen antes de la lista.
- **El pipeline viaja en la URL:** la revisión de cargas masivas va en tandas de 100 clientes y el ecosistema sin tienda se limita a 40 tiendas.
- **Índices de `Bloqueocliente`:** conviene tenerlos por `Telefono` + `Tienda`, `Identificacion` + `Tienda` y `Id`.
- **Un cliente sin teléfono ni documento** no aparece: no hay cómo reconocerlo.
- El módulo solo controla la pantalla: los datos los debe proteger el backend.
