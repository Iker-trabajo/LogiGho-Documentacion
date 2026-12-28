# Resumen de operación (front) — diciembre 2026

## [2026-12-28] — Resumen de operación en Cuadro de Mando

**Estado:** en la rama `feature/resumen-operacion` del front (commits `32c781e6` y `fa3f2fd2`), subida a Azure DevOps. **No está en PreProd ni en producción.** Sin PR todavía. Probado en la app en modo consulta contra los datos de producción, y comparado con el tablero de Power BI. La pantalla de carga es lo último que se agregó: compila, pero falta correr sus pruebas y verla en la app.

Documentación: [Resumen de operación](../frontend/views/tienda/dashboard-logigho/resumen-operacion.md) · [Reglas de cálculo](../frontend/views/tienda/dashboard-logigho/reglas-de-calculo.md) · [Datos y carga](../frontend/views/tienda/dashboard-logigho/datos-y-carga.md) · [Excel del resumen](../frontend/views/tienda/dashboard-logigho/excel-resumen.md)

### Nuevas funcionalidades
- **Resumen de operación** (`/app/tienda/dashboard`, menú Mi Tienda → Cuadro de Mando): pedidos creados, entregados, devoluciones, tasa de entrega y ventas, comparados con el mes anterior, con una lectura rápida en palabras y siete vistas (por mes, por día, transportadora, estado, trayecto, destino y detalle).
- **Filtros** por ecosistema, tienda, período, días y transportadora. Tocar un mes, un día o una transportadora también filtra.
- **Mes en curso:** se compara con el mes anterior completo o con los mismos días.
- **Excel** con los mismos filtros: ocho hojas, gráficas editables, fórmulas vivas y un aviso con el avance de la descarga.
- **Versión de Power BI** en `/app/tienda/dashboard/power-bi`, con el botón «Acceder a la versión de PBI» y el de volver.
- **Pantalla de carga** que dibuja el tablero mientras llega el primer mes.

### Cambios
- Los datos llegan **sumados por el servidor**, un mes a la vez y solo con los campos necesarios. Lo que ya llegó queda en memoria 10 minutos.
- Lo que cobra la transportadora solo lo ven CEO, COO y Desarrollo; a los demás ni se les pide al servidor.
- Experiencias aurora y ámbar, versión de celular con hoja de filtros y tarjetas, y traducciones es / en / pt (`i18n/tienda/c.*.json`).
- Al cambiar de experiencia la persona se queda en la pantalla y con sus filtros (`mantenerAlCambiar`).
- Logi: frase del menú, consejos, recorrido «Muéstrame cómo» y cuatro guías. Los recorridos buscan en el contenido de la pantalla y no en la barra de arriba.

### Correcciones
- El tablero de Power BI ya no sale con los cuadros encimados en aurora y ámbar: su página se incrusta con el tamaño que ocupan (`tamanoDashboardPbi`).
- **Menú a media pantalla:** en la experiencia clásica, entre 768 y 991 px no salía ni la barra lateral ni el botón ☰. El menú de celular sale hasta 768 px y desde ahí se ve la barra (ver [Menú lateral](../frontend/layout/default-layout.md#que-menu-sale-en-cada-ancho)). En ventanas angostas un correo largo se recorta y ya no saca el avatar de la pantalla.

### Pruebas
| Archivo | Pruebas |
|---|---|
| `dashboard-logigho.component.spec.ts` | 18 |
| `repository/resumen-operacion.repository.spec.ts` | 17 |
| `services/*.spec.ts` | 86 |
| `services/excel/*.spec.ts` | 17 |
| `components/*/*.spec.ts` | 75 |
| `shared/utils/pagina-dashboard-pbi.spec.ts` y `analytics/dashboard/dashboard.component.spec.ts` | 8 |

Con las de Logi, experiencias, idioma y los demás tableros de la tienda, corrieron juntas: **568 de 568 en verde**. Esa corrida es anterior a la pantalla de carga: faltan las 5 de `carga-tablero` y las que la revisan en `dashboard-logigho.component.spec.ts`.

### Pendiente
- Correr las pruebas de la pantalla de carga y verla en la app.
- Revisar la pantalla con un usuario de tienda, sin permiso para ver costos.
- Backend: que el servidor limite los pedidos por tienda y los costos por rol; hoy lo hace la pantalla.
- Definir la categoría de los estados que hoy salen en «Sin homologar», como «Ingreso a bodega».
- Menú a media pantalla: 8 pruebas de `default-layout.component.spec.ts` no pasan porque les falta cargar las animaciones; falta corregirlas, correrlas y ver el menú en cada ancho.
- Quitar la ruta provisional `dashboard/comparacion`, que solo abre en `localhost`.
- Traer `main` y abrir el PR.

### Documentación
- Nuevos: [Resumen de operación](../frontend/views/tienda/dashboard-logigho/resumen-operacion.md), [Reglas de cálculo](../frontend/views/tienda/dashboard-logigho/reglas-de-calculo.md), [Datos y carga](../frontend/views/tienda/dashboard-logigho/datos-y-carga.md) y [Excel del resumen](../frontend/views/tienda/dashboard-logigho/excel-resumen.md).
- Actualizados: [Logi](../frontend/components/logi/logi.md), [Logi: conocimiento](../frontend/components/logi/conocimiento.md), [Motor y experiencia Aurora](../frontend/experiencias/experiencia-aurora.md), [Idioma: arquitectura](../frontend/idioma/arquitectura.md), [Menú lateral](../frontend/layout/default-layout.md), [Barra superior](../frontend/layout/default-header.md) y [Modo básico y celular](../frontend/modo-basico-y-movil-la-red.md).
