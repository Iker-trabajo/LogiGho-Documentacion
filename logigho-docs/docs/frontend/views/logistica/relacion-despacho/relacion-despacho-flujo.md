# Diagrama de flujo: Relación de Despacho

```mermaid
flowchart TD
    A[Carga inicial: iniciar] --> A1[GET InventarioAdmision]
    A --> A2[Prefetch PedidosInter]
    A --> A3[Mapa Ecosistema-Tiendas]
    A1 --> B[Borrador en memoria]
    A2 --> C[Cache pedidos por guiaKey]
    A3 --> D[Filtros disponibles]

    B --> E{Entrada de guía}
    E -->|Pistolero texto/USB| F[onGuiaEnter]
    E -->|Escaner camara mobile| F

    F --> G[procesarGuia]
    G --> H{Pedido en cache?}
    H -->|Si| I[Usar cache]
    H -->|No| J[buscarPedidosPorNumero]
    I --> I2{Varios pedidos autorizados?}
    J --> I2
    I2 -->|Si| I3[El usuario elige el pedido]
    I2 -->|No| K[validarGuia]
    I3 --> K
    K -->|Tienda no asignada| K1[Rechazar]
    K -->|Estado avanzado| K2[Rechazar]
    K -->|Duplicada| K3[Rechazar]
    K -->|Valida| L0{Ya esta en el historico?}
    L0 -->|Si| L1[Aviso + Ver relacion, no se guarda]
    L0 -->|Historico no responde| L2[Aviso, no se guarda, se puede reintentar]
    L0 -->|No| M[POST InventarioAdmision verificado]
    M --> L[La fila aparece al confirmar el guardado]

    N[Carga masiva: subir Excel] --> O[Leer columna Guia]
    O --> P[store.validarLote]
    P --> Q{Guia en cache?}
    Q -->|Si| R[Resolver desde cache]
    Q -->|No| S[Batch de 300: buscarPedidosPorGuias]
    R --> T[validarGuia por cada una]
    S --> T
    T --> U[Lista de validos y rechazados]
    U --> U2[separarRelacionadas: las ya relacionadas no se guardan]
    U2 --> V[store.confirmarLote]
    V --> W[POST InventarioAdmision + refrescar]

    L --> X[Guias pendientes: pestaña Hoy]
    W --> X

    X --> Y[Buscador + filtros tienda/transportadora/ecosistema]
    Y --> Z[Seleccionar guias a exportar]
    Z --> AA[exportToPDF]
    AA --> AB{Sin guias marcadas, varias tiendas y sin filtro?}
    AB -->|Si| AC[Bloquear export]
    AB -->|No| AD[Agrupar por transportadora]
    AD --> AE[Dividir en chunks de 2.000]
    AE --> AF[generarPdfDespacho]
    AF --> AG[store.exportarLote]
    AG --> AH[POST HistorialDespachos con IdLote]
    AH --> AI[DELETE borrador]
    AI --> AJ{Limpieza fallo parcial?}
    AJ -->|Si| AK[idsPendientesDeLimpiar + aviso]
    AK --> AL[reintentarLimpieza]
    AJ -->|No| AM[Lote archivado]

    AN[Pestaña Historico] --> AO[cargarLotes: fecha por dia o rango]
    AO --> AP[Filtros client-side: ecosistema, tienda, transportadora]
    AP --> AQ[Ver detalle de lote]
    AQ --> AR[getGuiasDeLote]
    AR --> AS[Seleccionar subset]
    AS --> AT[exportarSubsetDeLote: PDF sin archivar]
    AP --> AU[regenerarPdf: PDF de lote completo]

    AN --> BA{Buscador de guias}
    BA -->|Modo Lote: una o varias| BB[buscarGuiasEnHistorial]
    BA -->|Modo Guia: una sola| BB
    BB --> BC{Encontradas?}
    BC -->|Ninguna| BD[Aviso: no encontradas]
    BC -->|Modo Lote| BE[mostrarLotesDeBusqueda + aviso de no encontradas]
    BE --> AP
    BC -->|Modo Guia| BF[Abrir detalle del lote con solo esa guia]
    BF --> AR

    AP --> CA[Marcar varios lotes]
    CA --> CB[Franja: resumen + Unir lotes]
    CB --> CC{Aviso de confirmacion}
    CC -->|Cancelar / Esc| CA
    CC -->|Si, unir lotes| CD[getGuiasDeLote de cada lote]
    CD --> CE[generarPdfDespacho por partes: PDF sin archivar]
```

## Relación desde los flujos que generan guías

Mismo resultado que **Exportar PDF** (PDF por transportadora + lote en `HistorialDespachos`), pero disparado desde la pantalla donde se creó la guía. Ver [Relación desde los flujos que generan guías](relacion-despacho.md#relacion-desde-los-flujos-que-generan-guias).

```mermaid
flowchart TD
    A1[Modal uno a uno: guía creada] --> B[Botón Relación de despacho]
    A2[Genera guías: carga con NumeroPreenvio] --> B
    A3[Flujo por pasos: Resultados, aceptadas Cargado] --> B
    A4[Modal Generar guías: carga con número] --> B

    B --> C[RelacionDesdeGeneracionService.generar]
    C --> D[Quitar repetidos y dejar solo números]
    D --> E[buscarGuiasEnHistorial de 200 en 200]
    E --> F{Ya tiene relación?}
    F -->|Si| F1[Ya tenían: no se repite]
    F -->|No| G[buscarPedidosPorGuias de 200 en 200]
    G --> H{Está en PedidosInter?}
    H -->|No| H1[No entraron: todavía no aparece en pedidos]
    H -->|Si| I{validarEstadoGuia}
    I -->|Estado avanzado| I1[No entraron: motivo del estado]
    I -->|Válida| J[Agrupar por transportadora, chunks de 2.000]
    J --> K[generarPdfDespacho]
    K --> L[archivarLote: POST HistorialDespachos con IdLote]
    L --> M[DELETE en InventarioAdmision si estaba pendiente]
    M --> N[Resumen: Generadas / Ya tenían / No entraron]
    F1 --> N
    H1 --> N
    I1 --> N
```
