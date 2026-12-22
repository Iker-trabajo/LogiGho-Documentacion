# Hisotial de cambios

Historial de cambios, nuevas funcionalidades y correcciones del sistema LogiGho.

---

## Formato de entrada

```
## [version o fecha] — Descripción corta

### Nuevas funcionalidades
- Descripción de qué se agregó

### Cambios
- Descripción de qué cambió

### Correcciones
- Descripción de bugs corregidos

### Documentación
- Qué se documentó en esta entrega
```

---

## [2026-12-22] — Dropshipping en un solo módulo, proveedores públicos o privados y foto de la tienda (front en `feature/proveedores-hub`; pendiente de PR y de PreProd)

### Nuevas funcionalidades
- **Dropshipping** (`/app/dropshipping/hub`): Proveedores, Productos, Catálogo Compartido y Administrar comunidades como pestañas de un solo módulo, con versiones clásica, Aurora y Ámbar.
- **Proveedores públicos o privados:** el Administrador elige qué tiendas ven a cada proveedor (colección nueva `AccesoProveedores`). Se aplica en Proveedores, Productos y al crear pedidos.
- **Comunidades:** quien tiene una tienda Proveedor crea y administra las de sus tiendas.
- **Foto de la tienda**, opcional, al crearla o desde su tarjeta en Mi perfil (bucket nuevo `archivos-tiendas`, enlace en `Tienda.FotoUrl`).

### Cambios
- Las direcciones de antes llevan a su pestaña y, mientras el módulo no exista en `Modulo`, valen los permisos de antes.
- Una ruta con `mantenerAlCambiar` conserva la pantalla al cambiar de experiencia.

### Correcciones
- Un producto sin `perfilproducto` ya no detiene la carga de Productos ni de Generar pedido.

### Documentación
- Nuevos: [Dropshipping](../frontend/views/dropshipping/hub/dropshipping-hub.md), [Proveedores](../frontend/views/dropshipping/proveedores/proveedores.md), [Productos](../frontend/views/dropshipping/productos/productos.md), [Campos de AccesoProveedores](../frontend/views/dropshipping/hub/accesoproveedores-campos.md), [Visibilidad de proveedores](../frontend/core/visibilidad-proveedores.md) y [Foto de la tienda](../frontend/components/foto-tienda.md). Detalle y páginas actualizadas en [Dropshipping (dic 2026)](dropshipping-2026-12.md).
## [2026-12-17] — Mis clientes, bloqueo de clientes por tienda y aviso al crear guías (front en `feature/mis-clientes`; subida a Azure; pendiente de PR y de PreProd)

### Nuevas funcionalidades
- **Mis clientes** (Mi Tienda): los clientes de cada tienda salen de los pedidos (`PedidosInter`), reconocidos por su teléfono, con pedidos, entregados, devueltos, en camino y un **semáforo de confianza** sobre los pedidos terminados. Filtros por color, «Mostrar solo», fecha del último pedido, ecosistema y tienda; detalle con «Cómo le ha ido», historial de pedidos y registro de bloqueos.
- **Bloqueo por tienda** en la colección `Bloqueocliente` (un registro por cada bloqueo o desbloqueo, con `Id` propio y motivo opcional).
- **Aviso al crear guías** (1 a 1, flujo masivo, carga antigua y Generar guías de Pedidos y Hoko): cliente bloqueado, con desbloquear en el momento o seguir sin los bloqueados, y cliente en rojo.

### Cambios
- Versión de celular sin deslizar de lado (hoja de filtros y tarjetas), Logi con guías y recorrido de la pantalla, y traducciones es / en / pt.

### Documentación
- Nuevos: [Mis clientes](../frontend/views/tienda/mis-clientes/mis-clientes.md), [Campos de Bloqueocliente](../frontend/views/tienda/mis-clientes/bloqueocliente-campos.md), [Clientes de la tienda](../frontend/core/clientes-tienda.md) y [Avisos al crear guías](../frontend/core/aviso-clientes.md). Actualizados: [Modal de creación de pedidos](../frontend/components/modal-creacion-pedidos.component.md), [Generar guías](../frontend/components/modal-generar-guias.component.md), [Genera guías](../frontend/views/tienda/pedidos-masivo/genera-guias/genera-guias.md) y [Logi](../frontend/components/logi/logi.md). Detalle en [Mis clientes (dic 2026)](clientes-2026-12.md).
## [2026-12-15] — La ciudad de despacho se pide al crear la tienda y mapa de «La Red» en modo claro (front en `feature/ciudad-tienda`; subida a Azure; pendiente de PR y de PreProd)

### Nuevas funcionalidades
- Mapa de «La Red» (registro, login y recuperar) con **paleta de día propia, «Papel cartográfico»**: Colombia en blanco cálido sobre un mar gris azulado, costa navy, rutas naranja finas con paquetes que se ven viajar, vehículos con contorno de tinta y estelas finas. Cambia en vivo con el interruptor de tema; la noche no cambia.

### Cambios
- El registro (`/app/registro`) **ya no pregunta la ciudad**: salen la pregunta «¿Desde qué ciudad despachas?», el cuadro «Tu ruta», la fila de ciudad del resumen y el «Desde…» de la caja. Persona natural queda en 6 preguntas y empresa en 9.
- La ciudad se pide **al crear la tienda** (Accesos en LOGI, Mi perfil → Crear tienda y Administración → Tiendas) y se guarda como código DANE en `Tienda.CodigoDane`, sin nombre de ciudad. El dropshipper sigue sin ciudad.
- `RegisterContact` y la solicitud de registro ya no reciben `city` desde el registro; los contactos viejos no cambian y no hay migración.

### Correcciones
- Accesos en LOGI ya no crea una tienda con una ciudad que no tiene código DANE: sale «No reconocemos esta ciudad. Búscala y elígela de la lista.» (es, en, pt) y no deja enviar.
- En modo claro el naranja de las rutas ya no sale rosado ni los brillos como manchas: se quitó el `mix-blend-mode: difference` con `hue-rotate` sobre el lienzo.

### Documentación
- Actualizados: [Registro "La Red"](../frontend/views/pages/registro/registro.md), [Mapa "La Red"](../frontend/views/pages/registro/la-red-mapa.md#modo-claro-papel-cartografico), [Modo claro](../frontend/modo-claro-la-red.md), [Rediseño «La Red»](../frontend/tema-la-red.md), [Autenticación y registro](../frontend/autenticacion.md), [Accesos en LOGI](../frontend/components/accesos-logi.md#ciudad), [Campos de RegisterContact](../frontend/views/comercial/panel-comercial/registercontact-campos.md), [Mi perfil](../frontend/views/tienda/perfil/perfil.md), [Piezas comunes](../frontend/components/la-red-piezas-comunes.md) y [API de autenticación](../api/autenticacion.md).
## [2026-12-14] — Costos transporte tienda: categorías de costos, aprobación desde Comercial y Excel de Cobertura (front en `feature/costos-transporte-tienda`; subida a Azure; pendiente de PR y de PreProd)

### Nuevas funcionalidades
- Costos transporte tienda: pestaña **Categorías**, con plantillas de fletes y porcentajes que se copian a las tiendas con vista previa y confirmación (colección nueva `CategoriasCostosTransporte`).
- Panel comercial: poner la **categoría de costos** de una tienda (queda **por aprobar** y no cambia los fletes) y **activar o inactivar** cada tienda.
- Cobertura por tienda: columna y filtro de categoría con el color de su estado, y avisos de tiendas por aprobar o con valores distintos.
- Cobertura por tienda: **Exportar Excel** con lo filtrado y búsqueda de varios Id pegados desde Excel (2026-12-11, ya en PreProd).
- Logi: guías de las categorías y de activar o inactivar una tienda.

### Cambios
- Cobertura: transportadora y su estado en un solo filtro, con la cantidad de tiendas en las opciones; los buscadores no tienen en cuenta las tildes.
- Colores de Aurora y Ámbar en el módulo.

### Correcciones
- Con pocas filas, los avisos de las cabeceras de Cobertura ya no estiran ni mueven la página.
- Cobertura lee todas las páginas de tiendas, costos y transportadoras.

### Documentación
- Detalle en [Costos transporte tienda — diciembre 2026](costos-transporte-tienda-2026-12.md). Nuevos: Categorías, Formulario de categoría, Aplicar categoría, servicio, reglas, Excel de Cobertura, `appAvisoCabecera` y `frontend/core/categoria-tienda.md`. Actualizados: vista y Cobertura, `panel-comercial.md`, `forma-tienda.md`, `guided-tour.md`, `logi.md` y `conocimiento.md`.
## [2026-12-16] — Logi funciona en PreProd con una Lambda en Python (`ApiLambdaLogiAsistente`); front y back en ramas, con PR pendientes

### Nuevas funcionalidades
- Conversación, voz y saldo de Logi contra el [API de Logi](../api/logi.md), con la sesión de la persona.
- Logi y su voz en español, inglés y portugués, según el idioma elegido en la plataforma.

### Cambios
- El saldo pasa de DynamoDB (prototipo) a MongoDB ([ADR-LOGI-001](../arquitectura/adr/logi/ADR-LOGI-001-saldo-y-turnos-en-mongodb.md)).

### Documentación
- [Detalle del cambio](logi-2026-12.md).

---

## [2026-12-14] — Experiencia «Desarrollador»: Logi con datos de la cuenta (solo lectura), una sola voz y tono neutro (front en PR 944 hacia `preprod`; pendiente de validar en PreProd)

### Nuevas funcionalidades
- Logi contesta con **cifras de los módulos que la cuenta tiene en su menú** (guías por estado, novedades, inventario, admisión, devoluciones, rechazados, cargas, Wallet, marketing, costos, apalancamiento, liquidaciones). Conteo en el servidor, solo de las tiendas de la cuenta y sin datos personales.
- Logi explica qué hace cualquier módulo del menú de la cuenta.

### Cambios
- Una sola voz (Lia); se quitó el selector de voz y las sugerencias fijas.
- Tono neutro y amable.
- Nombre vigente: «Desarrollador» (antes «Nova» y «Desarrolladora»).

### Documentación
- Página [Experiencia Desarrollador](../frontend/experiencias/experiencia-desarrollador.md) actualizada y renombrada.

---

## [2026-12-13] — Experiencia desarrolladora para clientes: conversación con Logi por texto y voz, créditos visibles, retiro y guía guiados con contraseña segura (front en `feature/2026-12-10-modo-desarrollador`; sincronizada con `preprod`; pendiente de PR; falta el back)

### Nuevas funcionalidades
- Nueva experiencia **«Desarrollador»** (id `nova`, estado `borrador`, ruta `/app/desarrollador`) para clientes que conectan su tienda o su IA: centro con accesos según sus permisos, laboratorio de la API de Logi Connect, consulta de pendientes y conversación con Logi por texto o voz.
- Logi responde primero con reglas locales (sin costo). La voz es la básica del navegador o **Sofía** (ElevenLabs): la persona elige la primera vez sabiendo cuál cobra aparte. Los créditos se ven en el chat.
- Conversaciones guiadas de **guía suelta** y de **retiro**: piden los datos, resumen y confirman. La contraseña solo se escribe en una casilla segura. Hoy no envían nada: los puertos hacia el servidor (`GUIAS_NOVA`, `RETIROS_NOVA`, `REAUTENTICACION_NOVA`) vienen sin adaptador y responden «sin servicio».

### Cambios
- `/app/nova` redirige a `/app/desarrollador` conservando parámetros y fragmento. La ruta nueva es libre para quien tiene sesión (no es un módulo) y lleva la guarda `soloConExperiencia('nova')`: solo abre si `nova` es la experiencia activa.
- Convive con `aurora` y `ambar` en el registro y en `_experiencias.scss` (conflictos resueltos al sincronizar con `preprod`).
- `core/domain/pedidos/pendientes.ts`: la regla de qué es «pendiente» queda en un solo sitio y la usan «Mis guías», «Generar guías» y Logi (mismo comportamiento que antes).
- Fuera de la experiencia Desarrollador ninguna pantalla cambia: lo nuevo en Logi Connect, carga masiva y consulta de guía solo aparece dentro de ella.
- IA, voz Sofía, créditos y Premium existen solo en desarrollo (`isDevMode()`): PreProd y producción no llaman a `localhost`.

### Documentación
- [Experiencia Desarrollador](../frontend/experiencias/experiencia-desarrollador.md).

---

## [2026-12-10] — Cuentas bancarias en varias tiendas, tarjetas de cuentas en Mi perfil y celular sin deslizar de lado (front en `feature/rediseno-mi-perfil`; subida a Azure; pendiente de PR y de PreProd)

### Nuevas funcionalidades
- Una cuenta bancaria puede estar en **varias tiendas** con **un solo estado** (formato nuevo de `CuentasBancarias`; las viejas se siguen leyendo y pasan al nuevo cuando se editan). Se puede crear sin tiendas y nada se borra.
- Mi perfil: tarjetas mini 2 × 2 (6 por página) y **ventana de detalle** con fondo borroso y una tarjeta con el estilo de cada banco.
- Panel comercial: **Editar datos** y **Editar tiendas** de una cuenta bancaria, con contador.

### Cambios
- Las cuentas nuevas nacen activas (sin «Pendiente»). El avance de Mi perfil ya no pide elegir tienda y ordena los pasos completos a la izquierda.
- Confirmar cambios con el estilo de las demás ventanas y las tiendas como etiquetas.
- Celular: Mi perfil y Panel comercial no se deslizan de lado; barra superior compacta, Logi más pequeño y pestañas del Panel repartidas.

### Correcciones
- Los 3 desembolsos, Novedades y el listado leen todas las páginas de `CuentasBancarias` y los dos formatos; los desembolsos solo ofrecen cuentas activas.

### Documentación
- Detalle en [Mi perfil y cuentas bancarias — diciembre 2026](perfil-2026-12.md). Nuevos: `frontend/core/cuentas-bancarias.md`, `frontend/core/logos-bancos.md` y `frontend/components/confirmar-cambios.md`. Actualizados: `perfil.md`, `cuentas-estado.md`, `panel-comercial.md`, `default-header.md` y `logi.md`.

---

## [2026-12-07] — Pauta: filtro por ecosistema y plataforma, y orden por columnas (HU fix-pautas; front en `feature/2026-12-07-fix-pautas`; pendiente de probar en PreProd y de PR)

### Nuevas funcionalidades
- Pauta: filtro por **ecosistema** con casillas para marcar **varios a la vez** (leído de `Tienda`, con «Sin ecosistema»; selector propio de Pauta, sin tocar `app-lista-opciones`) y por **plataforma**, también con casillas para marcar varias (registros con inversión en cualquiera de las marcadas: Meta, TikTok, Google u Otros); todos los filtros se suman. La columna Ecosistema no se ordena, solo se filtra.
- Pauta: botón **Eliminar** por fila, solo para **CEO y Desarrollador**, con aviso de confirmación; borra por `_id` con el endpoint genérico y solo quita la fila de pantalla si el servidor confirma. La restricción de rol es de pantalla: el backend debe validarla también. Bloqueado con una fila en edición.
- Pauta: los montos se escriben con formato **$400,000** y se guardan como `400000` (directiva `appMontoFormateado`).
- Pauta: columna **Ecosistema** y **orden al tocar cualquier encabezado** (▼/▲; tercer clic vuelve a fecha).
- Pauta: filtros y orden se recuerdan en la pestaña; 100 y 250 registros por página.

### Cambios
- Con una fila en edición se bloquean filtros, orden, paginación, descarga, importación y la edición de otras filas.
- El Excel de registros sale filtrado, en el orden visto y con la columna Ecosistema (sin `_id`).
- «Limpiar» quita todos los filtros (antes solo las fechas).

### Correcciones
- «Cancelar» restaura la fila aunque el filtro ya no la muestre.
- Un rango `Desde` posterior a `Hasta` ya no deja la tabla vacía: se borra `Hasta`.

### Documentación
- Nuevo: `frontend/views/tienda/pauta/services/filtros-pauta.md` y `frontend/views/tienda/pauta/components/selector-ecosistemas.md`. Actualizados: `pauta.md` y `pauta-repository.md`.

---

## [2026-12-07] — Ventanas de Tiendas, Roles y Usuarios; `username` editable y fecha de actualización (front en `feature/ventanas-tiendas-roles-usuarios`, Lambda en `feature/usuarios-username-fecha`; probado en PreProd; pendiente de PR)

### Nuevas funcionalidades
- Crear y Actualizar de Tiendas, Roles y Usuarios con el mismo diseño: ESC, antes y después al guardar, datos fijos bloqueados y campos que faltan marcados en rojo.
- El `username` de un usuario se puede editar (validado en el front y en `ApiLambdaUser`).

### Cambios
- Tiendas: máximo 2 tipos; Propia y Proveedor exigen ciudad y dirección al crear y al actualizar; Remitente opcional.
- Avisos con los colores del modo claro, oscuro o Aurora.
- Las búsquedas del dueño de una tienda se hacen por correo.

### Correcciones
- `updatedAt` no cambiaba al editar un usuario cuando estaba guardado como texto.
- Las casillas de Crear Usuario y Configuración de entregas no se dejaban marcar.

### Documentación
- [Ventanas de Tiendas, Roles y Usuarios](../frontend/views/administracion/ventanas-tiendas-roles-usuarios/ventanas-tiendas-roles-usuarios.md) y la sección "Edición de usuarios" en [Autenticación](../backend/autenticacion.md).
## [2026-12-06] — Crear pedido 1 a 1 reorganizado, Logi callado y ajustes de Pedidos (front en `feature/mi-tienda-pedidos-1a1`; pendiente de PR)

> **Estado:** commit `73dae643` subido a Azure DevOps. No está en PreProd ni en producción. Pruebas unitarias de los archivos tocados en verde; falta probarlo en la app. Detalle en [Crear pedido 1 a 1 y Pedidos (dic 2026)](pedidos-2026-12.md).

### Nuevas funcionalidades
- **Paso Cliente con autollenado:** con el teléfono o la cédula de alguien que ya compró se llenan sus datos y su última dirección; también se ofrecen sus otras direcciones y lo que pidió antes. Solo lee `PedidosInter`.
- Ventana **«Creando tu guía…»** y resultado en **dos columnas**, con la relación de despacho en la columna de la guía.
- **Aviso amable cuando el PDF de la guía no está listo**, en el 1 a 1 clásico y en Aurora.
- En **Aurora** el 1 a 1 es una página propia en Pedidos, con cotización automática.

### Cambios
- Orden del 1 a 1: Cliente → Qué envías → Transportadora → Confirmar, con un solo bloque «Transportadora y cobro».
- Campos alineados, ejemplos con «Ej:» y avisos fijos que se quitan al corregir.
- Logi sale en pantalla pero solo habla cuando falla la creación de una guía.
- Pedidos: «Más funciones» agrupa importar y exportar, «Anular guías» queda a la vista y el chip de registros queda centrado.

### Correcciones
- El aviso «Atención con la modalidad de pago» solo sale cuando la forma de cobro de la guía es distinta a la cotizada.

### Documentación
- [Modal de creación de pedidos](../frontend/components/modal-creacion-pedidos.component.md), [Paso Cliente](../frontend/components/paso-cliente.md), [cliente-anterior.ts](../frontend/core/cliente-anterior.md), [Paso Cotización](../frontend/components/paso-cotizacion.md), [Reglas de modalidad de pago](../frontend/core/reglas-modalidad-pago.md), [Logi](../frontend/components/logi/logi.md#solo-habla-si-falla-la-guia), [Pedidos](../frontend/views/tienda/pedidos/pedidos.md) y [Experiencia Aurora](../frontend/experiencias/experiencia-aurora.md).

---

## [2026-11-30] — Relación de despacho desde los flujos que generan guías y Dropshipper sin dirección (front en `feature/relacion-despacho-historico`; probado en PreProd; pendiente de PR)

> **Estado:** probado en PreProd con Interrapidísimo, Servientrega, Envía y TCC. En PreProd la generación masiva rechaza las guías por *Access Denied* al guardar la etiqueta en S3 (`bucket-guias-inter-prod`, `bucket-guias-envia-prod`); con TCC funciona, y es de backend. Antes de producción falta una prueba con un usuario de tienda normal (escritura en `HistorialDespachos`).

### Nuevas funcionalidades
- **Relación de despacho al generar guías:** botón "Relación de despacho" en el modal uno a uno, Genera guías, Resultados del flujo masivo por pasos y el modal Generar guías de Pedidos (vista clásica y Aurora). Genera el PDF por tienda y deja el lote en Logística → Relación de despacho → **Histórico**, sin repetir las guías que ya tenían relación.
- Resumen final con contadores (generadas, ya tenían, no entraron), una tarjeta por relación creada y el motivo de cada guía que no entró.
- El botón late, su mensaje de ayuda sale solo unos segundos y, las primeras 3 veces, muestra la etiqueta «Nuevo» con un globo.

### Cambios
- **PDF de la relación:** logo de D2E en una tarjeta blanca, logo de Envía en blanco con su eslogan y logos de transportadora encontrados aunque el nombre venga con tildes.
- **Solo Dropshipper:** en Accesos en LOGI y en Mi perfil → Crear tienda ya no se piden ni se muestran la ciudad y la dirección de origen. Con otros tipos (o combinados) siguen siendo obligatorias.

### Correcciones
- Genera guías leía `Numeropreenvio` y `CargaPedido` trae `NumeroPreenvio`: el botón de la relación quedaba en "(0)".

### Documentación
- [Relación de Despacho](../frontend/views/logistica/relacion-despacho/relacion-despacho.md#relacion-desde-los-flujos-que-generan-guias) y su [diagrama de flujo](../frontend/views/logistica/relacion-despacho/relacion-despacho-flujo.md), [Genera guías](../frontend/views/tienda/pedidos-masivo/genera-guias/genera-guias.md#relacion-de-despacho), [Modal de creación de pedidos](../frontend/components/modal-creacion-pedidos.component.md), [Modal Generar guías](../frontend/components/modal-generar-guias.component.md) y [Accesos en LOGI](../frontend/components/accesos-logi.md#dropshipper-sin-ciudad-ni-direccion).

---

## [2026-11-25] — Integración para presentación a gerencia: cobro de servicios, experiencias (Aurora), Logi, costos y Mi perfil (PreProd)

### Nuevas funcionalidades
- **Cobro de servicios** (Waichat y Pago a proveedores): Mis servicios para la tienda y administración en Controller. Ver [Cobro de servicios](../backend/cobro-servicios/index.md).
- **Selector de experiencia** arriba a la derecha y experiencia **Aurora** (riel de 7 iconos, billetera, pedidos, productos y proveedores propios).
- **Logi cambia de experiencia**, igual que el selector, y aparece en Clásica y en Aurora.

### Cambios
- Logi delega en el motor de experiencias y se monta una sola vez en el anfitrión de experiencias.
- Una sola regla de acceso por rol para Clásica, Aurora y Logi: ahora también se validan las rutas bajo `/app/`. Ver [Acceso a módulos](../frontend/core/acceso-modulos.md).
- El retiro de las tiendas ya no resta comisión bancaria.
- El autorizador del API de PreProd acepta el pool de Cognito de PreProd además del de producción; la lambda de preferencias valida contra el pool y el cliente de PreProd.

### Documentación
- Detalle en las entradas de Logi, Costos transporte tienda y Comercial y Mi perfil del 2026-11-24 y en [Experiencia Aurora](../frontend/experiencias/experiencia-aurora.md).

## [2026-11-24] — Logi: asistente con dron, ayuda, soporte y seguridad por rol (rama `feature/logo-animado`)

### Nuevas funcionalidades
- Logi con diseño de dron, ayuda en todo el menú, 39 guías (Ctrl + K), explicación de errores, reportes a soporte y Cambiar entorno.

### Cambios
- Logi solo muestra lo de los módulos del rol, y el layout ya no deja que un módulo padre abra hijas con roles propios. Carpetas `services/`, `conocimiento/`, `helpers/` y `styles/`.

### Documentación
- Detalle en [logi-2026-11](logi-2026-11.md).

## [2026-11-24] — Costos transporte tienda: rediseño, cobertura por tienda y validaciones (PreProd)

### Nuevas funcionalidades
- Pestaña «Cobertura por tienda» (solo consulta), modal de crear propio con validaciones por campo y modal de actualizar mejorado.

### Cambios
- Tabla propia, paginación con números, diseño para celular, tema «La Red» (oscuro y claro) y carpetas como Novedades. Sin cambios en la lógica de envío.

### Documentación
- Detalle en [costos-transporte-tienda-2026-11](costos-transporte-tienda-2026-11.md).

## [2026-11-24] — Comercial y Mi perfil: «Su negocio» por tienda, forma de la tienda, foto predeterminada y módulos con pruebas

### Nuevas funcionalidades
- Panel comercial: fecha de contrato y «Su negocio» por tienda (cada tienda guarda solo lo suyo en su `_id`); Estrategia LOGI A–D, paquetes hasta «Más de 150», canal «Otro» y varios tipos de negocio.
- Clientes completa con lo del Panel (dirección, sucursal, tipo) y agrega a las tiendas viejas los campos que les falten sin pisar nada.
- Toda tienda nueva nace con la forma y el orden de Administración → Tiendas.
- Mi perfil: «Usar la predeterminada» para foto y banner.

### Cambios
- Se trae de `main` el rediseño «La Red»; los colores fijos de estos módulos pasan a `--lg-*`.
- Mi perfil, Panel comercial y Clientes quedan organizados en `helpers/`, `models/`, `repository/` y `styles/`, con pruebas de reglas, repositorio y pantalla (61, 46 y 37).

### Correcciones
- Listas tapadas por la sección de abajo, saltos de scroll al abrirlas y la lista de tienda que no se cerraba.

### Documentación
- Nueva: [Forma de la tienda](../frontend/core/forma-tienda.md). Detalle en [comercial-2026-11](comercial-2026-11.md) y [perfil-2026-11](perfil-2026-11.md).
## [2026-11-27] — Registro como persona natural o empresa (backend en PreProd; front en PR; pendiente de producción)

### Nuevas funcionalidades
- `/app/registro` permite registrarse como **persona natural** (igual que antes) o como **empresa** (razón social, NIT con dígito de verificación, representante legal y nombre comercial opcional). `Users` gana `tipoPersona` y, en empresa, `tipoDocumento: NIT`, `documento` y el subdocumento `empresa`.

### Cambios
- Los campos nuevos del API son opcionales: sin ellos, el registro es el de siempre. Limitación: `/registerContact` aún descarta los campos de empresa (M-421).

### Documentación
- Detalle completo en [Registro como persona natural o empresa](registro-empresa-2026-11.md) y [ADR-AUT-004](../arquitectura/adr/autenticacion/ADR-AUT-004-registro-persona-natural-o-empresa.md).

---

## [2026-11-23] — Rediseño «La Red» de toda la plataforma (construido y verificado en local; pendiente de PreProd)

> **Estado:** verificado en local sobre el commit `45dbf949` de `feature/rediseno-integral-la-red`. **Aún no está en PreProd ni en producción.** La rama tiene dos commits posteriores (`9b7c5adb`, `0c88ca39`) y puede cambiar: otra sesión aplica detalles pedidos por Iker.

### Nuevas funcionalidades
- **Identidad «La Red» en toda la plataforma:** versión noche azul en las 332 superficies del front (shell, tablas, formularios, modales, tableros, estados de carga, vacío y error), con tipografías Plus Jakarta Sans e Inter.
- **Modo claro «Papel de ruta»** con interruptor junto a «Consultar guía» (también en el menú del celular, el login y el registro). Se recuerda entre visitas y no parpadea al recargar. Por defecto, noche.
- **Movimiento:** entrada coreografiada de cada vista, modales y desplegables con entrada suave y, al cambiar de módulo, respuesta inmediata en el menú con una línea de progreso bajo la cabecera.
- **Precarga del código del módulo** al pasar el ratón o tocar el menú; en reposo, solo las áreas del menú del usuario.
- **Modo básico** para equipos limitados (sin WebGL real, ≤ 2 GB, ahorro de datos, cuadros lentos): mismo diseño sin animaciones ni efectos caros. En teléfono y tableta no hay animaciones.

### Cambios
- Modo celular revisado en 148 rutas: 26 rutas que en `main` se salían de la pantalla a 390 px ya no lo hacen; tarjetas «Comunidades» y «Miembros» del muro sin corte (en escritorio la columna lateral ya no acompaña al scroll: decisión abierta).
- **Cambio funcional pedido por Iker (2026-11-23):** en cinco vistas con Power BI, el filtro «Ecosistema» solo lista los de las tiendas del usuario. Es lógica de vista y **no está verificado contra el reporte real** (M-387).
- Botones «Acciones» y «Crear Pedidos» de Pedidos más pausados (380 ms) y logo visible en modo claro.
- No cambian datos, permisos, cálculos ni peticiones: 0 diferencias en las peticiones de las 156 rutas frente a `main`, en noche y en claro. No se toca la escena 3D del login y el registro.

### Correcciones
- Las 26 rutas que se desbordaban de la pantalla en celular (ver «Cambios»). No hay otras correcciones de comportamiento: los defectos heredados de `main` vistos durante el recorrido quedan como mejoras en el backlog (M-354 a M-387).

### Documentación
- Nueva sección [Rediseño «La Red»](../frontend/tema-la-red.md): [sistema visual y tokens](../frontend/sistema-visual-la-red.md), [modo claro e interruptor](../frontend/modo-claro-la-red.md), [movimiento y navegación entre módulos](../frontend/movimiento-y-navegacion-la-red.md) y [modo básico y celular](../frontend/modo-basico-y-movil-la-red.md).
- Guías: [validación en PreProd y salida a producción](../guias/rediseno-la-red-validacion-y-salida.md) y [rollback y hotfix](../guias/rediseno-la-red-rollback-y-hotfix.md).
- [Decisiones del rediseño (ADR-RED-001 a 006)](../arquitectura/adr/rediseno-la-red/index.md).
- Pruebas (commit `45dbf949`, todas en local): 2.246 de 2.259 tests (los 13 que fallan son los mismos de `main`), builds `preprod` y `production` correctos, 34 capturas en motor WebKit sin errores, contraste del modo claro 60 de 60 pares. **Sin probar:** iPhone real, acciones que escriben, menú por rol con usuarios reales, interior de Power BI y cuatro modales en claro.

---

## [2026-11-19] — Mi perfil: cuentas activas e inactivas, modales con revisión en vivo y listas rápidas

### Nuevas funcionalidades
- Comercial puede inactivar o activar cuentas bancarias desde el Panel comercial; Mi perfil oculta las inactivas. Modales de Mi perfil con revisión en vivo.

### Cambios
- Listas de los modales siempre hacia abajo y por tandas (ciudades abre rápido); en Mi perfil el naranja queda solo en la rueda de avance.

### Documentación
- Detalle en [perfil-2026-11](perfil-2026-11.md).

---

## [2026-11-06] — Inicio de sesión, registro y contraseñas sobre "La Red" (PreProd)

### Nuevas funcionalidades
- **Registro por autoservicio** con mapa 3D de Colombia que reacciona a cada respuesta, caja animada que vuela al
  mapa y deja el sello "Paquete enviado", y pantalla del código con **seis casillas reales** (escribir, pegar,
  borrar), reenvío y mensajes por cada error.
- **Recuperar contraseña** (`/recuperar`) y **cambio desde el perfil** con el código al correo, sin pedir la
  contraseña actual.
- **Avisos de lo que va pasando** (arriba a la derecha): en proceso, éxito y error; lo que queda debajo se oculta
  y vuelve.
- **"Síguenos en nuestras redes"** en el pie del login y el registro (Linktree), que parpadea más fuerte al pasar
  por un país vecino.
- **Correos nuevos** con forma de guía de envío para SES (cuatro plantillas).

### Cambios
- Login sobre el mismo mapa, con logo animado, botones nuevos, puerta de bodega al entrar y camioncito que
  termina su viaje antes de entrar o mostrar el error. Sin botones de redes sociales ni ventanas SweetAlert.
- Ajustes para celular: barra "Atrás / Continuar" pegada al final de la tarjeta, toques sin efectos pegados,
  autocompletado oscuro, muesca del iPhone y pantallas desde 320 px.
- `environment.preprod.ts` apunta al pool, client y API de PreProd.
- Crear pedidos: "La Parada" se muestra como Villa del Rosario.

### Documentación
- [Registro "La Red"](../frontend/views/pages/registro/registro.md), [Mapa "La Red"](../frontend/views/pages/registro/la-red-mapa.md),
  [Login y recuperación](../frontend/components/login.md), [Piezas comunes](../frontend/components/la-red-piezas-comunes.md)
  y [Correos de autenticación](../guias/correos-autenticacion.md).
- 38 pruebas unitarias nuevas o actualizadas del front, todas en verde.
## [2026-11-11] — Comercial: Panel comercial, Seguimiento de clientes y formulario Accesos en LOGI

### Nuevas funcionalidades
- Panel comercial (une RegisterContact, Users y Tienda), formulario Accesos en LOGI obligatorio para Red social y notificación a Comercial y COO.

### Cambios
- Seguimiento de clientes reorganizado; en PreProd las llamadas se reparten entre la API HTTP y la REST.

### Documentación
- Detalle en [comercial-2026-11](comercial-2026-11.md).

---

## [2026-11-10] — Preferencias de usuario y administración de experiencias: backend del Sistema de Experiencias (PreProd en curso)

### Nuevas funcionalidades
- `GET/PUT /preferencias/mia`: la experiencia visual de cada usuario y las que puede usar (la decide el servidor).
- `/experiencias`: administración del catálogo (solo desarrollo) y Lambda en Native AOT (spec 014).

### Documentación
- Contrato para el equipo de front y operación: [API de Preferencias](../api/preferencias.md); detalle en [preferencias-2026-11](preferencias-2026-11.md).

---

## [2026-11-08] — Novedades Inter: reportes v8, dirección del mensajero, imágenes firmadas y front (producción)

### Nuevas funcionalidades
- Distancia por calle = mínimo entre a pie y carro; colores sin cambio (≤250 verde, 251–500 amarillo, >500 rojo).
- Dirección en texto del mensajero (`DireccionMensajero`, geocodificación inversa, una vez por punto): 8 112 guías calculadas, ~USD 40 una sola vez.
- Reporte 1 con filtro de estado en sus 4 hojas; reporte 2 sin guías de `AuditoriaCambioEntregaInter`; columnas de dirección del mensajero, días desde la primera novedad e «Imagen novedad N» («Ver imagen», máximo 10).
- Ruta `GET /novedades/evidencia` con enlaces fijos firmados (HMAC-SHA256) y bucket privado.
- Front (PR 637): dirección del repartidor desde el backend, mapa sin Routes API, periodo de cerradas 7/30/90/todo con cursor por `_id`, filtro de distancia múltiple, Estado Logigho e Interrapidísimo.

### Documentación
- Detalle en [Novedades, noviembre 2026](novedades-2026-11.md), ADR-005 y ADR-006 y runbook D8 y D9.

---

## [2026-11-06] — Novedades Inter: distancia a la dirección y reportes por Slack (PreProd)

### Nuevas funcionalidades
- Funciones `ApiLambdaNovedadesInterDistancias` (metros por calle entre la dirección del pedido y el punto del mensajero, con color) y `ApiLambdaNovedadesInterReportes` (dos Excel por Slack, martes y viernes 8:00 y comando `/reporte-novedades`).
- Vista de novedades con columna de distancia, filtro, etiquetas «Sin dirección» y «Dirección por validar» y pestaña «Comparar con dirección».

### Documentación
- Detalle, pendientes de producción y PR en [Novedades, noviembre 2026](novedades-2026-11.md).

---

## [2026-10-30] — Métricas de entrega por ciudad y transportadora (producción)

### Nuevas funcionalidades
- Vista **Entregas** (Mi Tienda) y **panel de administración** con la mejor transportadora por ciudad, corridas con auditoría y ajuste visual del porcentaje.
- Lambda `ApiLambdaMetricasEntregaCiudad` con corrida semanal y manual; primera corrida en producción: 926 476 guías en 1 min 53 s.

### Correcciones
- Verificación de la firma del JWT (antes solo se decodificaba) y arreglo de la corrida manual (evento `Tipo`/`tipo` y candado reentrante).

### Documentación
- Detalle y pendientes en [Liberación de Métricas](metricas-2026-10.md).

---

## [2026-10-26] — Relación de Despacho: histórico completo, buscador de guías, Unir lotes y versión para celular

### Nuevas funcionalidades
- **Buscador de guías en el histórico** con dos modos: **Lote** (una o varias guías, muestra los lotes donde
  están y avisa las no encontradas) y **Guía** (una guía, abre el detalle de su lote mostrando solo esa).
  Busca en todo el historial y acepta pegar una columna de Excel.
- **Filtros del histórico:** fecha por día o por rango (dos clics en el calendario), ecosistema, tienda y
  transportadora.
- **Columna Transportadora** con etiqueta de color (Inter, Envía, Servientrega, TCC) y fecha con hora.
- **Ver 10 / 25 / 50 / 100** por página en la lista de lotes y en el detalle del lote.
- **Unir lotes:** franja con el resumen de los lotes marcados, "Quitar selección" y un aviso de confirmación
  antes de generar el PDF unido.
- **Versión para celular:** tarjetas en vez de tablas, filtros en dos columnas, menús como hoja inferior y
  la vista a todo el ancho.
- **Tour de 11 pasos** que recorre Pendientes e Histórico.

### Cambios
- Las guías de **Envía** se muestran con su 0 inicial en tablas, PDF y código de barras (la base de datos no
  cambia).
- Logo de Envía nuevo (transparente, alta calidad) y logos del PDF más nítidos.
- Encabezado nuevo: tarjeta con "N guías pendientes" y los pasos ①②③ (solo en computador).
- Casillas de los filtros con el mismo estilo de las tablas.
- Estilos del módulo en la carpeta `styles/` (computador y celular por separado).
- Se quitó el pie de página de toda la aplicación.

### Correcciones
- La hora del histórico ya no aparece 5 horas antes.
- El selector de cantidad por página ya no se sale de la pantalla en celular.
- Las pruebas `should create` del módulo pasan con un repositorio falso.

### Documentación
- **Relación de Despacho:** histórico (filtros, buscador Lote/Guía, Unir lotes), 0 de Envía, encabezado,
  tour, celular, estructura de carpetas, pruebas (58) y diagrama de flujo al día.

---

## [2026-10-26] — Servicio Público: CI/CD de ConsultarPedidos + tiendas desde base de datos

### Nuevas funcionalidades

- **CI/CD propio del sub-dominio `ServicioPublico/ConsultarPedidos`** en Azure DevOps: un pipeline CI (compila las 2 lambdas, corre los 11 tests, empaqueta los zips) y dos pipelines CD (PreProd por push a `release/*`, Prod por merge a `main` con aprobación del Environment `produccion`). Las plantillas son propias del sub-dominio (`servicio-publico-ci.yml`, `servicio-publico-cd.yml`), no dependen de las de pedidos.
- **Roles de despliegue por Terraform**: `azdo-servicio-publico-preprod` (cuenta `376313750428`) y `azdo-servicio-publico-prod` (cuenta `522814697657`), asumidos vía OIDC desde los service connections `aws-{preprod,prod}-servicio-publico-consultar-pedidos`. Permiso acotado a `UpdateFunctionCode` + variables de las lambdas `APILambdaConsultarPedidos` y `APILambdaObtenerToken`, y a sus carpetas S3 de artefactos.

### Cambios

- **ConsultarPedidos ya no confía en el token para las tiendas.** El JWT ahora solo aporta identidad (`sub`, email, username); las tiendas del usuario se consultan en la colección `ApiUsuariosTiendas` por `sub`. Soporta `AccesoATodas` (comodín `*`) y responde `403` si el usuario no existe o está inactivo. El cambio llegó de la rama `feature/mejora-api-pedidos` del repo PreProd y se integró conservando el refactor de `PoliticaFechas`.
- `COLECCION_PEDIDOS` por defecto pasa a `PedidosInter`.
- El `function-name` de ConsultarPedidos se corrigió del typo `ApiLambaConsultarPedidos` al correcto `APILambdaConsultarPedidos`; los `aws-lambda-tools-defaults.json` quedaron con `environment-variables` vacío (secretos fuera del repo, en variable groups de Azure Library).

### Correcciones

- **Estreno de pipelines (3 fallos reales, resueltos):**
    1. `ci.yml` apuntaba a `../../templates/lambda-dotnet-ci-varias.yml`, que no existe ahí (está 3 niveles arriba y es local de pedidos). Se creó la plantilla de CI propia del sub-dominio.
    2. Azure rechazaba `gt(length(lambda.claves), 0)` dentro de un `each` (ve `Object`, no lista). Se quitó el guard innecesario (ambas lambdas siempre tienen claves).
    3. El CD asumía el rol de guías (`azdo-guias-preprod`) por apuntar al service connection viejo `aws-preprod-servicio-publico`. Se corrigió al service connection propio `-consultar-pedidos`.

### Documentación

- Página **Backend → Servicio Público → ApiLambdaConsultarPedidos** actualizada a v3: flujo de autorización desde `ApiUsuariosTiendas`, authorizer de Cognito en API Gateway (`CognitoUsuariosExternos`, header `Authorization: Bearer`), `COLECCION_PEDIDOS` default `PedidosInter`, historial de cambios de Oct 26.
- Nueva página **CI/CD y despliegue** del sub-dominio: pipelines, qué hace el CD paso a paso, roles/service connections, y la bitácora del estreno con los 3 fallos y sus arreglos.
- Nueva página **Novedades Inter (MotivoNovedadInter)**: diseño del array de novedades, cómo activarlo en `ConfiguracionCamposApi`, y por qué no requiere cambio de código (evaluación de serialización descartada).
## [2026-10-22] — Dashboard Sin Despacho: fecha de creación, varios días y versión para celular

### Nuevas funcionalidades
- **Varios días a la vez:** en la tabla por mes y transportadora se marcan días con clic, Ctrl + clic y
  Shift + clic (en celular, cada toque suma o quita). La fila "Seleccionados (N días)" muestra la suma por
  transportadora, y los indicadores, el ranking, el detalle y los Excel cuentan solo esos días.
- **Botón Limpiar** al lado de "Actualizar": quita todos los filtros y selecciones.
- **Versión para celular:** filtros en una hoja que abre el botón "Filtros", indicadores en una fila, tabla
  por mes con scroll propio, tarjetas compactas en el detalle y 5 pedidos por página.

### Cambios
- El tablero agrupa y muestra los pedidos por **fecha de creación** (antes, fecha de carga) en la tabla, el
  filtro, el detalle y el Excel.
- El resumen de filtros queda plegado en una línea y se despliega con un botón.
- Las listas de filtros abren más rápido: máximo 150 opciones visibles (buscando se encuentran todas) y las
  marcadas aparecen primero. El selector no cambia de color al elegir y ocupa una sola línea.
- Mientras carga, se recalcula como máximo cada 300 ms en vez de con cada página, y los pedidos nuevos se
  agregan sin copiar la lista completa.
- Encabezado más compacto en computador e ícono en azul.

### Correcciones
- Al marcar un día, el mes abierto ya no se cierra solo.
- Los clics muy seguidos ya no dejan los indicadores con la selección anterior.
- Dar varios clics en un filtro ya no selecciona el texto de la lista.
- En celular, el ancho de la vista ya no cambia al aplicar un filtro.

### Documentación
- **Dashboard Sin Despacho:** filtros, selección de varios días, versión para celular, modelos, store,
  `data.worker` y `agregacion.worker` al día.

---

## [2026-10-21] — Nuevo sistema de Inventario (`ApiLambdaInventario`)

### Nuevas funcionalidades
- Reemplazo de las lambdas gemelas de inventario por un sistema de 8 funciones con escritura idempotente, un cierre por guía, fórmula v2, filtro de activación, trazabilidad, barrido de cierre y alertas diarias por Slack. Validado en PreProd; producción pendiente. Detalle: [Liberación de Inventario](inventario-2026-10.md).

### Documentación
- Sección [Inventario](../backend/inventario/index.md): arquitectura, estados y fórmula, llamadores, alertas, tareas futuras; [API](../api/inventario.md), [operación](../guias/inventario-operacion.md) y [7 ADR](../arquitectura/adr/inventario/index.md).

---

## [2026-10-15] — Layout: menú lateral con teclado y arreglos del menú

### Nuevas funcionalidades

- **Menú con el teclado:** con el menú abierto (mouse encima o **Ctrl + B**) se recorre con las
  flechas, empezando desde el buscador. ↓ / ↑ pasan entre las opciones que se ven, ↑ desde la
  primera vuelve al buscador, **Enter** abre el submenú o va a la página y **Escape** cierra el
  grupo, el submenú o la barra. No hace falta hacer clic: con la barra abierta ↓ va a la primera
  opción desde cualquier parte de la página (salvo escribiendo en un campo).
- La opción con el foco lleva un borde morado; al mover el mouse la marca se quita para que no se
  vean dos opciones marcadas y, si el mouse está fuera del menú, la barra se cierra.

### Cambios

- La directiva `SidebarInteraccionDirective` pasó a `default-layout/directives/` y los estilos del
  layout de `estilos/` a `styles/`.
- El atajo Ctrl + B y las flechas se escuchan con un solo `@HostListener('document:keydown')`.

### Correcciones

- Arrastrar la barrita del scroll del menú lo cerraba si el mouse salía de la barra. Ahora sigue
  abierto mientras se arrastra y se cierra al soltar afuera.
- Con la barra cerrada y algo escrito en el buscador solo se veían unas rayitas: ahora se ven los
  iconos del menú completo y al abrirla vuelven los resultados.

### Documentación

- Nueva sección **Frontend → Layout** con **Menú lateral (Default Layout)**: estructura, directiva,
  uso con el teclado, buscador, diseño, flujo y las 33 pruebas.
- **Estructura de módulos:** enlace a la página del menú lateral.
## [2026-10-21] — Exportación de datos: límites por formato, varias guías, resumen y celular

### Nuevas funcionalidades

- **Límites por formato** en Pedidos (`PedidosInter`) y Liquidaciones (`LiquidacionesLogigho`):
  CSV 300.000, Excel 130.000, JSON 150.000 y PDF 150.000 registros con máximo 10 columnas.
  Debajo de cada rango de fecha sale cuántos registros trae y solo se pueden elegir los que caben;
  en las fechas personalizadas los días que se pasan salen tachados.
- **Rangos nuevos:** "Este mes" (del día 1 a hoy, por defecto) y "Último mes" (mes anterior completo).
- **Varias guías en un filtro:** los campos numéricos enteros aceptan valores separados por coma o
  pegados de una columna de Excel (máximo 400). Buscando por guía se exporta todo el historial y sin
  límite de registros.
- **Filtro Ecosistema** en Pedidos y Liquidaciones, con **varios ecosistemas** a la vez: se envía
  como la lista de tiendas de esos ecosistemas que el usuario tiene asignadas. Solo salen los
  ecosistemas con tiendas del usuario y se controla que las tiendas quepan en la dirección de la
  exportación.
- **Revisión de guías y preenvíos:** al agregarlos se revisa cuáles existen en las tiendas del
  usuario; si faltan, se puede seguir solo con los que sí existen o corregir. Buscando por preenvío
  también se exporta todo el historial y sin límite.
- **Ayudas al pasar el mouse** (directiva `appAyuda`) en lugar del `title` del navegador; los rangos
  de fecha muestran sus fechas exactas.
- **Teclado en Filtros avanzados:** flechas y Enter para elegir el campo, Enter en el valor agrega el
  filtro y Ctrl+Z deshace el pegado de guías.
- **Permisos por rol** en colecciones (`ListaColecciones.Roles`) y en campos
  (`ConfiguracionCamposColeccion.Roles`).
- **Resumen "Así queda tu exportación"** con el panel "Registros a exportar" (número, barra de
  capacidad verde/naranja/roja, Columnas, Celdas, Aún caben y estado) en todas las colecciones.
- **Buscador de columnas** (sin mayúsculas, tildes ni espacios, con la coincidencia marcada) y
  **lista de formatos** con nivel ALTO / MEDIO / BAJO.
- Accesos **"Ir directo a"** en el encabezado, pastilla **"Ir a exportar"**, aviso **"Primero
  selecciona una colección"** y pregunta al exportar si quedó un **filtro sin agregar**.
- **Mensaje al equipo de desarrollo** cuando se necesita más del límite: llega como notificación de
  la campana con lo que se intentaba exportar, y la respuesta del equipo le llega a quien lo envió.
- **Campana de notificaciones** en el header (reemplaza la campana fija con el "1"): contador de
  nuevas, pestañas Pendientes / Historial (últimas 20), detalle con el contexto, respuesta obligatoria
  al atender una solicitud y "Entendido" para las respuestas. Revisa cada 2 min (rol Desarrollador) o
  5 min (los demás), solo con la pestaña visible. Colección nueva `NotificacionesPlataforma`.
- **Aviso de notificaciones** (`AvisoNotificacionService`): tarjeta arriba a la derecha con icono de
  color, X para cerrar y barra de tiempo.
- **Celular:** listas como paneles desde abajo, calendario del teléfono, columnas en 2 por fila e
  información de uso plegable.
- **Tour guiado** de la pantalla (14 pasos, incluida la campana de notificaciones), con botón que
  late la primera vez.

### Cambios

- Se quitó **"Exportar Servidor"** (botón y flujo en `export-runner`): el backend `exportReportes`
  respondía 504 a los 29 segundos aun con pocos registros.
- Tour guiado (componente compartido): no deja mover la página mientras está abierto, oscurecido de
  una sola pieza y tarjeta centrada en celular. Afecta también a los tours de Pautas y Bodegas.

### Correcciones

- Buscar por guía daba "No hay datos" porque se aplicaba el rango "Este mes"; ahora se busca en todo
  el historial.
- `localStorage` de exportaciones viejas nunca se borraba (no leía bien la hora del `exportId`);
  ahora se borra a los 30 minutos.

### Documentación

- **Export data** actualizada: partes de la pantalla, límites, rangos, panel de registros, varias
  guías, Ecosistema, roles, mensaje al equipo, celular, tour y pruebas.
- **Export runner** sin el flujo de "Exportar Servidor".
- **Tour guiado:** nueva fila en el historial de cambios.
- Nuevas páginas: **Core → Servicio de Notificaciones**, **components → Campana de Notificaciones**
  y **Gestion de datos → Directiva ayuda flotante**.

---

## [2026-10-15] — Estandarización de dirección: tipos de dirección, manzana, barrio o vereda

### Nuevas funcionalidades

- **Dos tarjetas en el Constructor** para elegir cómo es la dirección, cada una con ejemplos:
  **Dirección numerada** (lleva `#`, ej. `Calle 45 # 7 - 20`) y **Manzana, barrio o vereda**
  (no lleva `#`, ej. `Mz 8 Lt 2 Casa 4`, `Vereda La Esperanza`). Siguen los dos tipos de la guía
  del formulario de Base Ventas.
- **Dirección por lugar:** tipo de lugar (barrio, urbanización, conjunto, sector, vereda,
  corregimiento, finca, parcelación, batallón), nombre del lugar obligatorio, manzana, lote, casa,
  km, calle de referencia y referencia. Arma, por ejemplo, `MZ 8 LT 2 CASA 4 BARRIO BELÉN` o
  `VEREDA LA ESPERANZA CASA 5`, y avisa si falta el lugar o un número.
- **Tour guiado** (botón **?**) con los pasos de los dos modos y de las dos tarjetas.
- **Aviso al salir** con datos escritos (X, Cancelar, clic fuera o Escape), con flechas entre
  "Salir" y "Seguir editando".

### Cambios

- **Manzana en texto libre:** `CL 3 MZ 1 LT 4 CS 6` ya no pide distanciador y sale con confianza
  alta; `MZ 8 LT 2 CS 4, EL POZON` toma el barrio después de la coma y, sin barrio, avisa que es
  obligatorio y baja la confianza.
- Los complementos salen de mayor a menor unidad (`MZ → LT → TO → BL → CS → PI → AP…`); antes la
  casa podía quedar antes que la manzana.
- Se quitan los `#` y `-` sueltos que dejaba el formulario viejo (`MZ 05 # LOTE 5 - ETAPA 4` →
  `MZ 5 LT 5 ETAPA 4`).
- Escape cierra una ventana a la vez: tour, aviso y por último el modal.
- Nuevo diseño del modal: fila de la vía con etiquetas encima, letras más grandes, ventana de 880 px
  y diseño celular (tarjetas una debajo de otra, campos a 16 px, pantalla completa en celulares
  pequeños).

### Documentación

- **Estandarizacion de direcciones** (componente) y **Estandarizador de direcciones** (servicio)
  actualizados.
## [2026-10-09] — Layout: rediseño del menú lateral y la barra superior

### Nuevas funcionalidades

- **Buscador del menú** con atajo **Ctrl + B** (**Cmd + B** en Mac): abre la barra con el cursor
  en el buscador, los resultados salen agrupados por sección (ej. "Mi Tienda › Pedidos Masivos")
  y Escape borra y cierra.
- **Celular:** el menú es un cajón completo (300 px u 85 % de la pantalla) que se cierra al
  elegir una opción o deslizando el dedo a la izquierda. La barra superior muestra ☰, logo y
  acciones sin descuadrarse.

### Cambios

- El menú se abre con la clase `abierta` en vez de `:hover`: solo si el mouse se queda encima
  150 ms, con 120 ms de margen antes de cerrarse. Ya no parpadea.
- Apertura por capas (logo con máscara, buscador y textos en cascada, flechas al final), barrita
  azul en la sección actual, opción activa en morado y subgrupos con línea de árbol.
- Barra superior blanca de 56 px, botones redondos lila y píldora de usuario con avatar.
- El comportamiento del menú pasó a la nueva directiva `SidebarInteraccionDirective` y los estilos
  del layout a la carpeta `estilos/` (7 archivos por tema).
- **Seguridad:** `AuthGuard` solo deja pasar sin sesión la ruta exacta `/export-runner`; antes
  bastaba con que apareciera en cualquier parte de la URL, incluido el hash.

### Correcciones

- Clics perdidos: si el menú se mueve mientras se hace clic, la opción igual se abre.
- "Primer clic gastado" al abrir un grupo después de cerrar la barra.
- En celular había que tocar dos veces para ver el menú completo.

### Documentación

- Nueva sección **Frontend → Layout** con **Menú lateral (Default Layout)** y **Barra superior
  (Default Header)**.
- **Rutas y navegación:** nueva sección sobre `AuthGuard` y `/export-runner`.
- **Estructura de módulos:** enlaces a las páginas del layout.

---

## [2026-10-09] — Header: buscador de guía de transportadora ("Consultar guía")

### Nuevas funcionalidades

- **Botón "Consultar guía"** en el header, antes de los avisos y separado por una línea.
  Abre el nuevo modal `ConsultaGuiaModalComponent`: el usuario escribe o pega el número
  de la guía y ve los datos del pedido (transportadora, tienda, estado con color y fecha),
  el link del PDF con **Abrir** y **Copiar**, y la vista previa del PDF en computador.
- Búsqueda por `Numeropreenvio` en `PedidosInter` con el índice `Numeropreenvio_1`,
  pidiendo solo los 8 campos que usa el modal: **113 ms** y **~1 KB** de respuesta.
- **Solo guías de mis tiendas:** la búsqueda se filtra por `tiendas_asignadas`, como en
  la pantalla de Pedidos. Si la guía es de otra tienda, una segunda consulta que solo pide
  el número confirma que existe y se muestra "Esta guía no pertenece a tus tiendas", sin
  ningún dato de ella. Los usuarios con `Todas` ven cualquier guía.
- **Recientes:** las últimas 5 guías encontradas, por usuario y solo durante la sesión
  (`sessionStorage`), con botón Limpiar.
- Mensajes distintos para guía inexistente, guía sin PDF, guía de otra tienda, búsqueda
  que tarda (504 / `TimeoutError`) y tiendas todavía sin cargar.

### Cambios

- Enter busca y, con la guía ya mostrada, un segundo Enter abre el PDF.
- El número se limpia de espacios, saltos de línea y guiones antes de buscar.
- La vista previa del PDF no se muestra en celular (Chrome de Android no tiene visor) ni en
  pantallas táctiles angostas; queda el botón Abrir.
- Accesibilidad: Escape cierra, el foco no se sale del modal con Tab y se respeta
  `prefers-reduced-motion`.

### Documentación

- Nueva página **Frontend → Componentes → Consultar Guía (modal del header)**, con el
  flujo, los estados, el filtro por tiendas (y su nota de seguridad), Recientes, la vista
  previa y las 31 pruebas unitarias.
- Agregada una referencia al modal en **Logística → Consultar Guía**.
## [2026-10-02] — Facturas transportadoras: validación de encabezados en la importación

### Nuevas funcionalidades

- **Validación de encabezados** en `uploadFile()` de los tres componentes de importación
  de facturas (Envía, Inter y genérico — Servientrega y D2E), antes de mapear las
  columnas. Dos validaciones: (1) la primera fila debe ser de encabezados (texto, sin
  celdas vacías) → alerta `Archivo sin encabezados`; (2) los encabezados deben existir
  en el `columnMapping` y venir los obligatorios → alerta `Encabezados incorrectos` con
  las listas **No reconocidos** y **Faltan obligatorios**. Si falla, no se guarda nada y
  se deja un `console.warn` para diagnóstico.
- Nuevo campo opcional `columnasOpcionales?: string[]` en `TransportadoraStrategy`: cada
  transportadora declara qué columnas no son obligatorias. `ServientregaStrategy` lo usa
  para `CODIGOCENTROCOSTO` y `NOMBRECENTROCOSTO` (las otras 29 son obligatorias). D2E no
  lo define, así que sus 9 columnas siguen siendo obligatorias.

### Cambios

- **X-Cargo fuera de servicio** (ya no se usa en la empresa): se comentó, con la nota
  `FUERA DE SERVICIO POR EL MOMENTO`, el bloque HTML "FACTURACIÓN X-CARGO", el import de
  `ImportacionFacturasXcargoComponent`, su entrada en `imports` y la llamada a
  `fetchTableDataXcargo()` en `ngOnInit` (evita una consulta inútil a `FacturacionXcargo`).
  La carpeta del componente no se tocó.
- En el componente genérico, la validación anterior (mensaje genérico `Documento no válido`)
  se reemplazó por la Validación 2 con mensaje detallado. La comparación sigue siendo
  exacta (distingue mayúsculas).
- Un archivo con columnas fuera del `columnMapping` ahora se **rechaza**; antes se
  aceptaba y se guardaba con el nombre que trajera el Excel.
- Se eliminó un bloque de código comentado de manejo de fechas (`ADM_FechaGrabacion`) en
  el componente de Envía: estaba copiado de otro módulo y nunca se ejecutaba.

### Correcciones

- Error `toLowerCase is not a function` al importar el Excel de Envía: el archivo no tenía
  fila de encabezados, la primera fila eran datos con números y el código la trataba como
  títulos.
- Agregado `ValorComercial` al `columnMapping` de Inter: existía en la base de datos y
  faltaba en el mapeo.

### Documentación

- Nuevas páginas **Frontend → Componentes → Importación Facturas Inter** e
  **Importación Facturas Envía**, con las validaciones y las columnas obligatorias.
- Actualizadas **Importación Facturas Genérico** (validaciones y `columnasOpcionales`),
  **Facturas Transportadoras** (X-Cargo fuera de servicio y cómo reactivarlo) y su ADR.

## [2026-11-24] — Motor de experiencias y experiencia «Aurora» (front)

### Nuevas funcionalidades
- **Motor de experiencias** en el front: selector de experiencia, preferencia guardada en el servidor (`GET/PUT preferencias/mia`), shells y versiones de vista por experiencia.
- **Experiencia Aurora** (estado `borrador`): paleta lima, negro y blanco, riel de 7 iconos con panel, Billetera con saldo disponible, pedidos con etapas y tabla de filas altas, versiones propias de Productos y Proveedores.

### Cambios
- La experiencia `clasica` (plataforma actual) no cambia para el usuario. El layout pasa a carga diferida.

### Documentación
- [Motor de experiencias y experiencia Aurora](../frontend/experiencias/experiencia-aurora.md): cómo funciona, dónde está cada cosa, reglas y cómo agregar una vista o una experiencia.

---
## [2026-10-17] — Propuesta: Sistema de Experiencias y seguridad de accesos

### Documentación
- **Sistema de Experiencias (propuesta, pendiente de aprobación):** qué es, ADR-001, estructura del proyecto,
  crear una vista, crear una experiencia, reglas de cambio entre experiencias, tokens y estilos, seguridad por
  diseño, buenas prácticas, migración de vistas, ejemplo con `tienda/pedidos` y plan de implementación.
- **Seguridad y accesos (propuesta):** modelo objetivo de autorización en el servidor.
- **Plantilla nueva:** documentación de vista del Sistema de Experiencias.
- **Estilos y SCSS:** ahora enlaza al estándar de tokens.

---

## [2026-10-14] — Pauta: validaciones de la vista y nueva importación con previsualización

### Nuevas funcionalidades

- **Previsualización editable al importar:** antes de guardar se ven todas las filas del Excel;
  cada celda se valida mientras se escribe y los errores salen en rojo con un mensaje corto
  ("Solo números", "Obligatorio"). Solo se deja importar cuando no queda ningún error.
- **Corregir automáticamente:** deja solo los dígitos en los montos e Idtienda
  (`1.500.000` → `1500000`); las celdas corregidas quedan en verde con "Antes: …".
- **Verificación de tiendas:** el nombre de la tienda se llena solo con el Idtienda (una sola
  consulta para todo el archivo) y se marca "Tienda no existe", "Tienda inactiva" o
  "No es tu tienda".
- Filtro **Solo errores**, **Eliminar fila** con Deshacer, **Agregar fila** y confirmación
  al cerrar con cambios sin importar.
- Zona para **arrastrar y soltar** el Excel y errores del archivo dentro del modal con temblor.
- **Tour guiado** en la vista y en el modal.
- **Celular:** la tabla de Pauta se ve como tarjetas con el total de cada registro, el
  calendario y el modal salen como hoja desde abajo.

### Cambios

- La vista carga **todas** las páginas de pauta (8 en paralelo, Zstd y solo los campos de la
  tabla), con barra "Cargando registros… X de N" y aviso con Reintentar si alguna no llega.
  El contador, los totales, el filtro y la descarga usan todos los registros.
- Los montos solo aceptan números enteros, al editar y al importar (nueva directiva
  `appCampoSoloNumeros` con aviso toast).
- Encabezados exactos de la plantilla: se rechazan columnas faltantes, no permitidas,
  repetidas o con datos sin nombre.
- Organización del módulo: llamadas al backend en `PautaRepository`, lectura y validación del
  Excel en servicios, modelos en `models/` y estilos partidos en `estilos/`.

### Correcciones

- El campo `Otros` se leía como `Otro`: la columna, el total y la descarga salían vacíos.
- Los totales ya no se vuelven `NaN` con montos viejos mal guardados (ej. `1.500.000`); esos
  valores se ven en rojo para corregirlos.
- Al guardar una fila con un monto inválido ya no queda `NaN` en la tabla.

### Documentación

- **Vista Pauta** y **Importacion Pauta** actualizadas.
- Nuevas páginas en **Frontend → Vistas → Tienda → Pauta:** Modelos, Repositorio, Lectura de
  Excel, Validacion de filas, Aviso toast y Directiva solo numeros.

---

## [2026-09-21] — Dominio Datos: API backend para publicar/versionar reportes analíticos

### Nuevas funcionalidades

- **Nueva Lambda `ApiLambdaPublicarReporteAnalytics`** (dominio Datos): mueve al backend
  el flujo de publicar/versionar reportes analíticos, que hasta ahora corría 100% en el
  cliente (Angular subía directo a S3/Mongo, sin control server-side). Presigned URL de
  S3 en 2 pasos (`solicitar-carga` → `PUT` directo a S3 → `confirmar-carga`) para evitar
  el límite de payload de API Gateway con reportes de hasta 15 MB. Port literal de las 8
  reglas de validación de contenido del sanitizador Angular (`endurecerHtml`), 8/8
  verificadas idénticas contra el archivo fuente.
- Nuevo dominio **Datos** en PreProd: CloudFormation (`datos-infra-preprod.yaml`) +
  pipeline GitHub Actions (`deploy-datos-preprod.yml`) desde cero, siguiendo la receta
  estándar del repo. Primera lambda del repo que crea su propio rol IAM por CFN (los
  demás dominios reusan roles pre-creados a mano).
- Nuevo campo `Autor` en `CargasReportesAnalytics`, para auditoría legible (email/username)
  sin tener que cruzar el `sub` contra `Users`.

### Cambios

- **Modelo de autenticación rediseñado** durante la construcción: de un diseño con
  Cognito Authorizer + colección `IntegracionesExternas` propia, a decodificar el `sub`
  del JWT sin verificar firma y exigir rol (`Jefe Datos`/`Desarrollador`/`CEO`) en
  `Users` — consistente con cómo funciona el resto de la plataforma hoy (ningún endpoint
  tiene Authorizer nativo). Ver ADR-001.
- `MONGODB_CONNECTION_STRING` migrado a cifrado AES256-ECB (`Seguridad.Encripcion.EncripcionAES`),
  estándar ya usado en el resto del repo para secretos en variables de entorno.
- Respuestas de error migradas de objetos anónimos a records tipados (`ErrorResponse`,
  `ValidacionRechazadaResponse`), consistente con el resto de lambdas del repo.

### Correcciones

- **Bug crítico de despliegue**: el handler usaba tipos de evento API Gateway V1
  (`APIGatewayProxyRequest`) contra una integración real V2 (`PayloadFormatVersion:
  "2.0"`) — `request.HttpMethod` quedaba siempre vacío y toda petición real caía en
  `405 RUTA_NO_ADMITIDA`, aunque los 96 tests unitarios (con eventos V1 simulados)
  pasaban en verde. Detectado en la primera prueba real contra PreProd con Postman.
  Migrado a `APIGatewayHttpApiV2ProxyRequest`/`Response`.
- `ApiLambdaGetObjectMetadataAOT` (necesaria para que Angular lea el HTML ya publicado)
  no existía en la cuenta AWS de PreProd — replicada manualmente desde Producción
  (mismo paquete `dotnet8`) con ruta `POST /getObject` en el Gateway de PreProd.
  Pendiente formalizar en IaC.

### Documentación

- Nueva sección **Backend → Lambdas .NET → LogiGho → ApiLambdaPublicarReporteAnalytics**:
  visión general con contrato completo de los 2 endpoints, flujo punta a punta, las 8
  reglas de validación, casos de uso (Solicitar Carga, Confirmar Carga), modelos de
  dominio, repositorios, servicios de infraestructura, y ADR-001 (autenticación).

---

## [2026-09-16] — Liquidaciones: motor Dinámico (TCC) conviviendo con el motor Legacy

### Nuevas funcionalidades

- **Motor Dinámico de liquidaciones**, dentro de la misma Lambda `ApiLambdaLiquidacionesLogighoAOT` (patrón Strangler Fig, ver ADR-001): dominio limpio (modelos, calculadoras, políticas de peso, validadores), configurable por transportadora vía `ConfiguracionLiquidacionTransportadora` (`Dinamica`/`Legacy`/`Sombra`/`Deshabilitado`). Liquida hoy TCC; el motor Legacy sigue intacto para Interrapidísimo, Envía y Servientrega.
- **Módulo frontend "Costos Transportadora"** (`director-de-operaciones`): Hub de transportadoras + panel de 5 pestañas (Configuración General, Trayectos, Tarifas por Tienda, Simulador de Liquidación, Auditoría de Excepciones) para configurar el motor Dinámico sin desplegar código.
- **Dominio AWS `financiero`** en PreProd: Lambda + Step Function `Financiero-PreProd`, para ejecutar liquidaciones de prueba (todas las pendientes, o una lista puntual de guías) sin tocar producción.

### Correcciones

- `TarifaTransportadoraTienda.Trayectos` e `IncrementosPeso` cambiados de `IReadOnlyList<T>` a `List<T>` — Newtonsoft no puede poblar una `ReadOnlyCollection` al deserializar directo desde Mongo (`JsonSerializationException` real visto en CloudWatch). Se agregaron 3 tests de regresión que deserializan JSON con forma real, cerrando el hueco de cobertura que dejó pasar el bug.
- `URL_SERVICIO_AWS` agregada al template de `financiero-infra-preprod.yaml` — faltaba para que el camino legacy no-TCC (`Generico.consumoGenerico`) pudiera actualizar inventario cuando se mezclan pedidos legacy y TCC en la misma ejecución.

### Documentación

- Nueva sección **Backend → Lambdas .NET → LogiGho → ApiLambdaLiquidacionesLogighoAOT**: visión general con diagrama de flujo estilo BPMN, motor Legacy, motor Dinámico completo (orquestador, modelos, calculadoras, políticas de peso, validación, infraestructura), despliegue y operación en PreProd, ADR-001.
- Nueva sección **Frontend → Director de Operaciones → Costos Transportadora**: componente principal, las 5 pestañas, modelos, servicio de estado, ADR-001.
- Nueva página **Frontend → Analytics → Liquidaciones (Power BI)**.
## [2026-09-09] — Cotizador con/sin recaudo: Envía real + Strategy + reglas de forma de pago

### Nuevas funcionalidades

- **Envía ahora cotiza real** en `ApiLambdaCotizarEnvia` — antes el orquestador estimaba geográfico porque el request no traía los campos de cuenta requeridos y no se distinguía el error de negocio del éxito.
- **Con/sin recaudo en las 3 transportadoras** (`Common.ConRecaudo`): antes solo existía visualmente para Envía y ni siquiera se aplicaba de verdad.
- Backend: patrón **Strategy** (`ICotizadorProveedor` + `RegistroCotizadores`) para desacoplar cada transportadora del orquestador. `DirectFunction` bajó de ~200 a ~55 líneas.
- Backend: `EnviaCuentaResolver` resuelve la cuenta de Envía (2 cuentas globales) según `ConRecaudo` — con la **semántica invertida** de Envía (Crédito = con recaudo, Contraentrega = sin recaudo).
- Front: paso 3 del modal de creación de pedidos extraído a `PasoCotizacionComponent`, con badge de tarifa más económica y botón de desglose crudo (gateado por rol, no por backend).
- Front: nuevo módulo `reglas-modalidad-pago.ts` — single source of truth de cómo el switch de recaudo se traduce a "Forma de pago" por transportadora en el paso 4 (Guía).

### Correcciones

- Envía respondía `200 OK` con error de negocio (peso fuera de rango, etc.) y el orquestador lo leía como cotización válida con flete $0 — nueva `EnviaLiquidacionException`.
- Interrapidísimo: el cliente HTTP mandaba `ValorContraPago` en el campo que debía llevar `ValorDeclarado` — separados en el DTO y el mapeo. Eliminado `IdFormaPago` (campo muerto).
- **Bug de producción**: guía de Envía quedaba forzada a `FORMA DE PAGO = CREDITO` / `APLICA CONTRA PAGO = NO` sin importar el switch del usuario, por un bloque de cálculo duplicado en `generarGuia()`. Corregido centralizando la regla en `reglas-modalidad-pago.ts`.

### Documentación

- Actualizados `ApiLambdaOrquestadorCotizaciones.md`, `ApiLambdaCotizarEnvia.md`, `ApiLambdaCotizarInterrapidisimo.md`, `ApiLambdaGenerarCotizacion.md`.
- Nuevo [ADR-001 — Strategy para cotizadores y semántica de recaudo](../backend/lambdas-dotnet/aplicacion/Cotizacion/FuncionesCotizar/ApiLambdaOrquestadorCotizaciones/ADR-001-strategy-cotizadores.md).
- Nuevas páginas front: [paso-cotizacion.md](../frontend/components/paso-cotizacion.md), [cotizacion-service.md](../frontend/core/cotizacion-service.md), [reglas-modalidad-pago.md](../frontend/core/reglas-modalidad-pago.md). Actualizado `modal-creacion-pedidos.component.md`.

---

## [2026-09-02] — DevolucionesMasivo: confiabilidad de Inter (token real, reintentos, fallback cruzado)

### Correcciones

- **Token de Inter vencía en 20 minutos según el código, en 30 segundos según Inter real** (confirmado decodificando el JWT que devuelve `GenerarTokenTemporal`) — causaba 401 masivos en cargas de más de 30s de duración. `_tokenVence` bajado a 20s.
- Fallos HTTP de `ClienteInter` (rastreo y estados) no dejaban ningún rastro en logs cuando Inter respondía distinto de 2xx — ahora se loguea `statusCode` y cuerpo de la respuesta en cada intento fallido.
- Sin reintentos ante `429`/`5xx` de Inter: ahora hasta 4 intentos con backoff exponencial + jitter, respetando `Retry-After`.
- Tráfico sostenido sin pausas entre tandas (`SemaphoreSlim` sin cortes) podía seguir gatillando 429 con lotes de 200+ guías — ahora hay pausa configurable entre tanda y tanda (`PAUSA_ENTRE_PETICIONES_INTER_MS`).
- Guías rechazadas por la transportadora asignada (`ErrorConsultaExterna`, ej. 400 explícito) o sin ningún formato reconocido (`GuiaNoExisteEnSistema`) no se reintentaban contra otra transportadora — solo cubría `SinGuiaOriginalEnRespuesta`. Ahora los 3 motivos disparan el fallback cruzado, con Inter primero por volumen.

### Cambios

- `CONCURRENCIA_INTER` por defecto bajada de 10 a 5 en código y en ambos entornos (prod/preprod).

### Documentación

- [ADR-005](../backend/lambdas-dotnet/aplicacion/Logigho/ApiLambdaDevolucionesMasivo/adr/ADR-005-confiabilidad-inter.md) con el diagnóstico completo. Actualizados `clientes-transportadora.md`, `worker-handler.md` y la tabla de variables de entorno del módulo.

---

## [2026-07-27] — Pancake: doble escritura de páginas, fix de ventana y endpoint on-demand

### Nuevas funcionalidades

- **Endpoint on-demand** `ApiLambdaConsultarEstadisticasPagina` (API Gateway `POST`): trae estadísticas frescas de una página (hoy / ayer / rango personalizado) **sin persistir**, con fallback de token de página.
- `ApiLambdaListarPaginasPancake` ahora hace **doble escritura** Mongo + Aurora MySQL.

### Correcciones

- Ventana `cierre_dia_anterior`: `until` corregido de `00:00:00` del día siguiente a `**23:59:59`** del mismo día — Pancake ya no arrastra gasto del otro día.

### Documentación

- Nueva página **Endpoint on-demand (API)** en Backend → Integración Pancake; actualizadas las páginas de `ListarPaginasPancake` (SQL) y `CalcularVentanaTiempo` (fix `until`).

---

## [2026-07-13] — Integración Pancake (estadísticas de campañas)

### Nuevas funcionalidades

- Pipeline serverless de **5 lambdas .NET 8** que recolecta las estadísticas de campañas de Pancake (`pages.fm`) 4 veces al día (7am/9am/2pm/5pm hora Colombia), orquestado con **AWS Step Functions** y agendado con **EventBridge Scheduler**.
- **Doble escritura** de estadísticas por campaña: MongoDB + **RDS Aurora MySQL** (patrón Composite, best-effort, UPSERT idempotente, modo inerte plug-and-play).

### Documentación

- Nueva sección **Backend → Integración Pancake**: visión general con diagrama de arquitectura, una página por lambda, orquestación (Step Functions + ASL + EventBridge) y guía de operación (ejecución manual, agregar franjas, monitoreo y troubleshooting).

