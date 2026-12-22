---

## Autor: Adalberto González

Fecha creación: 2026-08-19  
Estado: producción  
Tipo: componente

# Componente: ModalCreacionPedidosComponent

**Selector:** `app-modal-creacion-pedidos` 
**Ubicación:** `src/app/components/modal-creacion-pedidos/modal-creacion-pedidos.component.ts`  
**Acceso:** Autenticado | usado desde las vistas de creación de pedidos

---

## ¿Qué hace?

Modal de 4 pasos para crear un pedido manual («Crear pedido 1 a 1»): elegir el cliente (se llena solo si ya compró), decir qué se envía (tienda, paquete y productos, o valor declarado sin productos), elegir la transportadora con su forma de cobro y confirmar para generar la guía. Es un componente grande y preexistente — esta doc no cubre cada paso en detalle, solo su estructura general, el rediseño del 1 a 1 y el punto donde se integra con Product HUB.

---

## Decoradores

| Decorador | Nombre | Tipo | Descripción |
|---|---|---|---|
| `@Input` | `isOpen` | `boolean` | Abre el modal y dispara `resetModalState()` al pasar a `true` |
| `@Output` | `closeEvent` | `EventEmitter<void>` | Emitido al cerrar el modal |
| `@Output` | `refreshDataEvent` | `EventEmitter<void>` | Emitido para que el padre recargue su listado |

---

## Pasos del modal

Desde el 2026-12-06 el orden es **Cliente → Qué envías → Transportadora → Confirmar** (antes: Productos → Envío → Cotización → Guía). Cambió el orden y la presentación; los controles, las validaciones y lo que se envía a `creacionGuia` son los mismos.

1. **Cliente** — extraído a [`PasoClienteComponent`](paso-cliente.md): quién recibe y dónde se entrega. Al escribir el teléfono o la cédula de alguien que ya compró se llenan sus datos, con las reglas de [`cliente-anterior.ts`](../core/cliente-anterior.md).
2. **Qué envías** — tienda, paquete (ciudad de origen, peso, medidas y valor declarado) y productos: catálogo paginado (24 por página) con búsqueda server-side, o modo "valor declarado" sin productos concretos. Si el cliente ya compró, se ofrece lo que pidió antes.
3. **Transportadora** — [`PasoCotizacionComponent`](paso-cotizacion.md). La cotización arranca sola al entrar al paso. Cotiza contra Interrapidísimo / Servientrega / Envía, con switch con/sin recaudo aplicando a las 3. En este mismo paso queda la forma de cobro de la guía (bloque «Transportadora y cobro»).
4. **Confirmar** — una fila por paso con «Editar», totales tipo recibo, nota para el mensajero y «Generar guía». La forma de pago que se envía se resuelve con [`reglas-modalidad-pago.ts`](../core/reglas-modalidad-pago.md) (Envía tiene la regla invertida respecto a Inter/Servientrega).

---

## Diseño del 1 a 1 (diciembre 2026)

Solo cambia la presentación. Lo que se envía a `creacionGuia` y las reglas de cobro no cambian.

**Cabecera y columnas**

- Los 4 pasos van en tarjetas en la misma fila del título. Un paso hecho muestra ✓ y un detalle corto (`detallePaso()`: el cliente, la tienda, la transportadora) y se puede abrir para corregirlo con `irAPaso()`, igual que el «Editar» del paso 4.
- Debajo, el trayecto origen → destino se llena mientras se escribe.
- Contenido a la izquierda y, a la derecha, el resumen siempre a la vista con las acciones. En celular el resumen baja al pie.

**Menos clics**

- Las validaciones ya no abren ventanas emergentes. `avisar()` recibe las mismas opciones que se le pasaban a `Swal.fire` (los textos no cambian) y las muestra como un aviso fijo (`avisoPaso`) junto al botón que lo provocó.
- `alEditarEnModal()` quita ese aviso en cuanto el usuario cambia cualquier dato: escucha `input` y `change` en todo el 1 a 1. Si sigue mal, «Continuar» lo vuelve a mostrar. Antes el aviso se quedaba pegado aunque ya estuviera arreglado.
- Enter avanza en los pasos 1 a 3 (`onEnterEnModal()`). En el 4 no: generar una guía es real y no debe salir por un Enter.
- La tienda se elige sola: la única del usuario, o la última con la que creó un pedido (`localStorage['logigho.crearPedido.ultimaTienda']`). La ciudad de origen sale del código DANE de la tienda y se puede cambiar.

**Campos**

- Las etiquetas con «Opcional» quedan alineadas con las demás (misma altura de etiqueta).
- Los ejemplos de los campos empiezan por «Ej:» y se ven en cursiva y más tenues, para que no parezcan datos ya llenos (`componentes.pasoCliente.telefonoPh`, `componentes.pasoCliente.correoPh`, `componentes.modalCreacionPedidos.direccionPh`).
- Las ciudades salen en una lista propia, `ListaCiudadesComponent` (antes `<datalist>`). Muestra primero las ciudades que empiezan por lo escrito, sin importar tildes, y guarda en el control el mismo texto de siempre ("DEPARTAMENTO - CIUDAD").

**Transportadora y cobro (paso 3)**

- El switch de cobro de la guía (antes bloque aparte del paso 4) va dentro de `app-paso-cotizacion` por proyección (`[cobroSwitch]`). El resumen de lo que hace la forma de cobro elegida va debajo de las transportadoras (`[cobroResumen]`).
- Aviso **«Atención con la modalidad de pago»** (`formaCobroNoCoincide`): sale solo cuando la forma de cobro de la guía es distinta a la que se usó para cotizar, y se quita solo cuando vuelven a coincidir. La regla vive en `cobroDistintoAlCotizado()` de [reglas-modalidad-pago.ts](../core/reglas-modalidad-pago.md).

**Al generar la guía**

- Al dar «Generar guía» el 1 a 1 se oculta y sale la ventana **«Creando tu guía…»**: un camión, la transportadora («no cierres esta ventana»), una barra y tres fases (Datos, transportadora y Guía).
- Luego, el resultado en **dos columnas**:
    - Izquierda, en el color de la transportadora: check dibujado con un confeti leve, número de guía con «Copiar», «Pedido creado y guía lista.» y el botón de la relación de despacho.
    - Derecha: el detalle del pedido (para quién, qué va, quién lo lleva y si es con o sin recaudo, valor declarado y flete), «Descargar PDF de la guía», «Crear otro pedido» y «Finalizar».
- Antes de generar se revisa al destinatario en su tienda (`resumenDestinatario` + `avisoDestinatario`, máximo 8 s; si la consulta falla no frena la guía):
    - **bloqueado:** aviso *«Este cliente está bloqueado»* con quién, cuándo y el motivo. Quien puede desbloquear en esa tienda ve **«Desbloquear y crear la guía»** (motivo opcional) o **«Cambiar destinatario»**; quien no, solo **«Entendido»** y la guía no se crea;
    - **en rojo:** aviso *«Cliente con muchas devoluciones»* con el % y **«Crear la guía igual»** o cancelar.
    - Ver [Avisos al crear guías](../core/aviso-clientes.md) y [Mis clientes](../views/tienda/mis-clientes/mis-clientes.md).
- «Crear otro pedido» (`crearOtroPedido()`) recarga el listado y deja el modal listo para otro pedido con la misma tienda.
- Logi celebra con `logi.celebrar('¡Guía lista!')`. Si la guía no se puede crear, `logi.falloGuia(guiaError)` hace que Logi diga el mismo error que se ve en la ventana. Ver [Logi](logi/logi.md#solo-habla-si-falla-la-guia).
- El confeti, el check y las entradas respetan "reducir movimiento".

---

## Relación de despacho después de generar la guía (paso 4)

Cuando la guía queda creada, el resultado muestra el botón **"Generar relación de despacho"** en la columna de la guía, debajo de «Pedido creado y guía lista.» (antes iba en el pie del modal, entre "Anterior" y "Finalizar"). Genera el PDF de la relación de despacho de esa guía y la guarda en el Histórico, con el servicio compartido `RelacionDesdeGeneracionService`. Ver [Relación desde los flujos que generan guías](../views/logistica/relacion-despacho/relacion-despacho.md#relacion-desde-los-flujos-que-generan-guias).

Es el mismo modal en Pedidos de la vista clásica y de **Aurora**, así que el botón funciona igual en los dos.

| Propiedad / método | Qué hace |
|---|---|
| `generandoRelacion` | Mientras genera: el camión se mueve y dice "Generando…"; el modal no se cierra |
| `relacionGenerada` | La guía ya tiene relación (nueva o de antes): el botón queda verde con ✓ "Relación generada" |
| `brilloRelacion` / `avisoRelacionNuevo` | Latido y mensaje automático al generarse la guía; etiqueta «Nuevo» y globo las primeras veces |
| `generarRelacionDespacho()` | `generar([numeroGuia])` con el número que devolvió `creacionGuia` |
| `activarAvisoRelacion()` (privado) | Enciende el botón cada vez que queda lista una guía nueva |
| `cerrarAvisoRelacion()` | Cierra el globo de «Nuevo» y no lo vuelve a mostrar |

Diseño: fondo del tema con borde y texto en el color de acento, camión en una cajita con el degradado de "Finalizar" y dos líneas ("Generar relación de despacho" / "PDF + Histórico"). Entra subiendo con un fundido, late con un anillo de luz y, con el mouse encima, el camión avanza con rayitas de velocidad. El globo de «Nuevo» y el mensaje de ayuda salen **debajo** del botón, con la flecha hacia arriba, para no tapar el número de guía ni «Copiar». En celular solo queda la etiqueta. Respeta "reducir movimiento".

---

## PDF de la guía

«Descargar PDF de la guía» (`descargarPdfGuia()`) pide el PDF al mismo servicio que la exportación de guías: `getMultiObject` sobre el bucket de la transportadora. El bucket y el cuerpo de la petición salen de `guia-pdf.ts` (`bucketDeGuias()` y `solicitudPdfGuia()`). La pestaña se abre dentro del clic, para que el navegador no la bloquee, y la URL llega después.

Si el PDF no se puede traer, la guía **sí quedó creada**. En lugar de una línea roja, sale un aviso amable (`pdf-aviso`):

| Caso | Título | Mensaje (`errorPdf`) |
|---|---|---|
| La transportadora todavía no deja el archivo (lo más común con una guía recién creada) | «No pudimos traer el PDF todavía» | `pdfGuiaNoLista`: la transportadora aún está preparando el documento; intentar de nuevo en unos minutos |
| Transportadora sin bucket conocido | «No pudimos traer el PDF todavía» | `pdfGuiaSinTransportadora`: no deja descargar el PDF desde aquí; más tarde está en la exportación de guías |

El aviso usa los colores de alerta del tema, un reloj de arena, una «×» para cerrarlo y `aria-live="polite"`. Entra con una animación corta que respeta "reducir movimiento". Sale igual en la versión clásica y en Aurora, porque Aurora hereda `errorPdf` y `descargarPdfGuia()`.

---

## Versión Aurora (`NuevoPedidoAuroraComponent`)

**Ubicación:** `src/app/components/modal-creacion-pedidos/experiencias/aurora/`

En la experiencia Aurora, Pedidos muestra el 1 a 1 como **una página propia** en el lugar de la lista, no como modal. La lista solo se oculta (`[hidden]`), así sus filtros y la tabla conservan su estado.

- `NuevoPedidoAuroraComponent` **extiende** `ModalCreacionPedidosComponent`. Solo pinta y ordena; hereda formularios, catálogo, carrito, autollenado del cliente, validaciones, cotización y `generarGuia()` (mismo payload y mismo servicio). La versión clásica no cambia.
- Una sola pantalla sin pasos: productos, paquete, cliente, método de pago y transportadora a la izquierda, y el resumen con «Crear pedido» a la derecha. Piezas propias: `ClienteAuroraComponent`, `CotizacionAuroraComponent` y `_campos-aurora.scss`.
- La cotización arranca sola cuando ya se conocen tienda, productos, ciudades y paquete, y se repite si alguno cambia. `ngDoCheck` compara una firma corta de esos datos y cotiza tras una pausa breve.
- «Método de pago» mueve a la vez la forma de cobro de la guía y la de la cotización, así nunca quedan distintas.
- «Crear pedido» corre las validaciones de los cuatro pasos en orden y genera la guía.
- Resultado «¡Pedido creado y guía generada!»: el PDF es un botón pequeño **junto a «Copiar»**, en la fila del número. El aviso del PDF sale debajo de esa fila. «Relación de despacho» ocupa todo el ancho, con ícono de camión.

---

## Visibilidad de productos en el catálogo (paso 1)

El catálogo no muestra todos los productos del sistema — filtra según quién está viendo. La regla, aplicada tanto en memoria (`esProductoVisibleParaUsuario`) como en el pipeline Mongo que trae la página (`construirPipelineProductos`):

1. Usuario con tienda `"Todas"` → ve el catálogo completo, sin filtro.
2. Producto `perfilproducto: 'publico'` → visible para cualquiera.
3. Producto `perfilproducto: 'privado'` de una tienda asignada al usuario → visible.
4. **Producto `'privado'` de OTRA tienda, con autorización vigente de Product HUB** → visible. Este caso es la integración agregada: `resolverAutorizacionesProductHub()` resuelve, una sola vez al abrir el modal, el conjunto de `idproducto` con `ProductHubAutorizaciones.Estado:true` para alguna tienda del usuario, y lo cachea en `idsProductoAutorizadosProductHub`. Ese conjunto se suma como una rama `$or` más en el pipeline y como condición extra en el filtro en memoria — nunca resta lo que ya era visible por las reglas 1-3.

5. Producto de un **proveedor privado que la persona no tiene autorizado** → no visible, aunque sea público. No aplica a los de sus tiendas ni a los autorizados en Product HUB (regla 4). Los proveedores salen de `bloqueadosParaPedido()`, una vez al abrir el modal (ver [Visibilidad de proveedores](../core/visibilidad-proveedores.md#en-los-pedidos)).

Si el usuario tiene `"Todas"`, no se hace ningún fetch a `ProductHubAutorizaciones` (regla 1 ya cubre todo). Si la resolución falla, el catálogo sigue funcionando con el comportamiento previo a Product HUB (reglas 1-3), sin bloquear el modal.

---

## Servicios y endpoints

| Servicio | Método | Endpoint | Cuándo |
|---|---|---|---|
| `ConsumoGenericoService` | `consultarConPipeline` | `Productos` (pipeline con `$match`/`$skip`/`$limit`) | Carga y paginación del catálogo |
| `ConsumoGenericoService` | `consultarGenerico` | `metodoGenerico?coleccion=Tienda` | Resolver ids de tiendas asignadas (Product HUB) |
| `ConsumoGenericoService` | `consultarGenerico` | `metodoGenerico?coleccion=ProductHubAutorizaciones` | Resolver autorizaciones vigentes del usuario |
| `ConsumoGenericoService` | `consultarGenerico` | `metodoGenerico?coleccion=Ciudades` | Datalist de ciudades |
| Servicios de cotización | — | Interrapidísimo / Servientrega / Envía | Paso 3 |
| `ClienteAnteriorRepository` | `buscar` → `consultarGenerico` | `metodoGenerico?coleccion=PedidosInter` (por `Telefono` y/o `Identificacion(Opcional)` y las tiendas del usuario, máx. 20 pedidos, espera máx. 8 s) | Paso 1: autollenado del cliente. **Solo lee** |
| `ConsumoGenericoService` | `insertarGenerico` | `getMultiObject` (bucket de guías de la transportadora) | «Descargar PDF de la guía» |
| `ClientesTiendaRepository` | `resumenDestinatario` → `consultarConPipeline` | `PedidosInter` y `Bloqueocliente` (espera máx. 8 s) | Al generar: cliente bloqueado o en rojo. **Solo lee** |
| `AvisoClientesService` | `ofrecerDesbloqueo` → `insertarGenerico` | `metodoGenerico?coleccion=Bloqueocliente` | Al desbloquear desde el aviso |
| `LogiService` | `celebrar` / `falloGuia` | — | Al terminar `generarGuia()` |

---

## Flujo principal (integración Product HUB)

```
fetchTableData()  [carga inicial del catálogo]
  -> resolverAutorizacionesProductHub()
       -> si usuarioTieneTodasLasTiendas() -> Set vacío, sin fetch
       -> si no:
            -> resuelve Id numérico de mis tiendas asignadas (coleccion=Tienda)
            -> GET ProductHubAutorizaciones (Estado:true, IdTiendaSolicitante en mis tiendas)
            -> idsProductoAutorizadosProductHub = Set<idproducto>
  -> cargarProductos(1, '', false)
       -> construirPipelineProductos() incluye idsProductoAutorizadosProductHub en el $or

Búsqueda con debounce / paginación posterior
  -> reusa el mismo Set ya cacheado, no vuelve a consultar ProductHubAutorizaciones

Validación de IDs pegados a mano (modo valor-declarado)
  -> esProductoVisibleParaUsuario() aplica el mismo Set en memoria
```

---

## Historial de cambios

| Fecha | Autor | Cambio |
|---|---|---|
| 2026-12-22 | Yadilton Torres | El catálogo no ofrece productos de proveedores privados sin autorización ([Visibilidad de proveedores](../core/visibilidad-proveedores.md)). |
| 2026-12-17 | Yadilton Torres | Aviso de cliente bloqueado con «Desbloquear y crear la guía» o «Cambiar destinatario», y de cliente en rojo con «Crear la guía igual» ([Avisos al crear guías](../core/aviso-clientes.md)). |
| 2026-12-06 | Yadilton Torres | Rediseño del 1 a 1: pasos Cliente → Qué envías → Transportadora → Confirmar, paso Cliente con autollenado ([`PasoClienteComponent`](paso-cliente.md)), bloque «Transportadora y cobro», avisos fijos que se quitan al editar, ventana «Creando tu guía» y resultado en dos columnas con la relación de despacho en la columna de la guía. Campos alineados, ejemplos con «Ej:», aviso de cobro distinto al cotizado, aviso amable cuando el PDF no está listo, Logi avisa si falla la guía y versión Aurora en una sola página. |
| 2026-11-30 | Yadilton Torres | Botón "Generar relación de despacho" en el pie del modal al terminar la guía (PDF + Histórico), con animaciones, aviso «Nuevo» y estado "Relación generada". |
| 2026-11-06 | Yadilton Torres | La lista de ciudades muestra "VILLA DEL ROSARIO" cuando la base trae "LA PARADA" (`nombreCiudad()`); solo cambia el nombre visible, el código DANE sigue igual. |
| 2026-09-09 | Iker Acevedo | Paso 3 (Cotización) extraído a `PasoCotizacionComponent`, con switch con/sin recaudo aplicando a las 3 transportadoras. Paso 4 (Guía) corrige bug de Envía forzado a Crédito y centraliza la regla de forma de pago en `reglas-modalidad-pago.ts`. |
| 2026-08-19 | Adalberto González | Integración con Product HUB: productos privados con autorización vigente amplían el catálogo visible, sin afectar las reglas de público/privado-propio ya existentes |

---

## Observaciones

- `idsProductoAutorizadosProductHub` se resuelve una sola vez por apertura del modal y se reutiliza en cada página/búsqueda — no hay una consulta nueva por cada scroll.
- Un `IdStockN` guardado como string en algún documento legacy de `PedidosInter` no afecta a este componente (es un problema del lado de `gestion-comunidad` → Estadísticas, no de creación de pedidos).
- Ver `frontend/views/dropshipping/product-hub/product-hub-flujo.md` para el flujo de negocio completo de cómo un producto llega a tener una autorización vigente.
- **Cliente (paso 1)**: ver [paso-cliente.md](paso-cliente.md) y [cliente-anterior.md](../core/cliente-anterior.md). El pedido anterior del cliente solo se lee, nunca se modifica.
- Pruebas del PDF: `guia-pdf.spec.ts` (3 pruebas).
- **Cotización (paso 3) y Confirmar (paso 4)**: ver [paso-cotizacion.md](paso-cotizacion.md) y [reglas-modalidad-pago.md](../core/reglas-modalidad-pago.md) — cubren el switch con/sin recaudo y por qué Envía tiene la regla de forma de pago invertida respecto a Inter/Servientrega.
