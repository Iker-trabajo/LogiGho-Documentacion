# Dropshipping en un solo módulo (front) — diciembre 2026

## [2026-12-22] — Dropshipping con pestañas, proveedores públicos o privados y foto de la tienda

**Estado:** en la rama `feature/proveedores-hub` del front, sin PR todavía. **No está en PreProd ni en producción.** Revisado en local contra los datos de PreProd.

Documentación: [Dropshipping](../frontend/views/dropshipping/hub/dropshipping-hub.md) · [Proveedores](../frontend/views/dropshipping/proveedores/proveedores.md) · [Productos](../frontend/views/dropshipping/productos/productos.md) · [Campos de AccesoProveedores](../frontend/views/dropshipping/hub/accesoproveedores-campos.md) · [Visibilidad de proveedores](../frontend/core/visibilidad-proveedores.md) · [Foto de la tienda](../frontend/components/foto-tienda.md).

### Nuevas funcionalidades
- **Dropshipping** (`/app/dropshipping/hub`): Proveedores, Productos, Catálogo Compartido y Administrar comunidades como pestañas de un solo módulo, con buscador «/» y cifras de cada pestaña.
- **Proveedores:** el catálogo de cada proveedor se abre en la misma página, con el producto en grande y **Generar pedido**.
- **Proveedor público o privado:** el `Administrador` lo define uno por uno o publica los de un ecosistema (colección nueva `AccesoProveedores`). Sin definir no les aparece a los vendedores.
- **Crear comunidades:** además de `CEO` y `Desarrollador`, puede hacerlo quien tiene una tienda Proveedor activa, solo para sus tiendas.
- **Foto de la tienda**, opcional: al crearla en Administración, Mi perfil o Accesos en LOGI, y tocando su tarjeta en Mi perfil. Se guarda en el bucket nuevo `archivos-tiendas` y el enlace en `Tienda.FotoUrl`.
- Versiones **Aurora** y **Ámbar** de todas las pestañas, celular y traducciones es / en / pt.

### Cambios
- Las direcciones `/app/dropshipping/proveedores`, `/productos` y `/product-hub` llevan a su pestaña.
- **Productos:** las tiendas de tipo `Propia` también ven los productos públicos; antes solo veían los suyos.
- **Acceso a módulos:** el módulo nuevo decide el permiso de sus pestañas; mientras no exista en `Modulo`, cada una usa el permiso del módulo que tenía antes.
- **Cambio de experiencia:** una ruta con `mantenerAlCambiar` deja a la persona en la misma pantalla. Solo lo usa Dropshipping.
- **Creación de pedidos** (1 a 1, Generar pedido, importación, carga de guías y flujo masivo): no ofrecen ni aceptan productos de proveedores privados sin autorización.
- Logi: frases del menú, consejos, recorridos y dos guías nuevas.

### Correcciones
- Un producto sin `perfilproducto` ya no detiene la carga de Productos ni de Generar pedido (*«Cannot read properties of undefined (reading 'trim')»*).
- Un vendedor ya ve proveedores que no son tiendas suyas: antes la consulta solo traía los que tenía asignados.

### Pruebas
- Pruebas relacionadas (2026-12-22): **880 en verde** (Dropshipping, Mi perfil, Logi, reglas de `core/domain`, visibilidad, acceso a módulos y experiencias).
- Pasan la compilación, `npm run test:i18n` y `npm run test:arquitectura`.
- Foto de la tienda: subida y vista en Mi perfil contra PreProd.

### Pendiente
- Abrir el PR.
- Producción: crear el módulo en `Modulo`, definir los proveedores en `AccesoProveedores` e inactivar los tres módulos de antes, en ese orden y con el código ya publicado.
- Confirmar que `putObject` puede escribir en `archivos-tiendas` (producción).
- Backend: aplicar la visibilidad de proveedores en el servidor; hoy es solo de pantalla.

### Documentación
- Nuevos: [Dropshipping](../frontend/views/dropshipping/hub/dropshipping-hub.md), [Proveedores](../frontend/views/dropshipping/proveedores/proveedores.md), [Productos](../frontend/views/dropshipping/productos/productos.md), [Campos de AccesoProveedores](../frontend/views/dropshipping/hub/accesoproveedores-campos.md), [Visibilidad de proveedores](../frontend/core/visibilidad-proveedores.md) y [Foto de la tienda](../frontend/components/foto-tienda.md).
- Actualizados: [Explorar comunidades](../frontend/views/dropshipping/product-hub/explorar-comunidades.md), [Detalle de comunidad](../frontend/views/dropshipping/product-hub/comunidad-detalle.md), [Gestión de comunidad](../frontend/views/dropshipping/product-hub/gestion-comunidad.md), [Administrar comunidades](../frontend/views/administracion/administrar-comunidades/administrar-comunidades.md), [Modal Comunidad](../frontend/views/administracion/administrar-comunidades/components/comunidad-form-modal.md), [Tiendas, Roles y Usuarios](../frontend/views/administracion/ventanas-tiendas-roles-usuarios/ventanas-tiendas-roles-usuarios.md), [Mi perfil](../frontend/views/tienda/perfil/perfil.md), [Accesos en LOGI](../frontend/components/accesos-logi.md), [Forma de la tienda](../frontend/core/forma-tienda.md), [Acceso a módulos](../frontend/core/acceso-modulos.md), [Modal de creación de pedidos](../frontend/components/modal-creacion-pedidos.component.md), [Importación de pedidos](../frontend/components/importacion-pedidos.component.md), [Carga-guías](../frontend/views/tienda/pedidos-masivo/carga-guias/carga-guias.md), [Reglas de cambio](../frontend/experiencias/reglas-de-cambio.md), [Experiencia Aurora](../frontend/experiencias/experiencia-aurora.md), [Logi](../frontend/components/logi/logi.md) y [Variables de entorno](../guias/variables-entorno.md).
