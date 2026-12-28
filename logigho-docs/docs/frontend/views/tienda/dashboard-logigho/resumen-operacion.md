---

## Autor: Yadilton Torres

Fecha creacion: 2026-12-28  
Estado: desarrollo  
Tipo: vista

# Vista: Resumen de operación

**Selector:** `app-dashboard-logigho` (clásica), `app-resumen-aurora` y `app-resumen-ambar`  
**Ubicación:** `src/app/views/tienda/dashboard-logigho/`  
**Ruta:** `/app/tienda/dashboard` (menú **Mi Tienda → Cuadro de Mando**) y `/app/tienda/dashboard/power-bi` (versión de Power BI)  
**Acceso:** módulo «Cuadro de Mando» de la colección `Modulo`; cada usuario ve solo los pedidos de sus tiendas

---

## ¿Qué hace?

Muestra cómo va la operación de las tiendas del usuario en un mes: pedidos creados, entregados, devoluciones, tasa de entrega y ventas, comparados con el mes anterior. Debajo están las mismas cifras por mes, por día, por transportadora, por estado, por trayecto y por destino de entrega. Todo se filtra junto y se descarga en Excel.

El servidor suma y el navegador pinta: al navegador solo llegan **cantidades y sumas** por día, tienda, transportadora, estado, trayecto y tipo de entrega. Nunca llegan datos de los clientes.

El tablero de Power BI sigue disponible con el botón **«Acceder a la versión de PBI»** (ver [Versión de Power BI](#version-de-power-bi)).

| Colección | Qué aporta |
| --- | --- |
| `PedidosInter` | Los pedidos: fecha de carga, tienda, transportadora, estado, trayecto, tipo de entrega, recaudo y lo que cobra la transportadora |
| `Tienda` | Nombre y `Ecosistema` de las tiendas del usuario, incluidas las inactivas, porque también tienen pedidos |

Es solo lectura: la pantalla no guarda ni cambia nada.

| Página | Qué explica |
| --- | --- |
| [Reglas de cálculo](reglas-de-calculo.md) | Cómo se clasifica cada estado y la fórmula de cada cifra |
| [Datos y carga](datos-y-carga.md) | La consulta al servidor, el orden en que llegan los meses y lo que se guarda en memoria |
| [Excel del resumen](excel-resumen.md) | Las hojas del libro y cómo se arma |

---

## Archivos

```
tienda/dashboard-logigho/
  dashboard-logigho.component.ts / .html / .scss / .spec.ts
  components/
    aviso-excel/  ayuda-cifra/  calendario-mes/  carga-tablero/  comparar-mes/
    detalle-tarjetas/  filtros-resumen/  grafico-destino/  grafico-dias/  grafico-meses/
    lectura-rapida/  mini-grafica/  panel-vista/  tabla-detalle/  tabla-estados/
    tabla-transportadoras/  tabla-trayectos/  tarjetas-resumen/  version-pbi/
  experiencias/
    aurora/resumen-aurora.component.ts / .scss
    ambar/resumen-ambar.component.ts / .scss
  models/
    resumen-operacion.models.ts  vista-resumen.models.ts
    excel-resumen.models.ts      excel.models.ts
  repository/
    resumen-operacion.pipeline.ts
    resumen-operacion.repository.ts (+ .spec.ts)
  services/
    resumen-operacion.rules.ts    resumen-operacion.service.ts   resumen-guardado.service.ts
    resumen-vista.store.ts        vista-resumen.ts               textos-resumen.service.ts
    periodos.ts                   permisos.ts                    pantalla.ts
    columnas-detalle.ts           trazos.ts                      excel-resumen.service.ts
    excel/  (hojas y archivo del Excel)
  styles/
    _boton  _celular  _colores  _esqueleto  _orden  _pildora  _tabla
    dashboard-logigho.mobile.scss
```

| Archivo | Responsabilidad |
| --- | --- |
| `dashboard-logigho.component` | La pantalla. **Una sola plantilla** para las tres experiencias |
| `experiencias/aurora/` y `experiencias/ambar/` | **Solo pintan**: heredan de la clásica, eligen la forma de cada gráfica (`formas`) y ponen sus estilos |
| `resumen-vista.store.ts` | Los filtros y todo lo que se muestra. Se crea con la pantalla y se va con ella |
| `vista-resumen.ts` | Cálculos de cada vista, en funciones puras |
| `resumen-operacion.rules.ts` | Reglas de negocio: estados, transportadoras, trayectos y fórmulas (ver [Reglas de cálculo](reglas-de-calculo.md)) |
| `resumen-operacion.service.ts` / `resumen-guardado.service.ts` | Orden de carga de los meses y memoria de la sesión (ver [Datos y carga](datos-y-carga.md)) |
| `repository/` | Único punto que habla con el servidor |
| `textos-resumen.service.ts` | Números, dinero, fechas y nombres escritos en el idioma activo |
| `permisos.ts` | `puedeVerCostos()`: quién ve lo que cobra la transportadora |
| `pantalla.ts` | `ES_CELULAR`: si la pantalla mide 768 px o menos |

| Componente | Qué muestra |
| --- | --- |
| `app-filtros-resumen` | Los filtros. En celular, una hoja a pantalla completa |
| `app-calendario-mes` | Calendario del mes para elegir un día o un rango |
| `app-comparar-mes` | Aviso del mes en curso y contra qué se compara |
| `app-tarjetas-resumen` | Las cinco cifras, con su cambio frente al período anterior |
| `app-lectura-rapida` | «De cada 10 pedidos…», la transportadora que mejor entrega, la que más devuelve y la plata en camino |
| `app-panel-vista` | Marco común de cada vista: título, ayuda, esqueleto, error, vacío y contenido |
| `app-ayuda-cifra` | La «i» que explica qué es una cifra y cómo se calcula |
| `app-carga-tablero` | Pantalla de carga mientras llega el primer mes |
| `app-aviso-excel` | Avance de la descarga del Excel |

La ruta usa `VistaHostComponent` con las tres versiones (`clasica`, `aurora` y `ambar`) y `mantenerAlCambiar: true`: al cambiar de experiencia la persona se queda en la misma pantalla y con los mismos filtros (ver [Motor de experiencias](../../../experiencias/experiencia-aurora.md#cambio-de-experiencia-sin-salir-de-la-pantalla)).

Componentes compartidos que usa: [Lista de opciones](../../../components/lista-opciones.md) y el pie de paginación.

### Pruebas (213)

| Archivo | Qué prueba |
| --- | --- |
| `dashboard-logigho.component.spec.ts` (18) | La pantalla completa: orden de las vistas, filtros, carga, permisos, experiencias y rutas |
| `repository/resumen-operacion.repository.spec.ts` (17) | La consulta, el filtro de tiendas, los montos que no se pueden leer, los costos solo con permiso y qué pasa si el servidor no responde completo |
| `services/resumen-operacion.rules.spec.ts` (12) | Categoría de cada estado, transportadoras, trayectos, destinos y fórmulas |
| `services/resumen-operacion.service.spec.ts` (12) | Un mes a la vez, mes que falla, cambio de mes, recarga y lo guardado |
| `services/resumen-vista.store.spec.ts` (13) | Filtros, comparación, anuladas y textos de cada vista |
| `services/vista-resumen.spec.ts` (18) | Cálculos por vista: series, estados, trayectos, destinos, detalle y lectura rápida |
| `services/textos-resumen.service.spec.ts` (9) | Números, dinero y fechas en es / en / pt |
| `services/resumen-guardado.service.spec.ts` (5), `periodos.spec.ts` (4), `trazos.spec.ts` (3), `permisos.spec.ts` (1) | Memoria de la sesión, meses y rangos, dibujo de las líneas y permiso de costos |
| `services/excel-resumen.service.spec.ts` (9), `excel/hojas-resumen.spec.ts` (10), `excel/libro-excel.spec.ts` (7) | Descarga, hojas y archivo del Excel |
| `components/*/*.spec.ts` (75) | Cada componente: qué muestra, clics, teclado, celular, error y vacío |

En `src/app/shared/utils/pagina-dashboard-pbi.spec.ts` (6) y `analytics/dashboard/dashboard.component.spec.ts` (2) están las del tablero de Power BI.

```bash
npx ng test --watch=false --browsers=ChromeHeadless --include="src/app/views/tienda/dashboard-logigho/**/*.spec.ts"
```

---

## Quién ve qué

- Cada usuario ve los pedidos de las tiendas de `sessionStorage.tiendas_asignadas`. Sin tiendas asignadas no se consulta nada. Quien tiene **«Todas»** ve la plataforma completa y no necesita elegir tienda.
- **Lo que cobra la transportadora** (`TotalFlete`, `TotalServicio` y `TotalSobreflete`) solo lo ven los roles **CEO, COO y Desarrollo**, la misma regla de la tabla de Pedidos. A los demás:
    - no les sale la vista **Costo promedio por trayecto**, la columna **Riesgo devolución** ni la frase «Si todo se devolviera…»;
    - su Excel no trae la hoja **Trayectos** ni esa columna;
    - esos campos **no se le piden al servidor**.

---

## Pantalla (clásica)

### Encabezado

- Título, subtítulo y **«Actualizado HH:mm»** con el botón para volver a traer los datos del mes. Si la recarga falla, siguen los datos de antes y lo dice: *«No se pudo actualizar: siguen los datos de las HH:mm»*.
- **Descargar en Excel** y **Acceder a la versión de PBI**.

### Filtros

Todas las vistas cambian juntas.

| Filtro | Cómo funciona |
| --- | --- |
| Ecosistema | Uno o varios. Al elegirlo, la lista de tiendas se limita a las suyas |
| Tienda | Una o varias, con buscador. Dos tiendas con el mismo nombre se distinguen por su número |
| Período de creación | Un mes; ofrece los últimos 13. Las flechas pasan al anterior o al siguiente |
| Fecha de creación | Un día o un rango dentro del mes. El calendario colorea cada día según sus pedidos y tiene atajos: todo el mes, primera mitad, segunda mitad y últimos 7 días |
| Transportadora | Una o varias. La tabla de transportadoras las sigue mostrando todas, con las demás atenuadas |

**Limpiar** sale solo si hay algo que quitar.

### Mes en curso

Mientras el mes no termina sale un aviso con los días que lleva y la opción **Comparar con**:

| Opción | Compara con |
| --- | --- |
| Mes anterior completo (por defecto) | Todo el mes anterior |
| Mismos días | Los mismos días del mes anterior |

Con un rango de días elegido siempre se compara con los mismos días del mes anterior.

### Las cinco cifras

Pedidos creados, Entregados, Devoluciones, Tasa de entrega y Ventas totales. Cada tarjeta tiene su valor, una frase que lo explica, el cambio frente al período anterior y la «i» con la fórmula. El cambio va en verde o rojo según convenga: más devoluciones es malo, más entregas es bueno. Tocar una tarjeta la lleva a la gráfica por día.

### Lectura rápida

- **De cada 10 pedidos…:** diez cajitas repartidas por estado.
- **La que mejor entrega** y **la que más devuelve:** solo entre las transportadoras que llevan al menos 5 de cada 100 pedidos, y solo si hay más de una. Un toque deja la pantalla con esa transportadora.
- **Plata en camino:** las ventas de los pedidos en proceso.

### Las vistas

| Vista | Qué muestra | Qué se puede tocar |
| --- | --- | --- |
| Entregas y devoluciones por mes | Seis meses en columnas al 100 %, solo con pedidos terminados | Un mes, para abrirlo |
| La cifra elegida, por día | El mes contra el anterior, con los fines de semana marcados | Un día, o arrastrar para un rango; también con flechas y Enter |
| Pedidos por transportadora | Pedidos, entregados, devoluciones y tasa de entrega | Una transportadora, para filtrar |
| Estado de los pedidos | Pedidos y participación por categoría | Un estado, para ver los nombres con los que lo reportó la transportadora |
| Costo promedio por trayecto | Promedio por guía, de las entregadas y de las devueltas (solo con permiso) | — |
| Pedidos por destino de entrega | Dirección del cliente u oficina, y dónde se entrega más | Cada parte, para ver sus cifras |
| Detalle por mes y día | Once cifras por día: pedidos, sin despacho, en proceso, entregados, devoluciones, sus tres porcentajes, ventas, riesgo de devolución y dinero en proceso | Un mes, para abrirlo; una columna, para ordenar; **Período elegido** o **Los 6 meses** |

Cada vista tiene su propio esqueleto, su error con **Intentar de nuevo** y su mensaje cuando no hay pedidos: si un mes falla, las demás siguen sirviendo.

### Pantalla de carga

Mientras no ha llegado ningún mes, `app-carga-tablero` dibuja el tablero con la forma de la experiencia activa: tarjetas con su nombre y sin cifras, y la línea de la gráfica trazándose. Dice lo que se está trayendo de verdad:

| Momento | Mensaje |
| --- | --- |
| Llegan las tiendas | «Buscando tus tiendas…» |
| Llegan los pedidos | «Trayendo los pedidos de {mes}…» |
| A los 6 s (`CARGA_DEMORADA`) | «Son muchos pedidos, ya casi terminamos…» |
| A los 20 s (`CARGA_LARGA`) | «Sigue cargando: hay meses con muchos pedidos y toman un poco más.» |

No muestra porcentaje, porque el servidor no lo informa. Se quita apenas llega el mes elegido; los cambios de mes siguientes usan los esqueletos de cada vista. Con «reducir movimiento» queda quieta.

---

## Celular y tablet

Nada se desliza de lado.

| Tamaño | Cómo queda |
| --- | --- |
| ≤1180 px | Las cinco cifras se acomodan en dos renglones y las gráficas pasan a una columna |
| ≤768 px | El mes queda a la vista y el botón **Filtros** abre una hoja a pantalla completa con un pie fijo: **Limpiar** y **«Ver N pedidos»**. La gráfica por día va junto a las cifras. Las tablas pasan a **tarjetas** y el detalle muestra **5 días** por página, cada uno se toca para ver sus cifras y se ordena desde una lista. Botones de 44 px |

---

## Experiencias aurora y ámbar

Las dos heredan de `DashboardLogighoComponent`: mismas consultas, filtros, cifras y permisos. Solo cambia la forma.

| | Clásica | Aurora | Ámbar |
| --- | --- | --- | --- |
| Cifras | Tarjetas | Columna a la derecha de la gráfica, con mini gráficas; lista en celular | Franja unida a la gráfica; de a dos en celular |
| Gráfica por día | Línea | Línea, grande y a la izquierda | Barras, con el mes anterior en línea |
| Destino de entrega | Torta | Torta | Barra partida |
| Modo claro y oscuro | Los dos | Claro | Claro |

---

## Versión de Power BI

`/app/tienda/dashboard/power-bi` abre `app-version-pbi`: el tablero de Power BI (`views/tienda/analytics/dashboard/`) con **«Volver al resumen»** arriba. También conserva la pantalla al cambiar de experiencia.

El informe es uno solo y cada experiencia abre su página (`src/app/shared/utils/pagina-dashboard-pbi.ts`):

| Función | Qué devuelve |
| --- | --- |
| `paginaDashboardPbi(experiencia)` | La página inicial: la clara para aurora y ámbar, la clásica para las demás |
| `tamanoDashboardPbi(experiencia)` | El tamaño con el que se incrusta la página clara: 1536 × 890, ajustada al ancho. Está guardada en el informe con 960 × 720 y sin esto sus cuadros salen encimados. La clásica no necesita nada |

### Por qué algunas cifras no son iguales a las de Power BI

| Cifra | Diferencia |
| --- | --- |
| Costo promedio por trayecto | Power BI usa `Flete Final` de `LiquidacionesLogigho`; el resumen usa lo que cobra la transportadora en `PedidosInter` |
| Destino de entrega | Power BI suma los otros tipos de entrega en «Dirección»; el resumen los deja fuera y avisa cuántos son |
| Mes en curso | Power BI se actualiza más tarde; el resumen consulta en el momento |
| Aurora y ámbar | La página clara de Power BI es otro tablero, con los últimos 7 días. Para comparar se usa la clásica |

---

## Endpoints

| Acción | Llamada |
| --- | --- |
| Pedidos de un mes | `consultarConPipeline('PedidosInter', pipelineResumen(...))`, dos quincenas a la vez |
| Comprobar que llegaron todos | `consultarConPipeline('PedidosInter', pipelineConteo(...))`, a la vez que la anterior |
| Tiendas y ecosistemas | `consultarConPipeline('Tienda', pipelineTiendas(...))` |
| Token de Power BI | `insertarGenerico('1', 'authAzure')`, solo en la versión de Power BI |

Detalle de cada consulta en [Datos y carga](datos-y-carga.md#consulta).

---

## Idioma

Textos en `i18n/tienda/c.{es,en,pt}.json` → `resumenOperacion`. Los nombres que llegan de la transportadora (estados y trayectos) no se traducen. Ver [Idioma](../../../idioma/index.md).

Logi conoce la pantalla: frase del menú, consejos, recorrido «Muéstrame cómo» de 6 pasos y cuatro guías (*¿Cómo veo cómo va mi tienda?*, *¿Por qué veo dos porcentajes de entrega distintos?*, *¿Dónde quedó el tablero de Power BI…?* y *¿Cómo descargo las cifras… en Excel?*). Ver [Logi: conocimiento](../../../components/logi/conocimiento.md).

---

## Fechas

La fecha de un pedido es `PedidosInter.FechaCarga`, la misma que usa Power BI. Viene como texto `AAAA-MM-DD HH:mm:ss` y se usa el día tal como está guardado, sin convertir la zona horaria.

---

## Historial de cambios

| Fecha | Autor | Cambio |
| --- | --- | --- |
| 2026-12-28 | Yadilton Torres | Resumen de operación en Cuadro de Mando: cinco cifras, lectura rápida, siete vistas, filtros, comparación del mes en curso, Excel, celular, tres experiencias, es / en / pt, Logi, pantalla de carga y botón a la versión de Power BI |

---

## Observaciones

- **La clasificación de estados se comparte** con [Dashboard Sin Despacho](../../logistica/dashboard-sin-despacho/modelos/sin-despacho-models.md) (`obtenerSubLogi`): un cambio en esa lista también cambia estas cifras.
- **Un estado nuevo de la transportadora** sale en «Sin homologar» hasta que se agregue a esa lista. Cuenta en los pedidos creados, pero en ninguna otra categoría.
- **La tasa de entrega y la gráfica por mes dan porcentajes distintos** a propósito: la primera divide entre todos los pedidos creados y la segunda solo entre los terminados.
- El módulo solo controla la pantalla: los datos los debe proteger el backend por tienda y por rol.
