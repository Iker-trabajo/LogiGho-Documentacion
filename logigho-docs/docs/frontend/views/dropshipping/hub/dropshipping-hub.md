---

## Autor: Yadilton Torres

Fecha creacion: 2026-12-22  
Estado: desarrollo  
Tipo: vista

# Vista: Dropshipping (módulo con pestañas)

**Selector:** `app-dropshipping-hub`  
**Ubicación:** `src/app/views/dropshipping/hub/`  
**Ruta:** `/app/dropshipping/hub`  
**Acceso:** módulo de la colección `Modulo` con la ruta `/app/dropshipping/hub`; la pestaña **Administrar comunidades** la ven `CEO`, `Desarrollador` y quien tiene una tienda Proveedor

---

## ¿Qué hace?

Reúne en **un solo módulo** lo que antes eran pantallas separadas de dropshipping. Cada una es una pestaña con su propia dirección:

| Pestaña | Ruta | Qué muestra |
| --- | --- | --- |
| Proveedores | `/app/dropshipping/hub/proveedores` | Los proveedores que la persona puede ver y su catálogo (ver [Proveedores](../proveedores/proveedores.md)) |
| Productos | `/app/dropshipping/hub/productos` | Los productos que puede vender (ver [Productos](../productos/productos.md)) |
| Catálogo Compartido | `/app/dropshipping/hub/catalogo` | Las comunidades de Product HUB (ver [Explorar comunidades](../product-hub/explorar-comunidades.md)) |
| Administrar comunidades | `/app/dropshipping/hub/comunidades` | Crear, editar y activar comunidades (ver [Administrar comunidades](../../administracion/administrar-comunidades/administrar-comunidades.md)) |

El detalle y la gestión de una comunidad también viven dentro del módulo: `hub/catalogo/comunidad/:id` y `hub/catalogo/comunidad/:id/gestion`.

El módulo pone el marco (encabezado, pestañas, cifras y buscador). Cada pestaña **carga sus datos al abrirse**, con las mismas consultas de la pantalla que ya existía.

---

## Archivos

```
dropshipping/hub/
  dropshipping-hub.component.ts / .html / .spec.ts
  dropshipping-hub.estado.ts
  styles/dropshipping-hub.scss, dropshipping-hub.mobile.scss, dropshipping-hub.temas.scss
  styles/_dh-colores.scss, _dh-comun.scss, _dh-hoja.scss
  componentes/fachada-tienda/
  componentes/producto-grande/       (+ .spec.ts)
  visibilidad/                       (+ visibilidad.spec.ts)
    visibilidad.estado.ts
    barra-visibilidad/, etiqueta-visibilidad/, ventana-visibilidad/, publicar-ecosistema/
  vistas/                            (+ vistas-hub.spec.ts)
    proveedores-hub/, productos-hub/, explorar-comunidades-hub/,
    comunidad-detalle-hub/, gestion-comunidad-hub/, administrar-comunidades-hub/
    hub-presentacion.ts, hub-directivas.ts
```

| Archivo | Responsabilidad |
| --- | --- |
| `dropshipping-hub.component.ts` / `.html` | Marco: encabezado, pestañas según permisos, tira de cifras, buscador «/» y avisos cortos |
| `dropshipping-hub.estado.ts` | Estado de presentación: cada pestaña le cuenta al marco a qué hora cargó, sus cifras, qué se puede buscar y con qué función se recarga. No consulta ni guarda nada |
| `vistas/*-hub/` | Versión clásica de cada pestaña. **Solo pintan**: heredan del componente que ya existía y cada control llama al mismo método |
| `vistas/proveedores-hub/proveedores-mercado.base.ts` | Base común de Proveedores en Aurora y Ámbar |
| `vistas/hub-presentacion.ts` | Ayudas de pantalla: iniciales, color, tamaño del catálogo, precios y agotado |
| `vistas/hub-directivas.ts` | `dhContar` (número que cuenta hasta su valor) y `dhInclinar`. Respetan «menos movimiento» |
| `visibilidad/` | Panel del Administrador para dejar un proveedor público o privado (ver [Visibilidad de proveedores](../../../core/visibilidad-proveedores.md)) |
| `componentes/fachada-tienda/` | `app-fachada-tienda`: foto de la tienda o, si no tiene o no carga, su dibujo |
| `componentes/producto-grande/` | `app-producto-grande`: producto en grande que usan las tres experiencias |

---

## Rutas

- Cada pestaña usa `VistaHostComponent` con sus versiones por experiencia (`clasica`, `aurora`, `ambar` y `nova`), como las demás vistas con experiencias (ver [Experiencias](../../../experiencias/index.md)). `nova` sigue mostrando los componentes originales.
- **Las direcciones de antes siguen funcionando** y llevan a la misma pantalla dentro del módulo:

| Antes | Ahora |
| --- | --- |
| `/app/dropshipping/proveedores` | `/app/dropshipping/hub/proveedores` |
| `/app/dropshipping/productos` | `/app/dropshipping/hub/productos` |
| `/app/dropshipping/product-hub` (y lo que siga, como la comunidad) | `/app/dropshipping/hub/catalogo` |

- `/app/administracion/administrar-comunidades` **no se redirige**: esa pantalla sigue en Administración.
- La ruta declara `data: { mantenerAlCambiar: true }`: al cambiar de experiencia la persona se queda en la misma pestaña en vez de ir al Inicio (ver [Reglas de cambio](../../../experiencias/reglas-de-cambio.md#r5-como-se-cambia)).

---

## Quién ve qué

- Una pestaña sale si `AccesoModulosService.puede(ruta)` lo permite (ver [Acceso a módulos](../../../core/acceso-modulos.md#modulo-de-dropshipping)).
- **Con** el módulo `/app/dropshipping/hub` en la colección, ese módulo decide el permiso de todas sus pestañas y de las direcciones de antes.
- **Sin** ese módulo, cada pestaña se evalúa con el módulo que tenía antes. Así nadie gana ni pierde acceso mientras se crea.
- **Administrar comunidades** pide además el rol `CEO` o `Desarrollador` (`ROLES_ADMIN_COMUNIDADES`), que administran todas, o tener una tienda Proveedor activa (`misProveedoras()`), que solo administra las de sus tiendas. La pantalla lo vuelve a revisar aunque se escriba la dirección.
- Qué proveedores y productos ve cada persona lo decide la [Visibilidad de proveedores](../../../core/visibilidad-proveedores.md).

---

## Pantalla (clásica)

- **Encabezado:** título, subtítulo, **«Actualizado HH:mm»**, el buscador y el botón para volver a cargar la pestaña abierta.
- **Pestañas:** una píldora marca la activa.
- **Tira de cifras:** la pone cada pestaña. Por ejemplo, en Proveedores: proveedores, productos y sin catálogo.
- **Buscador «/»:** se abre con la tecla `/` o con el botón. Busca en lo que ya cargó la pestaña abierta y ofrece ir a las otras. Muestra hasta 8 resultados, sin importar tildes ni mayúsculas. Flechas para moverse, Enter para abrir y Esc para cerrar. No se abre si se está escribiendo en un campo o hay otra ventana abierta. No usa `Ctrl + K`, que ya abre a Logi.

---

## Celular y tablet

Hasta 768 px los filtros pasan a una hoja que se abre con el botón **Filtros** y se cierra con **«Ver N resultados»**. Si las pestañas no caben, se deslizan de lado y la activa queda a la vista.

---

## Experiencias aurora y ámbar

Aurora y Ámbar muestran **solo las pestañas** del marco, con el estilo de cada una; no llevan el encabezado, la tira de cifras ni el buscador «/». La lógica es la misma: cambian las plantillas y los estilos.

| Pestaña | Aurora | Ámbar |
| --- | --- | --- |
| Proveedores | Filtros por tamaño y categoría, franja de destacados y tarjetas; el perfil del proveedor se abre en la misma página | Franja con el buscador, carrusel de proveedores en círculo y perfil centrado |
| Productos | Tarjetas o tabla | Fichas de categoría y tarjetas con la etiqueta de «Stock» |
| Catálogo Compartido, detalle, gestión y Administrar comunidades | Misma plantilla de la clásica con su propia hoja de estilos | Igual que Aurora |

Las versiones están en la carpeta de cada pantalla (`<pantalla>/experiencias/aurora/` y `/ambar/`).

---

## Logi

Logi conoce el módulo y sus pestañas: frase del menú, consejos, recorrido «Muéstrame cómo» de Proveedores, Productos y Catálogo Compartido, y las guías *proveedores-catalogo* y *visibilidad-proveedor*. Las rutas de antes se convierten solas con `rutaEnHubDropshipping()`. Ver [Logi](../../../components/logi/logi.md).

---

## Pruebas

| Archivo | Qué prueba |
| --- | --- |
| `routes.spec.ts` | Versiones por experiencia, direcciones de antes y `mantenerAlCambiar` |
| `dropshipping-hub.component.spec.ts` | Pestañas según permisos, rol y tienda Proveedor, buscador y marco por experiencia |
| `vistas/vistas-hub.spec.ts` | Que cada vista hereda del componente original y llama a los mismos métodos |
| `vistas/administrar-comunidades-hub/*.spec.ts` | Listado, ventana de crear y editar |
| `visibilidad/visibilidad.spec.ts` | Panel del Administrador |
| `componentes/producto-grande/*.spec.ts` | Producto en grande |

```bash
npx ng test --watch=false --browsers=ChromeHeadlessCI --include="src/app/views/dropshipping/**/*.spec.ts"
```

---

## Historial de cambios

| Fecha | Autor | Cambio |
| --- | --- | --- |
| 2026-12-21 | Yadilton Torres | Módulo con pestañas para Proveedores, Productos y Catálogo Compartido, con versiones clásica, Aurora y Ámbar |
| 2026-12-21 | Yadilton Torres | Visibilidad pública o privada de cada proveedor |
| 2026-12-22 | Yadilton Torres | Pestaña Administrar comunidades, «Generar pedido» desde la ficha del producto en Proveedores, foto de la tienda y nombre «Dropshipping» |
| 2026-12-22 | Yadilton Torres | Quien tiene una tienda Proveedor ve Administrar comunidades y crea las de sus tiendas |

---

## Observaciones

- **Registro del módulo:** el menú solo lo muestra si existe en `Modulo` con la ruta `/app/dropshipping/hub`. Los módulos de antes se inactivan después de publicar el código, no antes.
- **«Generar pedido»** abre la ventana `app-creacion-pedidos`, la misma de Productos, sin el producto ya elegido.
- `correlacion` y `dashboard` siguen en `dropshipping/` fuera del módulo.
