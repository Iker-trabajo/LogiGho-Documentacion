## Autor: Yadilton Torres

Fecha creacion: 2026-11-24

Estado: preprod

## Componente: Cobertura por tienda

**Selector:** `app-cobertura-costos`
**Ubicación:** `components/cobertura-costos/`
**Tests:** `cobertura-costos.component.spec.ts`
**Lógica:** [cobertura.helper](../helpers/cobertura-helper.md)

---

## ¿Qué hace?

Pestaña de **consulta**: responde «¿qué tiendas tienen todos sus costos y a cuáles les falta algo?» y en qué [categoría](categorias-costos.md) está cada una. Solo guarda si se aprueba o actualiza la categoría de una tienda, en la ventana [Aplicar categoría](aplicar-categoria.md).

Cada tienda necesita **8 costos activos**: entrega y devolución en Interrapidísimo (10001), Envía (10002), Servientrega (10004) y D2E (10005). TCC no entra porque liquida con el motor Dinámico.

- Un costo **inactivo** cuenta como faltante.
- Las **tarifas genéricas** (`IdTienda 00000`) no cuentan para ninguna tienda.
- Los Id se comparan como texto.

---

## Qué consulta

Al abrir y con ↻ (en paralelo):

| Colección | Para qué |
|---|---|
| `Tienda` | Lista de tiendas (activas e inactivas) |
| `CostosTransporteTienda` | Los costos |
| `Transportadora` | Ids y logos de las 4 transportadoras |
| `CategoriasCostosTransporte` | Categoría de cada tienda |

Lee **todas las páginas** de cada colección. Si alguna consulta falla, muestra «No se pudo cargar la cobertura de costos. Intenta de nuevo.». Si solo fallan las categorías, la cobertura se muestra completa, sin la columna ni el filtro de categoría.

---

## Partes de la pantalla

| Parte | Comportamiento |
|---|---|
| **Tarjetas de transportadora** | Logo, estado, barra (completas / solo una / sin costos) y números. Un clic filtra la tabla por esa transportadora |
| **Barra de filtros** | Buscador (lupa en trazo, como los demás módulos), segmentado Activas / Inactivas / Todas y 3 listas propias: Categoría, Transportadora y Cobertura, en el mismo orden de las columnas. Una sola lista abierta a la vez; se cierran con clic afuera, Esc o al elegir. «✕ Limpiar» siempre ocupa su lugar (solo se oculta) para que nada se mueva. Todo en una sola fila en computador |
| **Buscador** | Nombre o Id, sin importar las tildes. Al pegar una columna de Id desde Excel se unen con comas y cada Id se busca **exacto**. La ayuda sale hacia arriba al pasar el mouse |
| **Leyenda** | E = entrega, D = devolución; íconos ✓ activo, – inactivo, ✕ sin costo, y «Registrado más de una vez» |
| **Tabla** | Cabecera azul de una fila. Columna **Categoría** (ver abajo). Por transportadora: barrita de 2 partes (E \| D) y debajo los íconos. Columna «Resultado» (ej. «3/8 Le faltan 5») y botón **Ver ›** |
| **Aviso de cabecera** | Al pasar el mouse por el nombre de una transportadora: qué se necesita, cómo leer las casillas y la situación de hoy con números. En **Categoría**: qué es y qué significa cada color. Flota por encima de la página sin ocupar espacio (ver [appAvisoCabecera](../directives/aviso-cabecera-directive.md)) |
| **Detalle** | Panel lateral derecho que se agranda arrastrando; se cierra con ✕, Esc o clic afuera. Muestra los valores de cada costo, los duplicados y la categoría de la tienda, con **Revisar y aprobar** o **Revisar y actualizar** si hace falta |
| **Tarifas genéricas** | Sección plegable (ver abajo) |
| **Paginación** | `app-pie-paginacion modo="lista"`, sin scroll interno: la tabla mide lo que miden sus filas |
| **Exportar Excel** | En la cabecera de la vista, con el número de tiendas que salen. Trae lo que dejan los filtros (ver [Excel de Cobertura](../helpers/exportar-cobertura-helper.md)) |

---

## Filtros

| Filtro | Opciones |
|---|---|
| Tiendas | Activas (al abrir), Inactivas o Todas |
| Categoría | Todas, Por aprobar, Sin categoría y cada categoría. «Por aprobar» busca en **todas** las tiendas: una inactiva también puede estar esperando |
| Transportadora | Todas, Solo activas, Solo inactivas (solo si hay de las dos) o una transportadora |
| Cobertura | Todas, les falta algo, parciales, sin ningún costo o completas |

Tiendas, Categoría y Cobertura dicen al lado de cada opción **cuántas tiendas quedan** al elegirla, con los demás filtros como están. «Ver tiendas» (Categorías) y «Ver tiendas por aprobar» (Costos registrados) abren esta pestaña ya filtrada.

---

## Columna Categoría

Una etiqueta centrada con el nombre; **el color dice cómo está** (`estadoCategoria`):

| Color | Estado | Al tocarla |
|---|---|---|
| Verde | Aprobada: los costos de la tienda son los de su categoría | — |
| Amarillo | Por aprobar: la puso Comercial | Abre **Aprobar categoría** |
| Rojo | Valores distintos: algún costo ya no es el de su categoría | Abre **Actualizar tiendas con su categoría** |
| Texto gris | Sin categoría | — |

Un nombre largo baja a un segundo renglón; si no cabe, termina en «…» y se lee completo al pasar el mouse. El estado también va escrito para los lectores de pantalla.

---

## Tarifas genéricas

Lista los registros con `IdTienda 00000` tal como están y marca lo que les falta: Completo, Sin IdTransportadora, Sin EstadoGuia o Transportadora no reconocida. Muestra los contadores «N registros» y «N por revisar».

Al 2026-11-20 había 5 por revisar (dato, no código):

- Servientrega: falta `IdTransportadora 10004` y `EstadoGuia`.
- «Generico»: no tiene transportadora.
- «D2»: probablemente es D2E (10005).

---

## Celular

`styles/cobertura-costos.mobile.scss`, cargado de último:

- Tarjetas de transportadora en fila deslizable.
- Buscador a todo el ancho y botón **☰ Filtros [n]** a todo el ancho (el ↻ está en la cabecera de la vista).
- Filtros en hoja a pantalla completa, por encima de la cabecera del sitio: secciones en tarjetas blancas, fichas, «Limpiar» y «Ver N tiendas».
- Leyenda en tarjeta: explicación arriba e íconos en 2×2. «Pasa el mouse…» se oculta.
- Cada tienda es una tarjeta con su categoría y las 4 transportadoras en 2×2. Como no hay mouse para ver la explicación, el estado de la categoría se lee debajo del nombre.
- Las tarjetas de transportadora no cambian de alto al filtrar: sin resultados queda una barra gris.

---

## Pruebas

`cobertura-costos.component.spec.ts` (servicios falsos):

- Se crea.
- Solo consulta (tiendas, costos, transportadoras y categorías): no guarda nada.
- Si la consulta falla, muestra el aviso y deja de cargar.
- «Por aprobar» encuentra también las tiendas inactivas.
- Elegir una transportadora quita el filtro por estado: siempre queda alguna columna.
- Busca sin importar las tildes y cuenta por estado.
