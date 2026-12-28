---
autor: Yadilton Torres
fecha_creacion: 2026-11-24
ultima_actualizacion: 2026-12-28
estado: desarrollo
nivel: 2
---

# Logi, el asistente de LogiGho

**Autor:** Yadilton Torres

**Selector:** `app-logi-assistant`

**Ubicación:** `SitioLogiGho/src/app/components/logi-assistant`

**Rama:** `feature/logo-animado` (commit `553a7b71`). Aún no está en PreProd ni en producción.

---

## ¿Qué hace?

Logi es el robot que acompaña al usuario en todas las pantallas internas. Reemplaza el botón de WhatsApp y hace cinco cosas:

1. **Explica:** el menú lateral, los botones importantes y para qué sirve cada pantalla.
2. **Responde:** «Pregúntale a Logi» (**Ctrl + K**) tiene 68 guías paso a paso.
3. **Avisa:** errores, formularios incompletos, campos mal escritos, falta de internet, versión nueva, sesión por vencer y notificaciones nuevas. **Hoy está callado:** solo habla cuando falla la creación de una guía (ver [Solo habla si falla la guía](#solo-habla-si-falla-la-guia)).
4. **Reporta a soporte:** guarda los últimos 10 errores y los manda al equipo técnico con diagnóstico.
5. **Cambia de entorno:** muestra la opción «Cambiar entorno» (experiencias) cuando el servidor la habilita.

Nunca muestra al usuario texto técnico, y **solo habla de los módulos que el rol del usuario puede usar** (ver [Seguridad por rol](seguridad-por-rol.md)).

---

## Roles y acceso

| Acceso | Descripción |
|---|---|
| Autenticado | Se monta una sola vez en el anfitrión de experiencias (`ShellHostComponent`), así que aparece en todas las rutas bajo `/app`, en Clásica y en Aurora |
| Lo que muestra | Guías, preguntas frecuentes, consejos y recorridos solo de los módulos del rol. Las ayudas generales (soporte, atajos, «No veo una opción») son para todos |

---

## Uso

```html
<app-logi-assistant
  whatsappUrl="https://wa.me/573176064197"
  whatsappMensaje="¡Hola! Necesito ayuda con LogiGho."
  [menu]="navItems"
></app-logi-assistant>
```

| Entrada | Tipo | Para qué |
|---|---|---|
| `whatsappUrl` | `string` | Enlace de WhatsApp de la opción «Escribir por WhatsApp» |
| `whatsappMensaje` | `string` | Mensaje que ya va escrito (si hubo un error, se le suma la pantalla y el error) |
| `modoSerio` | `boolean` | Apaga frases pícaras |
| `menu` | `ItemMenuLogi[]` | Menú lateral del usuario, ya filtrado por su rol. Logi solo navega a estas pantallas |

---

## Estructura de archivos

```
logi-assistant/
├── logi-assistant.component.ts / .html / .spec.ts → El robot: dibujo, burbuja, menú, buscador y reacciones
├── styles/
│   └── logi-assistant.component.scss              → Dron, burbuja, menú y animaciones
├── services/
│   ├── logi.service.ts (+ .spec)               → Puente entre la app y Logi (esperas, fallas, avisos)
│   └── logi-experiencias.service.ts (+ .spec)      → Cambiar entorno: GET y PUT /preferencias/mia
├── conocimiento/                               → Solo textos y datos
│   ├── logi-conocimiento.ts (+ .spec)          → ~160 pantallas: para qué sirven, consejos y errores típicos
│   ├── logi-guias.ts (+ .spec)                 → 68 guías de «Pregúntale a Logi»
│   ├── logi-tips.ts                            → Consejo al entrar a una pantalla
│   ├── logi-ayuda-menu.ts (+ .spec)            → Frase de cada opción del menú lateral
│   └── logi-botones.ts                         → Frase de los botones importantes
└── helpers/                                    → Lógica pura
    ├── logi-errores.rules.ts (+ .spec)         → Cómo explica cada alerta
    ├── logi-soporte.rules.ts (+ .spec)         → Reporte técnico y diagnóstico
    ├── logi-campos.rules.ts (+ .spec)          → Teléfono, correo, documento, dinero…
    ├── logi-recorrido.ts                       → «Muéstrame cómo» de la pantalla
    └── logi-formas.ts                          → Colores y formas del dibujo
```

Detalle de cada carpeta: [Conocimiento](conocimiento.md) · [Helpers](helpers.md) · [Servicios](services.md).

Fuera de `logi-assistant` también participan:

| Archivo | Qué hace |
|---|---|
| `core/application/services/guards/acceso-modulos.ts` | Regla de qué rutas puede abrir el usuario. Ver [Acceso a módulos](../../core/acceso-modulos.md) |
| `infrastructure/interceptors/logi-espera.interceptor.ts` | Avisa a Logi de peticiones lentas (más de 3 s) y fallidas. `LOGI_LA_EXPLICA` evita contar dos veces un error que la pantalla ya explica |
| `infrastructure/errores/logi-error.handler.ts` | Le pasa a Logi los errores de JavaScript sin manejar |
| `core/.../notificaciones/notificacion.models.ts` | Tipos `REPORTE_SOPORTE` y `SOPORTE_RESPONDIDO` |
| `layout/.../campana-notificaciones.component.ts` | Etiquetas del reporte en la campana (Módulo, Causa probable, Qué revisar…) |
| `scss/lared/_tokens.scss` | Colores del dron `--lg-logi-*` en noche y día |
| `src/index.html` | Pantalla de carga con el dron |

---

## Diseño: el dron

- Casco con visor, dos hélices que giran, antena con luz y un paquete que se mece como péndulo.
- Colores de **La Red**; cambia solo entre noche y día.
- **Luz de estado:**

| Luz | Significa |
|---|---|
| Naranja | Normal |
| Pulsa y las hélices aceleran | Está pensando (petición lenta) |
| Verde con ✓ en el paquete | Algo salió bien |
| Roja con «!» | Algo falló |
| Hélices lentas y una «z» | Dormido (1 min sin actividad) |

- En **modo básico** de La Red o con **movimiento reducido** todo queda quieto.
- **Tamaño:** en celular (< 768 px) el dron mide **60 × 70 px**, para tapar menos la pantalla. El componente lee su ancho real (`offsetWidth`), así que la burbuja y el menú se acomodan solos.

---

## Personalidad

- Tranquilo: sin travesuras ni frases al azar.
- Saluda una vez por sesión.
- Da un consejo solo la primera vez que entras a cada pantalla, con al menos **90 s** entre uno y otro.
- Prioridad de mensajes: un error no se tapa con otro mensaje.
- Cada mensaje dura según su largo, entre 3 y 15 s.
- La burbuja tiene una franja de color: **azul** consejo, **ámbar** aviso, **rojo** error y **verde** bien.

---

## Ayuda

| Dónde | Qué hace |
|---|---|
| Menú lateral | Explica cada módulo al pasar el mouse. Lee el nombre sin las etiquetas «Nuevo/Beta»; si no conoce un grupo, dice lo que tiene adentro |
| Botones importantes | Consultar guía, campana, modo día/noche, Generar guía, Exportar, Desembolso y otros |
| Pregúntale a Logi (Ctrl + K) | Busca pantallas del menú y guías con las palabras del usuario. Cada guía tiene «Llévame a esa pantalla» |
| ¿Qué hago aquí? | Para qué sirve la pantalla, sus consejos y sus preguntas |
| Muéstrame cómo | Recorrido por los botones de la pantalla actual |
| Modo silencio y WhatsApp | Desde el menú de Logi |

---

## Solo habla si falla la guía

Desde el 2026-12-06 Logi **sale en pantalla pero no dice nada**: ni saludos, ni consejos, ni avisos. Lo único que dice es por qué no se pudo crear una guía en el 1 a 1.

- Lo controla la constante `SOLO_HABLA_SI_FALLA_GUIA = true` en `logi-assistant.component.ts`. Con ella, `decir()` no muestra nada.
- El modal de creación de pedidos llama `LogiService.falloGuia(guiaError)` cuando `creacionGuia` responde con error o la petición falla.
- `alFallarGuia(motivo)` corta lo que Logi estuviera haciendo, lo despierta y pone cara de preocupado y estado de error. Dice **el mismo error que el usuario ve en la ventana**, sin tecnicismos. Si no hay mensaje, dice «No se pudo crear la guía. Mira el detalle en la ventana.». Lo deja en pantalla al menos 8 s.
- `alFallarGuia` abre un pase de un solo uso (`hablaPorFallaGuia`) solo para ese mensaje. Después Logi vuelve a quedar callado.
- Para que vuelva a hablar como antes basta con poner la constante en `false`. Lo demás (guías, «¿Qué pasó?», soporte) no cambió.

---

## Errores que detecta y explica

- Alertas (SweetAlert y toasts), fallas de servicios, errores de JavaScript y pantallas que no abren.
- Mensajes dentro de modales y pantallas (ej. «No se encontró la guía»).
- Formularios incompletos: dice cuáles campos faltan.
- Sin internet y cuando vuelve la conexión.
- Versión nueva publicada: pide recargar.
- Sesión por vencer: avisa 5 minutos antes.
- Notificación nueva en la campana.

---

## Soporte técnico

- En **«¿Qué pasó?»** están los últimos 10 errores con **Copiar** y **Enviar a soporte**.
- **Enviar a soporte** crea una notificación para el rol **Desarrollador** (igual que «Exportar datos») con: módulo, ruta, hora, origen, error técnico, lo que Logi le explicó al usuario, **causa probable**, **qué revisar**, y código HTTP, servicio y referencia cuando existen.
- La respuesta le llega al usuario como «Soporte técnico te respondió».
- La URL del servicio se guarda sin dominio ni parámetros (pueden llevar correos o teléfonos).

---

## Cambiar entorno

Fase F5 del plan de [Experiencias](../../experiencias/plan-implementacion.md):

- Lista que da el servidor, selector de tema y confirmación si hay cambios sin guardar.
- Cambia solo si el servidor confirma, y tiene un mensaje para cada error.
- Las pantallas pueden avisar cambios sin guardar con `registrarGuardia()` (hoy ninguna lo hace).
- `preferenciasActivas`: `false` en producción (dice «Muy pronto») y `true` en PreProd.

---

## Flujo principal

```
Layout carga el menú y los módulos
  → [menu]="navItems" y AccesoModulosService.registrar(todos, delUsuario)
Usuario entra a una pantalla
  → ¿el rol la puede abrir? ──no──► Logi calla (el layout lo saca a login)
        │ sí
  → primera vez y pasaron 90 s ► consejo de la pantalla
Usuario abre Logi o presiona Ctrl + K
  → preguntas frecuentes de la pantalla (solo de sus módulos)
  → escribe ► pantallas de su menú + guías de sus módulos
  → «Llévame» ► navega solo a URLs de su menú
Interceptor / manejador de errores
  → LogiService ► Logi explica en palabras ► guarda en «¿Qué pasó?»
```

---

## Pruebas

| Archivo | Pruebas |
|---|---|
| `logi-assistant.component.spec.ts` | Seguridad: buscador, preguntas frecuentes, «¿Qué hago aquí?» y guías abiertas directo. Callado: no dice nada, si falla la guía dice el mismo error, texto claro sin mensaje y vuelve a callar después |
| `services/*.spec.ts` | Esperas, fallas y avisos; Cambiar entorno apagado sin llamar al servidor |
| `conocimiento/*.spec.ts` | Rutas bien escritas, ids únicos, búsqueda sin tildes, rotación de consejos |
| `helpers/*.spec.ts` | Explicación de alertas, texto sin tecnicismos, diagnóstico por HTTP, revisión de campos |

Junto con `acceso-modulos.spec.ts` y `default-layout.component.spec.ts` son **74 pruebas en verde**.

```bash
npx ng test --watch=false --browsers=ChromeHeadless --include="src/app/components/logi-assistant/**/*.spec.ts" --include="src/app/core/application/services/guards/*.spec.ts" --include="src/app/layout/default-layout/default-layout.component.spec.ts"
```

---

## Historial de cambios

| Fecha | Autor | Cambio |
|---|---|---|
| 2026-12-28 | Yadilton Torres | Logi conoce el [Resumen de operación](../../views/tienda/dashboard-logigho/resumen-operacion.md): frase del menú, consejos, recorrido «Muéstrame cómo» de 6 pasos y guías *resumen-operacion*, *tasa-entrega*, *power-bi-tienda* y *excel-resumen* (con su traducción en / pt). Los recorridos buscan en el contenido de la pantalla (`.body`) y no en la barra de arriba |
| 2026-12-17 | Yadilton Torres | Logi conoce [Mis clientes](../../views/tienda/mis-clientes/mis-clientes.md): frase del menú, consejo, recorrido «Muéstrame cómo» de 6 pasos y guías *mis-clientes*, *bloquear-cliente* y *guia-cliente-bloqueado* (con su traducción en / pt); consejo de los clientes bloqueados en el flujo masivo |
| 2026-12-14 | Yadilton Torres | Guías y consejos de las categorías de costos (crear, asignar o aprobar, y ponerla desde Comercial) y de activar o inactivar una tienda |
| 2026-12-10 | Yadilton Torres | Dron más pequeño en celular (60 × 70 px); guía de Logi para las cuentas bancarias en varias tiendas |
| 2026-12-06 | Yadilton Torres | Logi queda en pantalla pero callado (`SOLO_HABLA_SI_FALLA_GUIA`): solo habla cuando falla la creación de una guía (`LogiService.falloGuia`). Pruebas del modo callado. |
| 2026-11-24 | Yadilton Torres | Carpeta `logi-pet` → `logi-assistant`, `LogiMascotComponent` → `LogiAssistantComponent` y `LogiEntornosService` → `LogiExperienciasService` |
| 2026-11-24 | Yadilton Torres | Seguridad por rol; carpetas `services/`, `conocimiento/`, `helpers/` y `styles/`; pruebas unitarias |
| 2026-11 | Yadilton Torres | Diseño del dron, guías, recorridos, errores, reportes a soporte, ayuda en todo el menú y Cambiar entorno |

---

## Pendientes

- **Backend (Iker):** el autorizador de Cognito de `/preferencias/mia` y `/experiencias` en PreProd rechaza los tokens del pool `us-east-1_NtFz4uKGk`; sin eso, Cambiar entorno no carga.
- **Decisiones (Iker):** qué manda entre el modo día/noche de La Red y el `tema` del servidor; id de Mastershop; si cerrar sesión con 401; contradicciones de la documentación (R5, R6 y tabla de `beta`).
- **Nosotros:** probar la seguridad y «Enviar a soporte» en la app con usuarios de distintos roles; confirmar si el rol de soporte es Desarrollador.
