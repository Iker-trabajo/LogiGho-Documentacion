---

## Autor: Santiago

Fecha creacion: 2026-12-13 (actualizada 2026-12-16)
Estado: desarrollo (Logi funciona contra PreProd; falta el PR del front hacia `preprod` y la orden de Iker para producción)
Tipo: guía de implementación

# Experiencia Desarrollador

Esta página describe **lo que quedó construido** en el front (`Angular_SitioLogiGho`) para la experiencia pensada para
los clientes que conectan su tienda o su IA a LogiGho y quieren automatizar. Corre sobre el
[motor de experiencias](experiencia-aurora.md) y respeta sus reglas de registro y de permisos; donde se aparta, está
dicho en «Diferencias con Aurora».

## Qué existe

| Dato | Valor |
|---|---|
| Nombre visible | **Desarrollador** (antes «Nova» y «Desarrolladora»; ese es el nombre vigente) |
| Id interno | `nova` (no cambia: es el id que guarda y devuelve el servidor) |
| Ruta de inicio | `/app/desarrollador`. La ruta anterior `/app/nova` redirige a la nueva conservando parámetros y fragmento |
| Estado | `borrador` |
| Modo base | `noche` |
| Rama del front | `feature/2026-12-16-experiencia-desarrollador` (reemplaza al PR 944) |

### Quién la ve

Nadie la ve hasta que el servidor se la ofrece. La disponibilidad por usuario la da `GET preferencias/mia`
(`disponibles`); en el front, `preferenciasLocales` y `experienciasInternas` están en `false` en producción y
`preferenciasLocales` también en PreProd. Para ofrecerla: registrar `nova` con `POST /experiencias` en estado `borrador`
(ver [API de experiencias](../../api/experiencias.md)) y asignarla a las personas de prueba.

La ruta `/app/desarrollador` no es un módulo de la colección. Está en `RUTAS_LIBRES` (`acceso-modulos.ts`; sin eso el shell
la trataría como una ruta sin permiso y mandaría a la persona al login al navegar) y además lleva la guarda
`soloConExperiencia('nova')` (`core/experiencias/solo-con-experiencia.guard.ts`): solo abre si `nova` es la experiencia
activa que confirmó el servidor. Quien tiene otra experiencia y escribe la dirección vuelve al Inicio.

## Qué incluye

```
src/app/experiencias/nova/
├── nova.experiencia.ts      definición (id nova, nombre visible, inicio, modoBase noche)
├── shell/                   cabecera, explorador y paleta de comandos
├── menu/                    menú y acciones, armados con el menú ya filtrado por permisos
├── estilos/                 tokens y estilos globales de la experiencia
└── centro/                  pantalla principal
    ├── cerebro/             Inicio: escena 3D y disposición de accesos
    ├── laboratorio/         laboratorio de la API de Logi Connect: diagnóstico, actividad, ejemplos y sandbox
    ├── pendientes/          consulta de pedidos pendientes con las mismas colecciones de «Mis guías»
    └── logi/                conversación con Logi (texto y voz), llamada, créditos y Premium
```

Los accesos que muestra salen del menú que el usuario ya tiene permitido (`AccesoModulosService`): la experiencia no
agrega ningún módulo, acción ni dato que la vista clásica le oculte.

## Cómo responde Logi

Cada turno se resuelve primero con **reglas locales**, sin costo y sin red. Solo si las reglas no entienden se consulta
a la IA. A dónde se consulta depende de `environment.logiRest.activo`:

| Ambiente | `logiRest.activo` | IA y voz Premium |
|---|---|---|
| PreProd | `true` | [API de Logi](../../api/logi.md), con la sesión de la persona |
| Producción | `false` | Apagadas: solo reglas y voz básica del navegador |

```mermaid
flowchart LR
    F["Frase (texto o voz)"] --> R["Reglas locales<br/>sin costo"]
    R -->|"entendió"| A["Respuesta o acción"]
    R -->|"no entendió"| L["ApiLambdaLogiAsistente"]
    L --> A
    A --> P["Puertos<br/>guías, retiros, verificación"]
    P -->|"sin adaptador"| S["«Sin servicio»<br/>no envía nada"]
    P -->|"con adaptador (backend)"| B["Servicio real"]
```

**Idioma:** Logi contesta **siempre** en el idioma elegido (español, inglés o portugués), aunque la persona escriba en otro. El
Inicio tiene un selector de idioma junto a «✦ Premium» (se oculta durante una llamada). Las respuestas de la IA salen en el
idioma que pide la Lambda; las respuestas fijas (ayuda, pendientes, módulos, saludo) se traducen en el front con el diccionario
de Logi de la plataforma más `nova.en.ts` y `nova.pt.ts`, y los textos de pendientes van por idioma en `textos-pendientes.ts`.
Una prueba de cobertura (`frases-nova.spec.ts`) avisa si queda una frase sin traducir. Los **comandos** («cuelga», «ponme a Lia»,
«las de despacho») solo los entienden las reglas en español; la respuesta sí sale en el idioma elegido.

**Wallet:** la tarjeta solo aparece si la cuenta tiene el módulo y **no** tiene el rol `Backoffice`, igual que la pantalla
Wallet de siempre.

## Datos de la cuenta (solo lectura)

Logi contesta con **cifras** de los módulos que la persona tiene en su menú; nunca con filas.

| Regla | Cómo se cumple |
|---|---|
| Solo lectura | Consultas de agregación (`$match`, `$group`) por `metodoGenerico`; no escribe nada |
| Sin datos personales | El conteo se hace en el servidor; al navegador y a la IA llegan solo totales y conteos por estado |
| Solo la cuenta de la persona | Se filtra por las tiendas asignadas a esa cuenta (los módulos de administración no filtran por tienda, pero solo se leen si el módulo está en el menú) |
| Permiso por módulo | Si la ruta del módulo no está en el menú, Logi no lee nada y contesta que no entendió |
| IA externa | Solo recibe esos resúmenes (**pendiente confirmar con Iker**) |

Hoy lee: guías por estado, saldo, tiendas, novedades, inventario, admisión, devoluciones de inventario, pedidos rechazados, cargas masivas, movimientos de Wallet, marketing, costos, apalancamiento y liquidaciones; usuarios y roles solo en administración. La tabla `módulo → colección` está en `centro/logi/datos-cuenta.ts` (`LECTURAS_CONTEO`): para sumar un módulo basta una entrada nueva. También **explica qué hace cualquier módulo del menú** de la cuenta (`centro/logi/modulos-conocimiento.ts`), sin leer datos.

**Pendiente:** dashboards, analítica, inversionista, tarjetas y controller (usan otros servicios o campos aún sin
confirmar). Con el REST de Logi encendido (PreProd) **los datos de la cuenta todavía no viajan a la IA**: a la Lambda
solo va el texto de la persona y el idioma.

## Puertos hacia el servidor

Las conversaciones guiadas piden lo que necesitan al servidor por contratos (`centro/logi/puertos-flujos.ts`). Mientras
no haya adaptador conectado, el valor por defecto es «sin servicio» y Logi lo dice con honestidad: no inventa
respuestas.

| Puerto | Qué hace | Por defecto |
|---|---|---|
| `GUIAS_NOVA` | Crea una guía suelta y devuelve número y PDF. Lleva una clave para no duplicar si se repite la confirmación | `null` (sin servicio) |
| `RETIROS_NOVA` | Pide un retiro. Lleva clave para no duplicar. Devuelve la solicitud solo si el servidor la confirma | `null` (sin servicio) |
| `REAUTENTICACION_NOVA` | Verifica la contraseña del dueño de la cuenta para una acción sensible (paso seguro genérico) | `'sin-servicio'` |

Reglas que cumplen los tres:

- **La contraseña solo entra por la casilla segura** (`type=password`). Nunca por el chat, la voz, la IA ni el registro de
  turnos.
- «Solicitud enviada» y «Descargar guía» solo aparecen cuando el servidor devuelve la confirmación o el PDF.
- El adaptador real de verificación (Cognito) no debe iniciar sesión de nuevo ni reemplazar los tokens de la sesión:
  solo verifica y olvida la contraseña.
- Los retiros los aprueba el área de **Controller** (modal `AprobacionTransaccionComponent`, tabla
  «TiendasWalletLogigho»); el retiro se registra como «Retiro Logigho» en estado `Pendiente`.
- Las decisiones de dinero (saldo, tope, descuento por pregunta, si una recarga procede) las toma el servidor. El front
  solo avisa.

## Voz y créditos

- **Una sola voz: Lia** (ElevenLabs), que se paga con tokens (ver más abajo); no hay selector de voz. Se llama Lia en español, Madison en
  inglés y Luana en portugués. Si el audio de Lia no llega (por ejemplo, ElevenLabs sin créditos o caído, o el navegador no lo deja
  sonar), habla la voz básica del equipo (computador o celular) con el mismo texto y en el idioma elegido, que no gasta tokens, y la pantalla lo avisa.
- **En iPhone**, Safari bloquea el audio que empieza después de esperar al servidor. Por eso el primer toque en la pantalla abre el
  audio (un silencio) y Lia se reproduce siempre en ese mismo reproductor.
- **Saldo en PreProd:** lo lleva la Lambda y es **uno solo: tokens**. Conversar con IA gasta tokens y cada respuesta que dice Lia también (cada letra cuesta `TOKENS_POR_CARACTER_VOZ`, 10 por defecto): la voz es lo que más gasta. El front solo muestra el saldo y lo vuelve a pedir después de cada audio.
- **Con 0 tokens Logi no contesta nada** (ni IA, ni reglas, ni voz): dice, en el idioma elegido, que se quedó sin tokens. Mientras no exista la recarga, el saldo se sube a mano en `LogiCuentas`.
- **Recargas y pagos:** no existen en el servidor. En desarrollo son **simuladas**.

Las llaves de Gemini y ElevenLabs viven en la Lambda (cifradas) o, en desarrollo, en variables de entorno del servicio
local. Nunca en el front ni en el repositorio.

## Cómo probar en local

`ng serve` (configuración por defecto) apunta a PreProd y usa las Lambdas de Logi. **Ojo:** en PreProd una guía sale
real en la transportadora. La experiencia solo aparece si el servidor la ofrece a la cuenta.

Pruebas:

```
npx ng test --watch=false --include='src/app/experiencias/**/*.spec.ts' --include='src/app/core/experiencias/**/*.spec.ts'
npm run test:criticos
npm run test:arquitectura
npm run test:i18n
```

## Diferencias con Aurora

| Aurora | Experiencia Desarrollador |
|---|---|
| «Una experiencia solo pinta» | Tiene lógica propia de conversación (reglas, voz, flujos guiados). Todo lo que sale a la red pasa por un puerto con valor por defecto «sin servicio», o por las [rutas de Logi](../../api/logi.md) |
| Shell y vistas sin `localStorage` ni `sessionStorage` | Lee del `sessionStorage` solo `tiendas_asignadas` (las tiendas de la persona; la misma clave que ya usan «Mis guías» y «Generar guías») para consultar pendientes y saldo con los mismos topes; guarda en `localStorage` solo la preferencia de voz |
| Vistas con versión propia | No tiene versiones de vista propias: el centro es una pantalla nueva y las demás vistas se recolorean con los tokens |

**Pregunta abierta para Iker:** si la regla «una experiencia solo pinta» debe cumplirse al pie de la letra aquí (mover la
conversación a un módulo fuera de la experiencia) o se acepta esta excepción documentada.

## Pendientes del back

| # | Pieza | Estado |
|---|---|---|
| 1 | Conversación con IA | **Hecho** en PreProd ([Lambda](../../backend/lambdas-python/logi/ApiLambdaLogiAsistente.md)) |
| 2 | Voz natural | **Hecho** en PreProd |
| 3 | Saldo y descuento idempotente | **Hecho** en PreProd |
| 4 | Servicio de pagos (recargas) | Pendiente. Pasarela Wompi, **primero sandbox**; monto y referencia los fija el back |
| 5 | Verificación de contraseña | Pendiente. Contra Cognito, sin reemplazar los tokens de la sesión |
| 6 | Solicitud de retiro | Pendiente. Reusa «Retiro Logigho» en estado `Pendiente` para Controller |
| 7 | Creación de guía suelta | Pendiente. Reusa la generación de guías de hoy |
| 8 | Registro de la experiencia | Hecho en PreProd. **Antes de producción:** decidir el estado (`borrador`, `beta` o `general`) |

Fuera de alcance, a propósito: liquidaciones, wallet real y producción.

## Historial de cambios

| Fecha | Autor | Cambio |
|---|---|---|
| 2026-12-23 | Santiago | En iPhone el primer toque abre el audio para que la voz de Lia pueda sonar |
| 2026-12-22 | Santiago | Con las Lambdas de Logi, si falla la voz de Lia ahora habla la voz básica (antes quedaba callado); el panel de tokens ya no muestra los caracteres disponibles ni la nota de recargas |
| 2026-12-17 | Santiago | Selector de idioma en el Inicio; Logi siempre contesta en el idioma elegido (también las respuestas fijas); la voz de Lia se paga con tokens y con 0 tokens Logi no contesta |
| 2026-12-16 | Santiago | Logi conectado a `ApiLambdaLogiAsistente` en PreProd (conversación, voz y saldo); voz en tres idiomas |
| 2026-12-14 | Santiago | Renombrada a «Desarrollador»; Logi contesta con datos de la cuenta (solo lectura) y explica los módulos; una sola voz (Lia); tono neutro |
| 2026-12-13 | Santiago | Creación: experiencia implementada en `feature/2026-12-10-modo-desarrollador` y sincronizada con `preprod` (conviven `aurora`, `ambar` y `nova`) |
