# Módulo: Relación de Despacho

---

## Autor: Adalberto González
Fecha creación: 2026-07-27  
Última actualización: 2026-12-19  
Estado: desarrollo  
Tipo: módulo (1 vista + 1 componente hijo + 2 componentes genéricos compartidos)

---

## Índice

1. [Vista: RelacionDespachoComponent](#1-vista-relaciondespachocomponent)
2. [Histórico de lotes](#historico-de-lotes)
3. [Relación desde los flujos que generan guías](#relacion-desde-los-flujos-que-generan-guias)
4. [Helpers (store, repository, rules, pdf)](#helpers)
5. [Componente: CargaMasivaComponent](components/carga-masiva.md)
6. [Diagrama de flujo](relacion-despacho-flujo.md)

---

## 1. Vista: RelacionDespachoComponent

**Selector:** `app-relacion-despacho`  
**Ubicación:** `src/app/views/logistica/relacion-despacho/relacion-despacho.component.ts`  
**Acceso:** Logística → Relación de Despacho

---

### ¿Qué hace? (para el usuario)

Pantalla para registrar y organizar las guías que se van a despachar en el día. Al abrirla, se carga el borrador de guías pendientes (aún no incluidas en un PDF) y permite:

- **Registrar guías una por una** con lector de código de barras (USB) o digitándolas, o con la **cámara del celular** en mobile.
- **Cargar muchas guías a la vez** desde un archivo Excel/CSV (modal de carga masiva).
- **Buscar y filtrar** las guías por texto libre, tienda, transportadora o ecosistema.
- **Seleccionar** cuáles guías incluir al generar el PDF (o exportar todas las filtradas si no selecciona ninguna).
- **Generar el PDF** de la relación de despacho, una relación por transportadora, y archivarlo en el histórico.
- **Consultar el histórico** de lotes ya despachados: filtrar por fecha (un día o un rango), ecosistema, tienda y transportadora; buscar en qué lote quedó una o varias guías; ver el detalle de un lote; volver a descargar o regenerar su PDF; y **unir varios lotes** en un solo PDF.
- **Eliminar** guías del borrador antes de despacharlas.

Las guías de **Envía** se muestran siempre con su 0 inicial (en tablas, PDF y código de barras), igual que las imprime la transportadora.

Incluye un tour guiado (`app-tour-guiado`) de 11 pasos que recorre las dos pestañas.

---

### Ruta

```
logistica/relacion-despacho
```

---

### Decoradores

```typescript
@Component({
  selector: 'app-relacion-despacho',
  standalone: true,
  imports: [CommonModule, FormsModule, CargaMasivaComponent, TourGuiadoComponent, EscanerCamaraComponent],
  templateUrl: './relacion-despacho.component.html',
  styleUrls: [
    './styles/relacion-despacho.scss',
    './styles/relacion-despacho.mobile.scss',
  ],
})
export class RelacionDespachoComponent implements OnInit
```

- `@HostListener('document:click')` (`cerrarDropdowns()`): cierra todos los menús desplegables al hacer clic fuera.
- `@HostListener('document:keydown.escape')` (`onEscape()`): cierra primero el aviso "¿Unir lotes?" si está abierto; si no, cierra el detalle del lote (salvo con carga masiva, tour o escáner abiertos).

---

### Estructura de carpetas

```
relacion-despacho/
├── relacion-despacho.component.ts / .html / .spec.ts
├── styles/
│   ├── relacion-despacho.scss          # estilos de PC
│   └── relacion-despacho.mobile.scss   # tablet (≤860px), celular (≤768px) y ≤400px
├── components/carga-masiva/
├── helpers/
│   ├── despacho.store.ts / .spec.ts
│   ├── despacho.repository.ts / .spec.ts
│   ├── despacho.repository.fake.ts     # repositorio falso, solo para pruebas
│   ├── despacho.rules.ts / .spec.ts
│   ├── despacho-pdf.helper.ts / .spec.ts   # entrada: descargar el PDF o entregarlo como Blob
│   ├── despacho-pdf.documento.ts           # dibujo del PDF (se carga bajo demanda)
│   ├── despacho-pdf.recursos.ts            # fuente, imágenes y texto especial
│   ├── despacho-pdf.worker.ts              # dibuja el PDF en segundo plano
│   ├── despacho-pdf.fake.ts                # PDF falso, solo para pruebas
│   ├── progreso-relacion.ts                # ventana con barra de progreso
│   ├── relacion-desde-generacion.service.ts  # relación desde los flujos que generan guías
│   └── aviso-nueva-funcion.ts                # cuántas veces se mostró el aviso «Nuevo» (localStorage)
└── models/despacho.models.ts
```

Los estilos del botón y del aviso que usan los flujos de generación de guías están fuera del módulo, en `src/scss/lared/_aviso-relacion.scss` (ver [Relación desde los flujos que generan guías](#relacion-desde-los-flujos-que-generan-guias)).

El archivo móvil se carga después del de PC, así que solo sobrescribe lo necesario por tamaño de pantalla.

---

### Arquitectura: Store / Repository / Rules

El módulo separa estado, acceso a datos y reglas de negocio en tres capas, todas bajo `helpers/`:

| Capa | Archivo | Responsabilidad |
|---|---|---|
| `DespachoStore` | `helpers/despacho.store.ts` | `@Injectable({providedIn:'root'})`. Signals + computed. Única fuente de verdad compartida entre el pistolero (vista) y `CargaMasivaComponent` — ambos leen/escriben el mismo store inyectado. |
| `DespachoRepository` | `helpers/despacho.repository.ts` | Llamadas HTTP vía `ConsumoGenericoService` + `DecompressionService` (Zstd). El store nunca llama HTTP directo. |
| Reglas puras | `helpers/despacho.rules.ts` | Funciones sin estado ni HTTP: validación y construcción de registros. |

**Funciones clave de `despacho.rules.ts`:**

| Función | Qué hace |
|---|---|
| `validarTiendaAsignada(pedido, tiendasAsignadas)` | Rechaza si la tienda del pedido no está entre las asignadas al usuario (vacío = acceso a todas) |
| `validarEstadoGuia(pedido)` | Rechaza si `pedido.Estado` matchea contra la lista negra `ESTADOS_AVANZADOS` (tránsito, entregado, devuelto, cancelado, etc.) |
| `esDuplicado(paquete, allRows)` | `true` si ese paquete ya está en el borrador |
| `clavePaquete(registro)` / `mismoPaquete(a, b)` | Identidad de un paquete: **guía + transportadora + tienda**. El mismo número en otra tienda o transportadora es otro paquete. Un dato ausente no separa |
| `relacionesPrevias(registros, historial)` | Relación anterior de cada paquete (la más reciente, si salió varias veces) |
| `separarRepetidos(registros)` | Deja el registro original (el más antiguo) de cada paquete y aparta las copias |
| `prepararLote(registros, tienda)` | Pone `IdLote` y `FechaGeneracion` **una sola vez**: los mismos van al PDF y al histórico |
| `validarGuia(pedido, allRows, tiendasAsignadas)` | Orquesta las tres anteriores en orden: tienda → estado → duplicado |
| `guiaKey(guia)` | Normaliza a `string`, quitando ceros a la izquierda (`Number(guia)` + regex) — necesario porque `Guia` es `number` en Mongo y no conserva padding |
| `guiaParaMostrar(guia, transportadora)` | Guía tal como la imprime la transportadora. Si es **Envía** (sin tildes, en mayúsculas, por `includes('ENVIA')`) y no empieza por 0, le agrega el 0 inicial. No cuenta dígitos. Se usa en tablas, tarjetas, PDF y código de barras |
| `construirRegistro(pedido)` | Arma el `RegistroDespacho` a insertar, incluida `fechaColombia()` |
| `fechaColombia()` | `Date` actual menos 5 horas, en ISO — no hay conversión de zona horaria real, es un offset fijo |
| `esDeHoy(fechaIso)` | Compara el prefijo `YYYY-MM-DD` contra `fechaColombia()` |
| `generarIdLote(tienda)` | `DESP-<tiendaNormalizada>-<AAMMDDHHmmss>-<12 hex>`. El final es aleatorio (`crypto.randomUUID()`), así dos PDF de la misma tienda en el mismo segundo no comparten lote |
| `partesIdLote(idLote)` | Parte el `IdLote` por sus guiones y por las palabras de la tienda para mostrarlo en varias líneas sin cambiar el valor |
| `normalizarTienda(tienda)` | Quita tildes y caracteres no alfanuméricos (slug para `IdLote` y nombre de archivo del PDF) |
| `MAX_GUIAS_POR_RELACION` | Máximo de guías por relación (un PDF y un `IdLote`). **Único sitio donde se cambia** |
| `planearRelaciones(registros, maximo?)` | Reparte las guías en relaciones: una por transportadora, aunque sean de varias tiendas, y trocea por el máximo |

> El 0 de Envía es **solo de presentación**: en `InventarioAdmision` y `HistorialDespachos` la guía sigue guardada como número, sin el 0. Las búsquedas usan `guiaKey()`, así que encuentran la guía con o sin el 0.

---

### Interfaz central del módulo

```typescript
// InventarioAdmision — borrador del día, aún no despachado
export interface RegistroDespacho {
  _id?: string;
  Guia: number;               // Number en Mongo, sin ceros a la izquierda
  NombreTienda: string;
  Transportadora: string;
  Cliente: string;
  Telefono?: number;
  Departamento?: string;
  TotalRecaudo: number;
  DiceContener?: string;
  Fecha: string;               // ISO, fechaColombia()
}

// HistorialDespachos — guía ya archivada
export interface GuiaDespachada extends RegistroDespacho {
  IdLote: string;
  FechaGeneracion: string;
  DespachoGenerado: boolean;   // heredado del módulo antiguo, se sigue guardando
  CopiaParcial?: boolean;      // solo en pantalla: el PDF trae parte de la relación. No se guarda
}

// Fila del histórico agrupado (una por PDF/lote generado)
export interface ResumenLote {
  IdLote: string;
  NombreTienda: string;
  FechaGeneracion: string;
  TotalGuias: number;
  TotalRecaudo: number;
  Transportadoras: string[];   // distintas del lote (normalmente una sola)
}

// Rango de días del filtro del histórico (inclusivo). Un solo día: desde === hasta
export interface RangoFechas {
  desde: string;               // YYYY-MM-DD
  hasta: string;               // YYYY-MM-DD
}

// Proyección mínima de PedidosInter que consume el módulo
export interface PedidoInter {
  _id: string;
  Numeropreenvio: string;
  Tienda: string;
  Transportadora: string;
  Telefono?: number;
  NombreCompleto: string;
  TotalRecaudo: number;
  DiceContener?: string;
  Departamento?: string;
  Estado?: string;
}

// Filtros activos sobre la tabla de guías pendientes
export interface DespachoFiltros {
  tiendas: string[];
  transportadoras: string[];
  busqueda: string;
}
```

> `Numeropreenvio` en `PedidoInter` sigue siendo `string` (Int64 de Mongo, riesgo de precisión); `RegistroDespacho.Guia` se persiste como `number`, consistente con el esquema real de `InventarioAdmision`.

---

### Colecciones Mongo

| Colección | Rol |
|---|---|
| `InventarioAdmision` | Borrador del día (guías aún no despachadas) |
| `PedidosInter` | Catálogo de pedidos. Colección core muy demandada: nunca se pide el documento completo, solo `CAMPOS_PEDIDO` proyectado |
| `HistorialDespachos` | Guías ya archivadas, con `IdLote`, `FechaGeneracion`, `DespachoGenerado: true` |
| `Tienda` | Mapa Ecosistema → Tiendas, para el filtro de ecosistema |

---

### Propiedades clave (vista)

| Propiedad | Tipo | Descripción |
|---|---|---|
| `readonly store` | `DespachoStore` | Inyectado como `readonly` — la vista lee/escribe directo sobre sus signals desde el template |
| `activeTab` | `'pendientes' \| 'historico'` | Pestaña activa |
| `seleccionadas` | `RegistroDespacho[]` | Guías marcadas (checkbox) en "pendientes"; vacío = exportar/eliminar todas las filtradas |
| `seleccionadosLotesHistorico` | `string[]` | `IdLote` marcados en la tabla del histórico, para unirlos en un PDF |
| `confirmandoUnion` | `boolean` | Muestra el aviso "¿Unir lotes?" antes de generar el PDF unido |
| `seleccionadasLote` | `GuiaDespachada[]` | Selección dentro del detalle de un lote del histórico |
| `showCargaMasiva` | `boolean` | Abre/cierra el modal de carga masiva |
| `scannerAbierto` | `boolean` | Abre/cierra `<app-escaner-camara>` (escaneo por cámara, mobile) |
| `tourAbierto` | `boolean` | Abre/cierra el tour guiado |
| `loteSeleccionado` | `string \| null` | `IdLote` cuyo detalle se está viendo, o `null` si se muestra la lista de lotes |
| `guiasLoteSeleccionado` | `GuiaDespachada[]` | Guías del lote abierto, cargadas vía `store.getGuiasDeLote()` |
| `pageSizeLoteDetalle` | `number` | Guías por página en el detalle del lote (10, 25, 50 o 100) |
| `regenerandoIdLote` | `string \| null` | `IdLote` cuyo PDF se está regenerando (deshabilita el botón de esa fila) |
| `modoBusquedaGuias` | `'lote' \| 'guia'` | Modo del buscador del histórico |
| `busquedaGuiasHistorico` | `string` | Texto del buscador (una guía o varias separadas por coma) |
| `guiasNoEncontradas` | `string[]` | Guías buscadas (modo Lote) que no están en ningún lote |
| `guiaDestacada` | `string \| null` | Guía buscada en modo Guía: el detalle del lote muestra solo esa |
| `dropdown*Abierto` | `boolean` | Un flag por menú (fecha, ecosistema, tienda, transportadora de cada pestaña y "Ver N" del histórico y del detalle). Solo uno abierto a la vez (`toggleDropdown()`) |

**Propiedades clave (`DespachoStore`, signals):**

| Signal | Tipo | Descripción |
|---|---|---|
| `_allRows` | `RegistroDespacho[]` | Todo el borrador traído del backend |
| `_pedidosCache` | `Map<string, PedidoInter[]>` | Cache de `PedidosInter` por `guiaKey()`; guarda **todos** los pedidos que comparten ese número (puede haber más de uno en tiendas o transportadoras distintas) |
| `_pedidosCacheListos` | `boolean` | `true` cuando terminó el prefetch inicial |
| `_filtros` | `DespachoFiltros` | Filtros activos sobre "pendientes" |
| `_lotes` | `ResumenLote[]` | Lotes del histórico cargados según el filtro de fecha |
| `_fechaHistorico` | `RangoFechas \| null` | Día o rango filtrado en el histórico |
| `_tiendasHistorico` | `string[]` | Filtro multi-select client-side de tiendas sobre los lotes cargados |
| `_transportadorasHistorico` | `string[]` | Filtro multi-select client-side de transportadoras |
| `_lotesBusquedaGuias` | `ResumenLote[] \| null` | Lotes encontrados por el buscador de guías; `null` = no hay búsqueda activa |
| `_pageSizeHistorico` | `number` | Lotes por página (`OPCIONES_PAGE_SIZE_HISTORICO = [10, 25, 50, 100]`) |
| `_pendientesDeLimpiar` | `RegistroDespacho[]` | Registros ya archivados que no se pudieron quitar del borrador |

**Computed clave:**

| Computed | Lógica |
|---|---|
| `rows` | `_allRows` filtrado por `esDeHoy(r.Fecha)` |
| `rowsFiltrados` | `rows` + filtros de tienda/transportadora (OR interno, AND entre categorías) + búsqueda de texto libre (guía, cliente, tienda) |
| `rowsPagina` | Slice de `rowsFiltrados` según `pagina()`, `PAGE_SIZE = 10` |
| `tiendasDisponibles` / `transportadorasDisponibles` | Únicas presentes en `rows()` (no en todo el borrador) |
| `ecosistemasDisponibles` | Ecosistemas de `_tiendaMap` que tienen al menos una tienda en `tiendasDisponibles()` |
| `hayBusquedaGuias` | `true` si `_lotesBusquedaGuias` no es `null` |
| `lotesBase` (privado) | `_lotesBusquedaGuias ?? _lotes`: la búsqueda de guías reemplaza la lista mientras está activa |
| `lotesFiltrados` | `lotesBase` filtrado por tiendas (OR) y por transportadoras (el lote pasa si tiene alguna de las elegidas) |
| `ecosistemasDisponiblesHistorico` / `transportadorasDisponiblesHistorico` | Opciones de los filtros del histórico, sacadas de los lotes cargados |

---

### Servicios y endpoints

| Servicio | Uso |
|---|---|
| `ConsumoGenericoService` | GET/POST/DELETE al backend genérico |
| `DecompressionService` | Descomprime respuestas Zstd |
| `DespachoRepository` | Encapsula las llamadas anteriores; el store solo habla con él |

**Patrón de URL:** `metodoGenerico?coleccion=<COLECCION>&<filtros>&mcomp=2`. El filtro de tienda se omite si `sessionStorage.tiendas_asignadas` incluye `"Todas"`.

| Colección | Operación | Cuándo |
|---|---|---|
| `InventarioAdmision` | GET (filtrado por tienda) | `iniciar()`, `refrescarInventario()` |
| `InventarioAdmision` | POST | `procesarGuia()`, `confirmarLote()` |
| `InventarioAdmision` | DELETE (`NombreTienda`, `Transportadora` y `Guia=a,b,c` en tandas de 300; o `_id`, uno a uno) | `eliminarVariosDelBorrador()`, `exportarLote()`, `reintentarLimpieza()` |
| `PedidosInter` | GET proyectado (`campos=Numeropreenvio,Tienda,Transportadora,...`) | `getPedidosPrefetch()` (sin pipeline agregado — se quitó por lentitud en API Gateway) |
| `PedidosInter` | GET por número de guía | `buscarPedidosPorNumero()`, fallback del pistolero si no está en cache |
| `PedidosInter` | GET `$in` (`Numeropreenvio=a,b,c`) | `buscarPedidosPorGuias()`, batch de 300 para carga masiva |
| `Tienda` | GET | `getMapaTiendas()` → Ecosistema → [Tiendas] |
| `HistorialDespachos` | POST | `archivarLote()` |
| `HistorialDespachos` | GET con `pipeline` (`$match` por tienda, rango de fechas o `IdLote $in`; `$group` por `IdLote` con `$addToSet` de `Transportadora`) | `getResumenLotes(rango, idLotes?)` |
| `HistorialDespachos` | GET con `pipeline` (`$match` `Guia $in` + `$project` de `Guia`, `IdLote`, `NombreTienda`, `Transportadora`, `Fecha`, `FechaGeneracion`) | `buscarGuiasEnHistorial()` |
| `HistorialDespachos` | GET (`IdLote=...`) | `getGuiasDeLote()` |

---

### Flujo principal

```
ngOnInit() → store.iniciar()
  ├─► getInventario()          → _allRows
  ├─► getPedidosPrefetch()     → _pedidosCache (paralelo, no bloquea)
  └─► getMapaTiendas()         → _tiendaMap (paralelo)

Pistolero / escáner cámara → onGuiaEnter() → store.procesarGuia(guia)
  ├─► obtenerPedidos()  [cache-first, fallback buscarPedidosPorNumero]
  ├─► autorizados: solo las tiendas del usuario; si quedan varios paquetes distintos → «ambigua» y el usuario elige (diálogo)
  ├─► validarGuia()     [tienda → estado → duplicado]
  ├─► separarRelacionadas()  [histórico ANTES de guardar: si ya salió en una relación → aviso + «Ver relación», no se guarda]
  ├─► guardarVerificando() [POST; si falla o se pierde la respuesta, relee el inventario y no inserta a ciegas]
  └─► la fila aparece en pantalla solo cuando el guardado está confirmado

Carga masiva → store.validarLote(guias) → store.confirmarLote(validos)
  ├─► resuelve cache-first, batch de 300 (buscarPedidosPorGuias) para lo faltante
  ├─► validarGuia() por cada guía; un número con varios pedidos autorizados se rechaza («Escanéala sola para elegir cuál»)
  ├─► separarRelacionadas(): las ya relacionadas no se guardan; si el histórico no responde no se guarda nada y aparece «Reintentar»
  └─► confirmarLote() → guardarVerificando() + refrescarInventario(); devuelve las que no quedaron guardadas

Exportar PDF (pestaña "pendientes") → exportToPDF()
  ├─► fuente = seleccionadas.length ? seleccionadas : rowsFiltrados
  ├─► sin guías marcadas, bloquea si hay >1 tienda y no hay filtro de tienda
  ├─► separarRepetidos() y relacionesPrevias(): repetidas y ya relacionadas quedan fuera (no se borran)
  ├─► planearRelaciones() → aviso si salen varias relaciones o si algo queda fuera
  └─► por relación: prepararLote() → crearPdfDespacho() (Blob) → store.exportarLote(lote, originales)
        ├─► consulta otra vez el histórico: si alguna ya salió, no archiva
        ├─► POST a HistorialDespachos (IdLote, FechaGeneracion, DespachoGenerado:true)
        ├─► si el POST falla, comprueba qué quedó guardado con ese IdLote
        ├─► DELETE del borrador solo de lo guardado (una tanda a la vez)
        ├─► si quedó completo → descarga el PDF
        ├─► si no quedó completo → no descarga y se detiene; lo no guardado sigue en Pendientes
        └─► si falla la limpieza → pendientesDeLimpiar + aviso de reintento

Pestaña "Histórico" → cambiarTab('historico') → store.cargarLotes() (la primera vez, y de nuevo si se archivó algo después: `historicoDesactualizado`)
  ├─► getResumenLotes(rango) [pipeline $group sobre HistorialDespachos]
  ├─► filtros de ecosistema / tienda / transportadora client-side
  ├─► buscarGuiasHistorico() [modo Lote o Guía, ver abajo]
  ├─► abrirDetalleLote(idLote) → getGuiasDeLote(idLote)
  │     └─► exportarSubsetDeLote() [genera PDF, no archiva de nuevo]
  ├─► regenerarPdf(idLote) [en la lista, sin abrir detalle: solo regenera]
  └─► marcar lotes → "Unir lotes" → aviso de confirmación → exportarLotesSeleccionados()
```

---

### Histórico de lotes

Pestaña con la lista de PDF ya generados (un lote por fila). En PC es una tabla; en celular, tarjetas.

**Columnas:** fecha y hora de generación, `IdLote`, tienda, transportadora, guías, recaudo y acciones (descargar / regenerar PDF).

- **`IdLote`:** los lotes anteriores a diciembre 2026 no tienen la parte aleatoria y se leen igual; nada depende del formato. En pantalla se muestra en 1 a 3 líneas y, hasta 1340 px de ancho, el botón de descarga queda solo con el ícono.
- **Fecha y hora:** `formatearFechaHistorico()` (`23 jul 2026`) y `formatearHora()` (`3:45 p. m.`). Se formatean en **UTC** porque `fechaColombia()` ya guarda la hora de Colombia aunque el ISO termine en `Z`; convertirla otra vez restaría 5 horas más.
- **Transportadora:** etiqueta de color por `claseTransportadora()`, con los mismos colores del modal de creación de pedidos: Interrapidísimo azul, Envía rojo, Servientrega verde, TCC naranja, el resto gris.
- **Por página:** menú propio "Ver 10 / 25 / 50 / 100" (`OPCIONES_PAGE_SIZE_HISTORICO`). Existe uno para la lista de lotes y otro para el detalle del lote. En PC se abre hacia arriba (la barra está al pie de la tabla) y en celular como hoja inferior. Reemplaza al `<select>` nativo, cuya lista se salía de la pantalla en celular.

#### Filtros

Orden en pantalla: **Fecha, Ecosistema, Tienda, Transportadora**.

| Filtro | Dónde se aplica | Detalle |
|---|---|---|
| Fecha | Servidor (`getResumenLotes(rango)`) | Calendario propio. Un clic = un día; dos clics = rango (`RangoFechas`, inclusivo). El `$match` va de `desde T00:00:00.000Z` a `hasta T23:59:59.999Z` |
| Ecosistema | Cliente | Marca/desmarca todas las tiendas del ecosistema. La casilla queda a medias (`indeterminate`) si solo algunas están marcadas (`getEcoEstadoHistorico()` → `'all' \| 'some' \| 'none'`) |
| Tienda | Cliente | Multi-select con buscador. Solo aparece si hay más de una tienda en los lotes cargados |
| Transportadora | Cliente | Multi-select. El lote pasa si alguna de sus `Transportadoras` está elegida |

Las opciones de los menús usan la misma casilla propia de las tablas (`.despacho__check`: 18px, azul con ✓ al marcarla, rayita cuando está a medias) y la opción marcada se resalta en azul suave.

#### Buscador de guías (Lote | Guía)

Un solo campo con dos modos (`modoBusquedaGuias`). Cambiar de modo limpia la búsqueda anterior.

| Modo | Entrada | Resultado |
|---|---|---|
| **Lote** | Una o varias guías separadas por coma | La tabla muestra solo los lotes donde están esas guías. Arriba sale el aviso "Mostrando los lotes de las guías buscadas", con las **no encontradas** y el botón "Ver todos los lotes" |
| **Guía** | Una sola guía | Abre directo el detalle de su lote mostrando **solo esa guía** (`guiaDestacada`), con opción de ver todas. Si el número está en varios lotes, los muestra en la lista. Si se escriben varias, avisa "Busca una sola guía" |

- **Pegar desde Excel:** `onPegarGuias()` detecta saltos de línea o tabulaciones en lo pegado y convierte la columna en una lista separada por `, ` sin duplicados.
- **Búsqueda en todo el historial**, no solo en los lotes cargados: `store.buscarGuiasEnHistorico()` → `repository.buscarGuiasEnHistorial()` busca `Guia $in` con las guías como número **y** como texto (por documentos antiguos) y respeta las tiendas asignadas. La guía puede volver como Int64 extendido (`{ $numberLong }`), por eso se normaliza con `guiaKey()`.
- Con los `IdLote` encontrados, `store.mostrarLotesDeBusqueda()` llama a `getResumenLotes(null, idLotes)` y guarda el resultado en `_lotesBusquedaGuias`, que reemplaza la lista mientras la búsqueda esté activa. Los filtros de tienda/transportadora siguen aplicando encima.

#### Unir lotes

1. Se marcan uno o varios lotes con la casilla (también "seleccionar los de esta página").
2. Debajo de los filtros aparece una **franja azul** con: "N lotes seleccionados", pastillas de Tiendas, Guías y Recaudo (`resumenLotesSeleccionados`), el enlace **Quitar selección** y el botón **Unir lotes**.
3. Al pulsar Unir lotes se abre un **aviso de confirmación propio** (no SweetAlert), con los mismos datos en un cuadro de tres columnas y los botones **Cancelar** / **Sí, unir lotes**. Se cierra con Esc, clic fuera o Cancelar. Su estilo sigue el aviso de salida del modal de direcciones, con acento azul.
4. `responderUnion(true)` → `exportarLotesSeleccionados()`: trae las guías de cada lote, las junta y genera el PDF en partes de `MAX_GUIAS_POR_RELACION` (si salen varios archivos, el aviso lo dice). **No archiva de nuevo ni crea un `IdLote` nuevo.** Un PDF que junta varios lotes no imprime `IdLote`; si trae solo parte de un lote, dice «copia parcial».

---

### Encabezado

Tarjeta blanca con:

- Ícono de camión, título y la etiqueta ámbar **"N guías pendientes"**.
- Botones Carga masiva, Limpiar y Exportar PDF, solo en el encabezado.
- Franja de **pasos ① Escanea o carga las guías → ② Revisa y filtra por tienda → ③ Exporta el PDF y entrégalo** (`#rd-pasos`). **Solo en PC**: en celular se oculta.

---

### Relación desde los flujos que generan guías

**Criterio de aceptación:** al terminar de generar una guía (uno a uno, masivo o cualquier otro flujo), poder generar la relación de despacho de esa guía con su número, sin pasar por esta pantalla.

Cada pantalla que crea guías tiene un botón **"Relación de despacho"**. Todos llaman al mismo servicio, `RelacionDesdeGeneracionService` (`helpers/relacion-desde-generacion.service.ts`), que hace lo mismo que **Exportar PDF** de este módulo y deja el lote en el **Histórico**.

#### Dónde está el botón

| Flujo | Pantalla | Dónde | De dónde saca las guías |
|---|---|---|---|
| Uno a uno | [Modal de creación de pedidos](../../../components/modal-creacion-pedidos.component.md) (Pedidos, vista clásica y **Aurora**) | Pie del modal, entre "Anterior" y "Finalizar", solo después de generar la guía | El número que devuelve `creacionGuia` |
| Masivo clásico | [Genera guías](../../tienda/pedidos-masivo/genera-guias/genera-guias.md) (Pedidos masivo → Genera guías) | Fila de botones, junto a "Exportar CSV": **"Relación de despacho (N)"** | Filas de la carga con número de guía (`NumeroPreenvio`). Se activa con una carga seleccionada |
| Masivo por pasos | Flujo masivo de guías → paso **Resultados** (`views/tienda/flujo-masivo-guias/steps/step-resultados`) | Panel "Aceptadas", en la misma fila que "Descargar Guías PDF" y "Exportar CSV" | Filas `Cargado` con número de guía de la tabla filtrada |
| Generar guías de Pedidos | [Modal Generar guías](../../../components/modal-generar-guias.component.md) ("Histórico Carga Pedidos", vista clásica y **Aurora**) | Fila de botones, junto a "Generar Guías" y "Ejecutar Validaciones" | Filas de la carga elegida con número de guía |

En **Aurora** solo hay dos puntos que crean guías ("Nuevo pedido" y "Generar guías"). Los dos usan los mismos componentes que la vista clásica, así que el botón funciona igual; solo cambia el estilo de la página.

En los flujos masivos la generación es **asíncrona** en el backend: el número de guía aparece después de "Refrescar Datos" (Genera guías), al recargar Resultados o al volver a abrir el modal Generar guías. Mientras no haya guías con número, el botón sale desactivado con "(0)".

#### Qué hace el servicio

`generar(guiasCrudas)` devuelve `true` si las guías quedaron con relación (nueva o de antes):

1. Quita repetidos y deja solo números de guía válidos (`/^\d+$/`, comparando con `guiaKey()`).
2. Busca en `HistorialDespachos` (`buscarGuiasEnHistorial`) las que **ya tienen relación** (mismo paquete): esas no se repiten y en el resumen sale su lote, fecha, tienda y transportadora.
3. Trae las guías desde `PedidosInter` (`buscarPedidosPorGuias`), de **200 en 200** (`GUIAS_POR_CONSULTA`).
4. Descarta las que todavía no aparecen en pedidos y las que ya avanzaron (tránsito, entregadas, canceladas), con la misma `validarEstadoGuia()` del módulo.
5. Reparte con `planearRelaciones()` (una o más por transportadora, de máximo `MAX_GUIAS_POR_RELACION`); si salen varias pide confirmación. Prepara cada PDF como `Blob` con `crearPdfDespacho()`.
6. Revisa otra vez el histórico y archiva con `archivarLote()`. **El PDF se descarga solo si quedó guardado completo.** Si la guía estaba en "Guías pendientes", sale de ahí. Si un archivado falla, no sigue con las siguientes y el resumen lo dice.
7. Muestra el resumen final.

| Colección | Uso |
|---|---|
| `PedidosInter` | Lectura (datos de cada guía) |
| `HistorialDespachos` | Lectura (¿ya tiene relación?) y escritura (lote nuevo) |
| `InventarioAdmision` | Borrado, solo si la guía estaba en Guías pendientes |

El PDF se arma en el navegador; no se sube nada a S3.

#### Resumen final

Alerta (`Swal`, 560 px) con estilos propios que usan los colores del tema (`--lg-*`), así que se ve bien en claro y en noche:

- Título según el caso: **"¡Relación de despacho lista!"**, **"Estas guías ya tenían relación"** o **"No se generó una relación nueva"**.
- Tres contadores: **Generadas** (verde), **Ya tenían** (azul) y **No entraron** (ámbar). Los que están en 0 se ven apagados.
- Una tarjeta por relación creada: tienda, `IdLote`, transportadoras (etiqueta naranja) y número de guías.
- Listas desplegables de "Ya tenían relación" (guía y lote) y "No entraron" (guía y motivo), hasta 8 filas cada una (`MAX_FILAS_RESUMEN`). Si no se creó ninguna relación, "No entraron" sale abierta.
- Pie: "Puedes volver a descargarlas en Logística → Relación de despacho → Histórico".

#### El botón y el aviso de nueva función

Los estilos son compartidos (`src/scss/lared/_aviso-relacion.scss`, `@include aviso.estilos`) para que los botones se vean igual en todos los flujos:

- **Color:** borde y texto con el color de acento de la marca (`--lg-acento`) sobre un fondo suave del mismo color, con ícono de camión (`.btn-relacion-flujo`). Sale de los tokens del tema, así que cambia solo entre noche y claro. El del modal uno a uno tiene diseño propio: camión en una cajita con el degradado de "Finalizar", texto en dos líneas ("Generar relación de despacho" / "PDF + Histórico"); al generar queda verde con ✓ "Relación generada".
- **Latido:** un anillo de luz cada 2,4 s mientras el botón está activo (desactivado no late).
- **Mensaje automático:** cada vez que aparecen guías nuevas, el mensaje de ayuda sale solo unos 4 s, sin pasar el mouse, y se oculta. Al pasar el mouse sale unos 3 s y se oculta aunque el mouse siga encima. Reemplaza el `title` nativo del navegador.
- **Etiqueta "Nuevo" y globo:** las **3 primeras veces** por navegador, o hasta que la persona use el botón o cierre el globo. El globo se quita solo a los 6 s. Lo controla `aviso-nueva-funcion.ts` con la clave `lg-aviso-relacion-despacho` en `localStorage` (`tomarAvisoRelacion()` / `terminarAvisoRelacion()`), así no depende del backend. En el modal uno a uno el globo sale al lado del botón para no tapar el número de guía; en celular solo queda la etiqueta.
- Con "reducir movimiento" no hay animaciones, pero los mensajes igual se ocultan solos.

---

### Helpers

Todo vive en `helpers/`, aparte del componente y la carpeta `models/`.

**`despacho.store.ts` — métodos públicos de `DespachoStore` no listados arriba:**

| Método | Qué hace |
|---|---|
| `iniciar()` | Dispara `getInventario()`, `getPedidosPrefetch()` y `getMapaTiendas()`; solo el inventario bloquea el loading, el resto corre en paralelo sin bloquear el render |
| `procesarGuia(guiaCruda, elegido?)` | Flujo del pistolero: `obtenerPedidos()` → filtra los autorizados (`paquetesDistintos`; varios → `ambigua`, y se vuelve a llamar con el pedido `elegido`) → `validarGuia()` → consulta el histórico (`relacionada` / `historial` si no responde) → `guardarVerificando()` → recién entonces agrega la fila. Resultados: `ok`, `duplicada`, `relacionada`, `ambigua`, `historial`, `error`, rechazos de negocio |
| `validarLote(guias)` | Flujo de la carga masiva: resuelve cache-first, batch de 300 (`buscarPedidosPorGuias`) para lo faltante, valida cada una con `validarGuia()` |
| `confirmarLote(registros)` | `guardarVerificando()` + `refrescarInventario()` de los válidos ya calculados por `validarLote()`. Devuelve los que **no** quedaron guardados, para reintentar sin duplicar |
| `separarRelacionadas(registros)` | Consulta el histórico y separa las nuevas de las ya relacionadas; lanza si el histórico no responde (nunca se asume «nueva») |
| `guardarVerificando(registros)` | POST de las guías; ante un fallo relee el inventario para saber cuáles sí quedaron. Si no puede comprobarlo, las marca como inciertas y el reintento comprueba antes de insertar |
| `eliminarVariosDelBorrador(registros)` | Borra por tienda + transportadora + guía; una copia repetida o un registro sin esos datos, por su `_id`. Devuelve lo que no pudo borrar |
| `exportarLote(lote, originales)` | Revisa el histórico, archiva el lote ya preparado y limpia el borrador; acumula `pendientesDeLimpiar` si la limpieza falla; si el archivado quedó a medias, quita de Pendientes solo lo guardado |
| `reintentarLimpieza()` | Reintenta el `DELETE` de `pendientesDeLimpiar()`, sin volver a archivar ni generar PDF |
| `cargarLotes()` / `setFechaHistorico(rango)` / `setPaginaHistorico()` / `setPageSizeHistorico(n)` | Estado del histórico: carga, filtro de fecha por día o rango (server-side), paginación y lotes por página (vuelve a la página 1) |
| `setTiendasHistorico()` / `setTransportadorasHistorico()` / `toggleEcosistemaHistorico(eco)` / `getEcoEstadoHistorico(eco)` | Filtros client-side del histórico |
| `buscarGuiasEnHistorico(guias)` | Devuelve `{ lotesPorGuia, noEncontradas }` buscando en todo `HistorialDespachos` |
| `mostrarLotesDeBusqueda(idLotes)` / `limpiarBusquedaGuias()` | Activa o quita la lista de lotes de la búsqueda |
| `getGuiasDeLote(idLote)` | Delegado directo a `repository.getGuiasDeLote()`, usado por `regenerarPdf()`, por el detalle de lote y por Unir lotes |
| `obtenerPedidos(guia)` (privado) | Cache-first: si `guiaKey(guia)` está en `_pedidosCache` y el prefetch ya terminó, devuelve todos sus pedidos; si no, cae a `repository.buscarPedidosPorNumero()` y los agrega al cache |

**`despacho.repository.ts` — capa HTTP, sin lógica de negocio:**

| Método | Colección/operación |
|---|---|
| `getPedidosPrefetch()` | GET `PedidosInter` proyectado (`campos=...`), filtrado por tienda asignada. Sin pipeline agregado |
| `buscarPedidosPorNumero(guia)` | GET `PedidosInter` por `Numeropreenvio`; devuelve **todos** los pedidos con ese número (ya no se toma el primero) |
| `buscarPedidosPorGuias(guias)` | GET `PedidosInter` con `Numeropreenvio=a,b,c` (`$in` en backend) |
| `getMapaTiendas()` | GET `Tienda` → agrupa por `Ecosistema` en memoria |
| `getInventario()` / `insertarRegistros()` / `eliminarRegistrosTolerante()` | CRUD sobre `InventarioAdmision` |
| `archivarLote(guias, originales)` | POST `HistorialDespachos` + `eliminarRegistrosTolerante()`. Si el POST falla, pregunta al histórico qué quedó con ese `IdLote` y lanza `ErrorArchivado` si no está completo |
| `getResumenLotes(rango, idLotes?)` | GET `HistorialDespachos` con `pipeline`: `$match` (tiendas, rango de `FechaGeneracion` y/o `IdLote $in`) → `$group` por `IdLote` (`$first` de `NombreTienda`/`FechaGeneracion`, `$addToSet` de `NombreTienda` en `Tiendas`, `$sum` de guías/recaudo, `$addToSet` de `Transportadora`), stages en base64 |
| `buscarGuiasEnHistorial(guias)` | GET `HistorialDespachos` con `pipeline` `$match` `Guia $in` (número y texto) + `$project` (guía, lote, tienda, transportadora y fechas), en consultas de 150 guías (el filtro viaja en la URL) |
| `getGuiasDeLote(idLote)` | GET `HistorialDespachos` filtrado por `IdLote` y por las tiendas del usuario. Si el lote es de varias tiendas y le faltan guías, las marca `CopiaParcial` |

**Generación del PDF** (en el navegador, sin llamadas al API):

| Función | Archivo | Qué hace |
|---|---|---|
| `generarPdfDespacho(registros, alAvanzar?)` | `despacho-pdf.helper.ts` | Genera y descarga `RelacionDespacho_<tienda o Variastiendas>_<transportadora>_<fecha>_<hora>.pdf` |
| `crearPdfDespacho(registros, alAvanzar?)` | `despacho-pdf.helper.ts` | El mismo PDF como `Blob` más su nombre, sin descargar. Carga los recursos y dibuja en un Web Worker |
| `construirDocumentoDespacho(registros)` | `despacho-pdf.documento.ts` | Carga los recursos y dibuja en el hilo actual (pruebas). `dibujarRelacion()` es la parte que corre en el Worker |
| `dibujarBloqueFirmas(doc, y)` (privado) | `despacho-pdf.documento.ts` | Las dos firmas y la placa. Se dibuja una vez por transportadora |
| `cargarRecursos(registros)` | `despacho-pdf.recursos.ts` | Roboto desde `assets/fonts/roboto/`, ícono y logos como PNG |
| `imagenDeTexto()` | `despacho-pdf.recursos.ts` | Dibuja como imagen el texto que la fuente no cubre |

**Cómo se arma:**

- El texto es texto real del PDF y los códigos `CODE128` son rectángulos; no se captura la pantalla.
- Cada transportadora empieza hoja, con sus tarjetas de resumen, «Página k de n» y su bloque de firmas.
- Una fila no se parte entre hojas, salvo que sea más alta que una hoja completa; en ese caso el código sale una sola vez.
- El bloque de firmas nunca queda solo: si pasa, se rehacen solo las últimas hojas de esa transportadora para que la última guía pase con él.
- El dibujo corre en un **Web Worker** (la pantalla no se congela). Los logos y la fuente se descargan antes en la página. Si el navegador no puede usar Worker u `OffscreenCanvas`, se dibuja en la página.
- La fuente incrustada es Roboto latino (cubre el español). Lo que no cubre (emojis, otros alfabetos) se dibuja como imagen con las fuentes del navegador: se ve completo, pero ese texto no se puede buscar ni copiar.
- Si la fuente no se puede descargar, la generación falla y no se archiva el lote.

**Logos de la cabecera (`LOGOS_TRANSPORTADORA`):**

| Transportadora | Archivo | Cómo se muestra |
|---|---|---|
| Servientrega | `servientrega-blanco.svg` | Tal cual (ya es blanco) |
| TCC | `tcc.svg` | Tal cual, a color (amarillo y rojo se leen bien sobre el azul) |
| Coordinadora | `coordinadora.svg` | Tal cual |
| Envía | `envia-eslogan.png` | **En blanco** (`blanco: true`), con el eslogan "pasión por lo que hacemos" |
| Interrapidísimo | `interrapidisimo.png` | Tal cual |
| D2E | `d2e.png` | Dentro de una **tarjeta blanca** (`tarjeta: true`), porque el PNG trae fondo blanco |

Todos están en `assets/logos/transportadoras/`. Si una transportadora no tiene logo, la cabecera muestra su nombre en texto.

> **Envía:** el PDF usa `envia-eslogan.png` (e y "envia" en rojo, eslogan en gris) y lo pasa a blanco al armarlo. No se usa `envia.png` porque su eslogan ya es blanco sobre transparente y al pasarlo a blanco desaparecía. El resto de la app usa su propio logo de Envía.

---

### Límite y capacidad

- El límite está en `MAX_GUIAS_POR_RELACION` (`despacho.rules.ts`), hoy **2.000** (lo confirmó Iker el 2026-12-21). Lo usan Exportar PDF, la generación desde otros flujos y Unir lotes.
- Sale **una relación por transportadora**, cada una con su PDF, su `IdLote`, sus totales y sus firmas; con más guías que el límite, varias. Una relación puede juntar varias tiendas (su `IdLote` dice `Variastiendas`).
- El generador se probó en local con datos ficticios hasta 3.000 guías por PDF. Con 2.000 guías de una transportadora sale un solo PDF y un solo lote; con 2.001 se propone dividirlas en 2.000 + 1. Falta medir en PRE el tiempo real del archivado con el API (un lote de 2.000 son 38 peticiones: 28 consultas al Histórico, 1 guardado de 0,8 MB y 8 borrados).
- La selección de la tabla usa un índice por clave (`IndiceDePaquetes`, en `despacho.rules.ts`) y identifica cada fila como siempre: por `_id`, o por guía, transportadora y tienda. Con 2.000 guías marcadas, cada refresco de pantalla cuesta unos 4 a 7 ms más que sin selección (antes, 26 a 58 ms y crecía con el cuadrado).

### Integridad del archivado

**Qué es un paquete.** Guía + transportadora + tienda (`clavePaquete`). Así se compara, se busca y se borra: el mismo número en otra tienda no se toca.

| Caso | Qué hace |
|---|---|
| Escanear una guía que ya está en Pendientes | Aviso breve; se conserva el registro original |
| Escanear o cargar una guía que ya está en el histórico | **No se guarda** en Pendientes (no se acumulan registros que no se pueden exportar). Aviso con guía, lote, fechas, tienda, transportadora y botón **Ver relación**. Una que ya estaba en Pendientes antes de la validación no se borra sola |
| El histórico no responde al escanear o cargar | No se guarda nada, se informa y se puede reintentar (en carga masiva, botón **Reintentar** sin volver a subir el archivo) |
| Falla el guardado de una guía | La fila no aparece en pantalla. Si la respuesta se perdió pero el registro sí se guardó, se detecta al releer el inventario y no se duplica |
| Mismo número de guía en varias tiendas o transportadoras | Nunca se toma un pedido al azar: el pistolero muestra los candidatos autorizados y el usuario elige; la carga masiva lo rechaza y pide escanearla sola |
| Exportar con guías ya relacionadas o repetidas | No entran; no se borra nada ni se cambia el pedido. Si no queda ninguna, no se genera PDF |
| Archivado a medias o sin confirmar | No se descarga el PDF; sale de Pendientes solo lo confirmado. Las guardadas quedan en el Histórico con su lote (el PDF se baja de ahí) y al reintentar sale solo lo que faltaba, en un lote nuevo, sin repetir lo guardado |
| Otro usuario archivó una guía mientras se dibujaba | No se archiva ni se descarga |

**Cómo se borra del borrador.** La Lambda genérica no entiende una lista de `_id` (`_id=a,b` no borra nada), por eso se filtra por `NombreTienda` + `Transportadora` + `Guia`. Por `_id`, de uno en uno, solo las copias repetidas y los registros sin tienda o transportadora. Si no hay cómo identificar el paquete, no se borra. **Nunca se envía un borrado sin filtro**: la Lambda borraría la colección completa.

**Redespacho:** pendiente de definir. Hoy una guía ya relacionada no entra en otra relación y no se vuelve a insertar en Pendientes; las que ya estaban allí no se eliminan solas.

**No lo resuelve el front:** dos usuarios que exporten las mismas guías en el mismo instante todavía pueden dejarlas en dos lotes (haría falta una validación en el backend).

---

### Bloqueo de export mezclado

Si hay guías marcadas, `exportToPDF()` usa exactamente esa selección, sin pedir el filtro de tiendas, y antes de archivar muestra cuántas van por transportadora y de cuántas tiendas. Si no hay ninguna marcada, la fuente son las filtradas; si contienen más de una tienda y no hay filtro de tienda (`tiendasFiltro.length === 0`), bloquea la operación con una alerta. Esto evita que un usuario con acceso a "Todas" las tiendas archive/exporte por error guías de una tienda que no es la que pretendía despachar. Si el usuario sí seleccionó tiendas en el multi-select, el export continúa y junta las tiendas elegidas: sale un PDF y un `IdLote` **por transportadora**.

### Tiendas dentro de una misma relación

Como una relación puede juntar varias tiendas, el Histórico filtra por las tiendas del usuario en la lista **y en el detalle y la descarga** (`getGuiasDeLote`), para que una tienda no vea los clientes de otra. La copia que descarga quien no ve todas las tiendas del lote dice «copia parcial». El filtro lo arma el front: el backend genérico no lo valida por su cuenta.

---

### Escaneo por cámara (mobile)

El botón `rd-scan-btn` solo es visible en `@media (max-width: 768px)`. Abre `<app-escaner-camara>` ([EscanerCamara](../../../components/escaner-camara.md)), un componente genérico y reutilizable que emite `(scanSuccess)` con el valor leído; ese evento se conecta directo a `onGuiaEnter()`, el mismo flujo que el pistolero de texto/USB.

---

### Tour guiado

`app-tour-guiado` es un componente genérico (`src/app/components/tour-guiado/`) reutilizado en varios módulos. Este módulo define 11 pasos en `tourSteps` y recorre las dos pestañas: cada paso abre su pestaña con `onBeforeStep` y al salir del último (`onLeaveStep`) vuelve a Pendientes.

| # | Id | Pestaña | Qué explica |
|---|---|---|---|
| 1 | `rd-pasos` | Pendientes | Los tres pasos del despacho |
| 2 | `rd-pistolero` | Pendientes | Pistolero / digitar guía + Enter |
| 3 | `rd-scan-btn` | Pendientes | Escanear con la cámara |
| 4 | `rd-btn-masiva` | Pendientes | Carga masiva |
| 5 | `rd-filtros` | Pendientes | Filtros |
| 6 | `rd-tabla` | Pendientes | Guías pendientes (y el 0 de Envía) |
| 7 | `rd-btn-pdf` | Pendientes | Exportar PDF |
| 8 | `rd-tabs` | Histórico | La pestaña Histórico |
| 9 | `rd-h-filtros` | Histórico | Filtros del histórico (fecha por día o rango) |
| 10 | `rd-h-buscador` | Histórico | Buscador Lote / Guía |
| 11 | `rd-h-tabla` | Histórico | Lotes, por página, PDF y Unir lotes |

Para los pasos del histórico se usa `mostrarHistoricoParaTour()` (privado), que cierra el detalle de lote si estaba abierto y abre la pestaña. El componente del tour omite los pasos cuyo elemento no existe o está oculto, salvo los que tienen `onBeforeStep` (ese elemento aparece después de cambiar de pestaña). El botón del tour (`.despacho__btn-tour`) se oculta en celular, donde además los pasos ①②③ no se ven.

---

### Responsive / mobile

Todo está en `styles/relacion-despacho.mobile.scss`, en tres cortes:

**Tablet (≤860px):** encabezado y barras en columna.

**Celular (≤768px):**

- La vista ocupa todo el ancho de la pantalla con `margin-inline: calc(50% - 50vw)` (sin márgenes negativos fijos), 14px a cada lado, sin relleno arriba y `overflow-x: clip` para que la página nunca se arrastre de lado. Separación de 18px entre bloques.
- **Sin cajas dentro de cajas:** barras y recuadros de tabla sin borde ni sombra; filtros y tarjetas van directo sobre el fondo.
- **Tablas → tarjetas** (`.despacho__cards` / `.despacho__item`) en las tres tablas: pendientes, lotes del histórico y detalle del lote. La casilla de selección va en la tarjeta.
- Encabezado: botones de 44px de alto, pasos ①②③ ocultos, botón del tour oculto.
- Filtros en **dos columnas** (42px de alto, texto a la izquierda y flecha o X a la derecha); el buscador de guías del histórico abajo, a todo el ancho.
- Pistolero y buscador con `flex: none` y 44px de alto (en la barra en columna `flex: 1` los encogía).
- Los menús (fecha, ecosistema, tienda, transportadora, "Ver N") pasan de panel flotante a **hoja inferior fija con fondo oscuro**. `z-index` de `20100` / `20050` para quedar por encima del sidebar del layout (`z-index: 20000`).
- Franja de Unir lotes en columna: texto, datos y botones a todo el ancho. El aviso de confirmación también tiene botones a todo el ancho.
- Barra inferior de la tabla en dos filas (información y "Ver N" arriba, paginador abajo); lo que solo sirve en PC lleva `.despacho__solo-pc`.

**≤400px:** ajustes de tamaño para celulares pequeños.

---

### Pruebas

167 pruebas (Karma + Jasmine):

| Archivo | Pruebas | Qué cubre |
|---|---|---|
| `helpers/despacho.rules.spec.ts` | 38 | Validaciones, `guiaKey`, 0 de Envía, ids de lote, división en relaciones, identidad del paquete e índice de selección |
| `helpers/despacho.store.spec.ts` | 40 | Histórico, archivado con fallos, paquetes repetidos, concurrencia, escaneo y guardado (relacionadas, histórico caído, guardado fallido o con respuesta perdida, varios pedidos con el mismo número) |
| `helpers/despacho.repository.spec.ts` | 18 | Pipelines, fallos al archivar y filtros de borrado |
| `helpers/despacho-pdf.helper.spec.ts` | 15 | Contenido del PDF, `IdLote`, firmas, caracteres especiales y Web Worker |
| `helpers/relacion-desde-generacion.service.spec.ts` | 7 | Varias relaciones, ya relacionadas, guardado a medias y doble clic |
| `helpers/resumen-guias.spec.ts` | 3 | Detalle de la relación anterior, botón «Ver relación» y botones visibles tras el aviso «Verificando…» |
| `components/carga-masiva/carga-masiva.component.spec.ts` | 8 | Resumen, ya relacionadas, histórico caído, reintento sin releer el archivo y el aviso («N guías leídas · M guardadas») |
| `relacion-despacho.component.spec.ts` | 38 | Búsqueda, generación de relaciones, duplicadas, cancelación, descarga, escaneo de una guía (ya relacionada, ambigua, error) y selección con filtros, páginas y guías repetidas |

`helpers/despacho.repository.fake.ts` es un repositorio falso **solo para las pruebas**: evita llamadas HTTP reales en los `should create`.

```bash
npx ng test --watch=false --browsers=ChromeHeadless --include="src/app/views/logistica/relacion-despacho/**/*.spec.ts"
```

---

### Historial de cambios

| Fecha | Cambio |
|---|---|
| 2026-07-03 | Creación del módulo original: pistolero, tabla, PDF agrupado por transportadora (arquitectura reemplazada) |
| 2026-07-27 | Reescritura sobre arquitectura Store/Repository/Rules, carga masiva vía Excel, cache-first de `PedidosInter`, escáner por cámara, pestaña de histórico agrupado por lote con detalle y regeneración de PDF |
| 2026-10-26 | Histórico con fecha y hora, rango de fechas, columna y filtro de transportadora, filtro de ecosistema, "Ver 10/25/50/100", buscador Lote/Guía en todo el historial, Unir lotes con confirmación. 0 inicial de Envía en tablas, PDF y código de barras; logo de Envía nuevo y logos del PDF en alta calidad. Encabezado nuevo con pasos, tour de 11 pasos por las dos pestañas, versión completa para celular, estilos en `styles/` y 58 pruebas |
| 2026-11-30 | Yadilton Torres: relación de despacho desde los flujos que generan guías (`RelacionDesdeGeneracionService`): botón en el modal uno a uno, Genera guías, Resultados del flujo por pasos y el modal Generar guías (vista clásica y Aurora), con aviso de nueva función y resumen final nuevo. PDF: logo de D2E en tarjeta, logo de Envía en blanco con eslogan y logos buscados sin tildes |
| 2026-12-19 | PDF vectorial: reemplaza la captura con `html2canvas` por dibujo directo con `jsPDF` y `jspdf-autotable`; salida como `Blob` |
| 2026-12-19 | Capacidad: límite en un solo sitio, división automática con aviso, PDF en Web Worker con barra de progreso y archivado verificado |

---

### Observaciones

- El PDF se genera con `jsPDF`, `jspdf-autotable` y `JsBarcode` (vectorial). Se divide en relaciones de máximo `MAX_GUIAS_POR_RELACION` guías (hoy 2.000).
- El PDF se prepara **antes** de archivar y se descarga **después**: si falla el dibujo no se archiva nada, y si falla el archivado no hay PDF.
- Si `exportarLote()` archiva correctamente pero el `DELETE` del borrador falla parcialmente, las guías quedan en `pendientesDeLimpiar()` y el usuario puede reintentar la limpieza sin volver a generar el PDF ni duplicar el archivado.
- El 0 de Envía no se guarda en la base de datos; si alguna vez se cambia cómo se guarda la guía, revisar `guiaParaMostrar()` para no poner el 0 dos veces (hoy ya lo evita: solo lo agrega si falta).
- El filtro de tiendas asignadas del buscador de guías se aplica en el frontend (en el `$match` que arma el repositorio); el backend genérico no lo valida por su cuenta.
- **Desde los flujos de generación**, una guía recién creada puede no estar todavía en `PedidosInter`; en ese caso sale en "No entraron" con el motivo *"Todavía no aparece en pedidos."* y no se genera PDF para ella. Basta con volver a intentarlo cuando aparezca.
- El servicio no valida `validarTiendaAsignada()`: las guías vienen de la misma pantalla donde el usuario las acaba de crear.
- **PreProd (2026-11-30):** la generación masiva rechaza las guías porque el backend no puede guardar la etiqueta en S3 (`putObject` → `bucket-guias-inter-prod` / `bucket-guias-envia-prod` → *Access Denied*), aunque la transportadora sí crea la guía. Con TCC funciona. Es un permiso de AWS del backend, no del front.
- Antes de producción falta una prueba con un **usuario de tienda normal** (no uno con todos los roles) para confirmar que puede escribir en `HistorialDespachos`.
