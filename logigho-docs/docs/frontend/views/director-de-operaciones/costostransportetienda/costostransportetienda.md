## Autor: Yadilton Torres

Fecha creacion: 2026-11-24

Estado: preprod

Tipo: vista

# Costos Transporte Tienda

**Selector:** `app-costostransportetienda`
**Ubicación:** `src/app/views/director-de-operaciones/costostransportetienda`
**Ruta:** `/app/director-de-operaciones/costostransportetienda` (también desde CEO)
**Rama:** `feature/costos-transporte-tienda`

---

## ¿Qué hace?

Es la pantalla del sistema **legacy** de tarifas: cuánto se le cobra a cada tienda por transportadora, en entrega y en devolución (6 fletes en pesos y 3 porcentajes). Las transportadoras que liquidan con el motor Legacy (Interrapidísimo, Envía, Servientrega, D2E) se configuran aquí; las del motor Dinámico van en [Costos Transportadora](../costos-transportadora/costos-transportadora.md).

Tiene tres pestañas, sin cambio de URL:

| Pestaña | Qué muestra |
|---|---|
| **Costos registrados** | Tabla de la colección `CostosTransporteTienda`, con buscador, selector de columnas, paginación y botón **Actualizar ›** por fila |
| **Cobertura por tienda** | Solo consulta: qué tiendas tienen sus 8 costos (entrega y devolución × 4 transportadoras) y cuáles les faltan. Ver [Cobertura](components/cobertura-costos.md) |
| **Categorías** | Plantillas de precios que se copian a las tiendas, y qué tiendas las usan. Ver [Categorías](components/categorias-costos.md) |

El botón ↻ de la cabecera recarga la pestaña que se está viendo. **+ Crear costo transporte tienda** abre el modal de crear (desde las otras pestañas, primero vuelve a Costos registrados). En Cobertura también sale **Exportar Excel** (ver [Excel de Cobertura](helpers/exportar-cobertura-helper.md)).

---

## Cómo se guarda un registro

Colección `CostosTransporteTienda`:

```json
{
  "Tienda": "GAME CENTER WORLD",
  "IdTienda": "157174",
  "FleteUrbano": 9520,
  "FleteRegional": 11200,
  "FleteNacional": 14700,
  "FleteReexpedido": 36750,
  "FleteNacionalMetropolitano": 14700,
  "FleteNacionalMunicipal": 14700,
  "PorcentajeKiloAdicional": 35,
  "PorcentajeRecaudo": 4,
  "PorcentajeSeguro": 2.5,
  "Estado": "ACTIVO",
  "Transportadora": "Envia",
  "IdTransportadora": "10002",
  "EstadoGuia": "DEVOLUCION",
  "FechaCreacion": "2026-11-20"
}
```

- Los **fletes** son pesos enteros, sin puntos ni comas.
- Los **porcentajes** pueden llevar decimal con punto (`2.5`).
- `IdTienda` e `IdTransportadora` son texto. Se comparan siempre como texto.
- La llave de un costo es **tienda + transportadora + tipo de guía** (no puede repetirse).
- La categoría **no se guarda aquí**: va en la tienda (ver [Categoría de una tienda](../../../core/categoria-tienda.md)). Estos son siempre los precios reales.

---

## Categorías en Costos registrados

- **Asignar categoría**, al lado del buscador, abre la [ventana de asignar](components/aplicar-categoria.md).
- Debajo del nombre de cada tienda sale su categoría. Si está **por aprobar** o tiene **valores distintos**, la etiqueta se puede tocar y abre la ventana que corresponde.
- Encima de la tabla salen dos avisos, solo si hay algo: «Tiendas con una categoría por aprobar: N.» (**Ver tiendas por aprobar** abre Cobertura con ese filtro) y «Tiendas con valores distintos a los de su categoría: N.» (**Revisar y actualizar**).
- Si las categorías no se pueden leer, la tabla funciona igual, sin nada de esto.

---

## Estructura de archivos

```
costostransportetienda/
├── costostransportetienda.component.ts / .html / .spec.ts
├── components/
│   ├── cobertura-costos/                   ← pestaña Cobertura
│   │   ├── cobertura-costos.component.ts / .html / .spec.ts
│   │   └── styles/cobertura-costos.scss + cobertura-categorias.scss + .mobile.scss
│   ├── categorias-costos/                  ← pestaña Categorías
│   ├── formulario-categoria/               ← ventana de crear y editar una categoría
│   └── aplicar-categoria/                  ← ventana de asignar, aprobar y actualizar
├── directives/aviso-cabecera.directive.ts + .spec.ts ← aviso de las cabeceras de Cobertura
├── helpers/
│   ├── avisos.helper.ts                    ← alertas de las categorías
│   ├── categorias.helper.ts + .spec.ts     ← reglas de las categorías
│   ├── categorias-costos.fake.ts           ← base falsa para las pruebas
│   ├── cobertura.helper.ts + .spec.ts      ← cálculo de cobertura
│   ├── crear-costo.rules.ts + .spec.ts     ← validaciones del modal de crear
│   ├── exportar-cobertura.helper.ts + .spec.ts ← Excel de Cobertura y búsqueda de varios Id
│   └── formato.helper.ts + .spec.ts        ← dinero, %, tipo de guía, búsqueda
├── models/costos-transporte.models.ts + categorias-costos.models.ts
├── services/categorias-costos.service.ts + .spec.ts ← datos compartidos y guardado de categorías
└── styles/costostransportetienda.scss + categorias-costos.scss (+ .mobile.scss de cada uno)
```

| Pieza | Documento |
|---|---|
| Cobertura por tienda | [cobertura-costos.md](components/cobertura-costos.md) |
| Categorías | [categorias-costos.md](components/categorias-costos.md) |
| Formulario de categoría | [formulario-categoria.md](components/formulario-categoria.md) |
| Asignar, aprobar y actualizar | [aplicar-categoria.md](components/aplicar-categoria.md) |
| Datos y guardado de categorías | [categorias-costos-service.md](services/categorias-costos-service.md) |
| Reglas de las categorías | [categorias-helper.md](helpers/categorias-helper.md) |
| Validaciones del modal de crear | [crear-costo-rules.md](helpers/crear-costo-rules.md) |
| Cálculo de cobertura | [cobertura-helper.md](helpers/cobertura-helper.md) |
| Excel de Cobertura | [exportar-cobertura-helper.md](helpers/exportar-cobertura-helper.md) |
| Aviso de las cabeceras | [aviso-cabecera-directive.md](directives/aviso-cabecera-directive.md) |
| Formatos | [formato-helper.md](helpers/formato-helper.md) |
| Modelos | [costos-transporte-models.md](modelos/costos-transporte-models.md) |

---

## Servicios y endpoints

| Servicio | Llamada | Cuándo |
|---|---|---|
| `ConsumoGenericoService.consultarGenerico` | `metodoGenerico?coleccion=Tienda&Estado=ACTIVO&Integracion=Interrapidisimo` | Al iniciar: tiendas para la lista del modal de crear |
| `ConsumoGenericoService.consultarGenerico` | `metodoGenerico?coleccion=Transportadora` | Al iniciar |
| `ConsumoGenericoService.consultarGenerico` | `metodoGenerico?coleccion=CostosTransporteTienda` | Al iniciar, al crear y con ↻ |
| `ConsumoGenericoService.insertarGenerico` | `metodoGenerico?coleccion=CostosTransporteTienda` | Al confirmar **Crear costo** (`createNewCost`) |
| `CategoriasCostosService` | `metodoGenerico?coleccion=CategoriasCostosTransporte` y `…=Tienda` | Al iniciar, con ↻ y al guardar una categoría o una asignación (ver [servicio](services/categorias-costos-service.md)) |
| `ActualizacionCamposComponent` → `updateCampos` | `metodoGenerico?coleccion=CostosTransporteTienda` | Al confirmar **Guardar cambios** en el modal de actualizar |

Las respuestas vienen comprimidas y se abren con `DecompressionService.decompressGzip`.

> El rediseño **no cambió** la lógica de envío: `onCreateOrModify`, `checkForDuplicateTienda`, `createNewCost`, `fetchTableData` y `updateCampos` siguen iguales. Lo nuevo solo revisa antes de llamar a esas funciones.

---

## Modal de crear

- Listas propias de **tienda** (con buscador por nombre o Id, ignora tildes y espacios de más) y **transportadora**. La lista de tiendas solo trae las que tienen integración con Interrapidísimo.
- Segmentados **Entrega / Devolución** y **Activo / Inactivo**.
- **Categoría** (opcional): llena los precios con los de la categoría para esa transportadora y tipo de guía. Se pueden corregir antes de crear. Solo llena este costo: **no** deja la tienda en la categoría (para eso está «Asignar categoría»). Si la categoría no tiene esa combinación, lo avisa y deja los campos vacíos.
- 6 fletes (`$`) y 3 porcentajes (`%`). Los campos arrancan vacíos; el ejemplo va en el título de cada sección. Los fletes muestran los puntos de miles mientras se escriben (`lgPesos`), pero se guarda el número.
- Errores debajo de cada campo y aviso rojo si el costo ya existe.
- Alertas `lg-swal`: «Revisa antes de crear» (lista de problemas), «¿Crear este costo?» (resumen) y «¿Salir sin crear?».
- Las reglas están en [crear-costo.rules](helpers/crear-costo-rules.md).

## Modal de actualizar

Usa el componente compartido `ActualizacionCamposComponent`. Su **modo mejorado** solo se activa cuando `nombremetodo` trae `coleccion=CostosTransporteTienda`; el resto de tablas que usan ese modal siguen igual.

- Cabecera con nombre de la tienda y pastillas (Id, transportadora, tipo, estado).
- Campos por secciones: Tienda y transportadora / Fletes / Porcentajes / Estado / Otros.
- El campo cambiado se marca «MODIFICADO» y el pie cuenta los cambios.
- «¿Guardar los cambios?» muestra *campo antes → ahora*; «¿Salir sin guardar?» deja el foco en «Seguir editando».
- Los grupos se arman una sola vez en `ngOnInit` (si se recalculan en cada tecla, Angular redibuja los campos y no deja escribir).

---

## Diseño

- Cabecera blanca con ícono, título, insignia «4 transportadoras» y descripción.
- Tabla propia (ya no usa `app-tables`): tienda con Id debajo, fletes en `$` con formato `es-CO`, porcentajes con `%`, estado en pastilla (Activo verde, Inactivo gris).
- Paginación con `app-pie-paginacion modo="lista"`: «Mostrar 10 ▾», números con saltos (`1 2 3 … 352`). 10 registros en computador y 5 en celular. Sin scroll interno.
- **Tema «La Red»:** la vista lleva `lg-vista-noche` y el modal `lg-noche`. Los colores usan tokens `--lg-*` con el color anterior como respaldo (`var(--lg-texto, #0f172a)`), así se ve bien en modo oscuro y en modo claro.
- **Experiencias:** en Aurora los azules del módulo pasan al verde lima y en Ámbar al naranja; Clásica conserva los suyos.
- **Idiomas:** textos en español, inglés y portugués (`directorops.costosTransporteTienda`, `coberturaCostos` y `categoriasCostos`).
- **Celular** (`styles/*.mobile.scss`, cortes 860 / 768 / 380 px): la tabla pasa a tarjetas, filtros en hoja a pantalla completa, modales a pantalla completa con controles de 44 px.
- Pesos de letra: solo 500, 600 y 700.

---

## Pruebas

| Archivo | Qué cubre |
|---|---|
| `costostransportetienda.component.spec.ts` | Con servicios falsos: consulta las mismas colecciones de siempre, formatos, validaciones, pegado, teclas, duplicado y ↻ |
| `helpers/crear-costo.rules.spec.ts` | Todas las reglas del modal de crear |
| `helpers/formato.helper.spec.ts` | Dinero, tipo de guía, títulos, búsqueda |
| `helpers/cobertura.helper.spec.ts` | Cálculo de cobertura (7 casos) |
| `helpers/categorias.helper.spec.ts` | Reglas de las categorías (16 casos) |
| `helpers/exportar-cobertura.helper.spec.ts` | Excel de Cobertura y búsqueda de varios Id |
| `services/categorias-costos.service.spec.ts` | Lectura, asignación y copia de precios (12 casos) |
| `components/cobertura-costos/cobertura-costos.component.spec.ts` | Solo consulta, filtros y aviso si falla |
| `components/categorias-costos/…`, `formulario-categoria/…` y `aplicar-categoria/…` | Las tres piezas de las categorías (22 casos) |
| `directives/aviso-cabecera.directive.spec.ts` | Dónde sale el aviso y que no cambia el alto de la página |

El módulo tiene **107 pruebas**. Última corrida (2026-12-14), junto con Panel comercial, Logi y `categoria-tienda`: **275 de 275 en verde**; faltan por correr las 4 de `aviso-cabecera`, que se agregaron después.

```bash
npx ng test --watch=false --browsers=ChromeHeadlessCI \
  --include='src/app/views/director-de-operaciones/costostransportetienda/**/*.spec.ts'
```

---

## Pendientes

- Al crear, el mensaje original dice «Pago creado exitosamente» (es lógica vieja; no se cambió).
- `fetchTableData()` se llama dos veces al crear (lógica vieja).
- Datos: 5 tarifas genéricas (`IdTienda 00000`) incompletas; ver [Cobertura](components/cobertura-costos.md#tarifas-genericas).
- Faltan los costos de D2E por tienda.
- Categorías: probar en PreProd, y que el backend valide que Comercial no escriba en `CostosTransporteTienda`.
