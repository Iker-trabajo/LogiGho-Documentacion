---

## Autor: Santiago

Fecha creacion: 2026-12-13 (actualizada 2026-12-14)
Estado: implementado en el front (PR 944 hacia `preprod`; falta validar en PreProd y la orden de Iker para producción)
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

Cada turno se resuelve primero con **reglas locales**, sin costo y sin red. Solo en desarrollo, si las reglas no
entienden, se consulta a un servicio local de IA.

```mermaid
flowchart LR
    F["Frase (texto o voz)"] --> R["Reglas locales<br/>sin costo"]
    R -->|"entendió"| A["Respuesta o acción"]
    R -->|"no entendió<br/>(solo desarrollo)"| IA["Servicio local de IA<br/>npm run logi:ia"]
    IA --> A
    A --> P["Puertos<br/>guías, retiros, verificación"]
    P -->|"sin adaptador"| S["«Sin servicio»<br/>no envía nada"]
    P -->|"con adaptador (backend)"| B["Servicio real"]
```

Fuera de desarrollo (`isDevMode()` falso: PreProd y producción) **la IA, la voz Sofía, el servidor de créditos y
Premium están apagados**: Logi responde solo con reglas y habla con la voz básica del navegador. No hay ninguna
llamada a `localhost` en un build de PreProd o de producción.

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

**Pendiente:** dashboards, analítica, inversionista, tarjetas y controller (usan otros servicios o campos aún sin confirmar). Con el REST de Logi encendido (PreProd) los datos todavía no viajan a la IA: hoy funciona en localhost.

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

## Voz y créditos (solo desarrollo, hoy)

- **Una sola voz: Lia** (ElevenLabs, antes «Sofía»): servicio local `scripts/logi-voz.mjs`. Ya no hay selector de voz ni «Cambiar voz»; Lia es siempre la predeterminada. Si Lia falla, habla la básica del navegador y la pantalla lo avisa.
- **Tono**: español neutro, amable y breve; sin apodos ni jerga.
- **IA**: servicio local `scripts/logi-ia.mjs` (Gemini).
- **Créditos y Premium**: contra el servidor de pruebas local; las recargas son **simuladas**. El chat muestra los
  créditos que quedan, con aviso si son pocos o cero.

Las llaves viven solo en variables de entorno del servicio local, nunca en el front ni en el repositorio:
`GEMINI_API_KEY` (y `GEMINI_URL`, `GEMINI_MODELO`, `LOGI_IA_PUERTO`) y `ELEVENLABS_API_KEY` (y `ELEVENLABS_VOICE_ID`,
`ELEVENLABS_MODELO`, `ELEVENLABS_URL`, `LOGI_VOZ_PUERTO`).

Del navegador no se guarda ninguna elección de voz.

## Cómo probar en local

```
npm run nova        ng serve con la configuración «nova» (PreProd + falso local de preferencias; ningún despliegue la usa)
npm run logi:ia     servicio local de IA (puerto 8787)
npm run logi:voz    servicio local de voz (puerto 8788)
```

La configuración `nova` (`environment.nova.ts`) es PreProd con `preferenciasLocales: true`, para que la experiencia salga
en el selector sin tocar la base de datos. **No se sube a ningún despliegue.** Para probar lo de Logi con datos reales, el archivo se puede apuntar a una copia local de la configuración de producción (solo para **leer**; no se commitea).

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
| «Una experiencia solo pinta» | Tiene lógica propia de conversación (reglas, voz, flujos guiados). Todo lo que sale a la red pasa por un puerto con valor por defecto «sin servicio», o por un servicio local que existe solo en `isDevMode()` |
| Shell y vistas sin `localStorage` ni `sessionStorage` | Lee del `sessionStorage` solo `tiendas_asignadas` (las tiendas de la persona; la misma clave que ya usan «Mis guías» y «Generar guías») para consultar pendientes y saldo con los mismos topes; guarda en `localStorage` solo la preferencia de voz |
| Vistas con versión propia | No tiene versiones de vista propias: el centro es una pantalla nueva y las demás vistas se recolorean con los tokens |

**Pregunta abierta para Iker:** si la regla «una experiencia solo pinta» debe cumplirse al pie de la letra aquí (mover la
conversación a un módulo fuera de la experiencia) o se acepta esta excepción documentada.

## Pendientes del back

Nada de esto está construido ni desplegado; el front ya está listo para conectarse por los puertos de arriba.

| # | Pieza | Nota |
|---|---|---|
| 1 | Servicio de IA | REST detrás de API Gateway. Guarda la llave, valida que la persona tenga créditos, llama al modelo y descuenta una sola vez por pregunta |
| 2 | Voz natural | Endpoint que devuelve audio; puede vivir en el mismo servicio de IA |
| 3 | Servicio de pagos (recargas) | Pasarela Wompi, **primero sandbox**. Monto y referencia los fija el back; firma de cada evento verificada; evento repetido no cambia nada |
| 4 | Créditos | Saldo, tope y descuento idempotente en el servidor; el front solo los muestra |
| 5 | Verificación de contraseña | Contra Cognito de PreProd, sin reemplazar los tokens de la sesión |
| 6 | Solicitud de retiro | Reusa el flujo «Retiro Logigho» en estado `Pendiente` para Controller |
| 7 | Creación de guía suelta | Devuelve número y PDF; reusa la generación de guías de hoy |
| 8 | Registro de la experiencia | `POST /experiencias` con `nova` en `borrador` y asignación a personas de prueba |

Fuera de alcance, a propósito: liquidaciones, wallet real y producción.

## Historial de cambios

| Fecha | Autor | Cambio |
|---|---|---|
| 2026-12-14 | Santiago | Renombrada a «Desarrollador»; Logi contesta con datos de la cuenta (solo lectura) y explica los módulos; una sola voz (Lia); tono neutro |
| 2026-12-13 | Santiago | Creación: experiencia implementada en `feature/2026-12-10-modo-desarrollador` y sincronizada con `preprod` (conviven `aurora`, `ambar` y `nova`) |
