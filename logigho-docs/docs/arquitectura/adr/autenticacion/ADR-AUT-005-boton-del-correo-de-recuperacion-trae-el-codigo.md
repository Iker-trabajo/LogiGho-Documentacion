---

## Autor: Santiago Vargas
Fecha creacion: 2026-12-07
Estado: aceptada

# ADR-AUT-005 — El botón del correo de recuperación trae el código

**Autor:** Santiago Vargas (decisión) · redactado con Claude, segunda opinión de Codex
**Fecha:** 2026-12-07
**Estado:** Aceptada. Reemplaza el punto 4 de [ADR-AUT-002](ADR-AUT-002-nombre-fecha-imagenes-y-boton-copiar.md) **solo para el correo de recuperación** (el de registro conserva su ícono).

---

## Contexto

Bug de ClickUp «BUG: El botón "Copiar" del correo». En «Olvidé mi contraseña», el ícono de copiar junto a las casillas era un enlace a `/app/recuperar?solicitud=<id>`: abría la página pero no copiaba nada, y la persona tenía que escribir el código a mano. Un correo no puede copiar al portapapeles (Gmail y Outlook no ejecutan JavaScript), así que el ícono prometía algo imposible.

## Elegido

- El enlace del correo es `{URL_RECUPERACION}?solicitud=<solicitudId>#codigo=<6 dígitos>`. Lo arma `SolicitarRecuperacion.EnlaceRecuperacion` en `RecuperarContrasena.cs`.
- La plantilla `03-recuperacion-codigo` ya no tiene el ícono de copiar. Queda **un solo botón**, «Crear contraseña nueva», con el texto «El botón abre la página con tu código ya puesto: solo escribe tu contraseña nueva». El código sigue visible en el correo para quien lo abra en otro equipo.
- El front (`login.component.ts`) lee `#codigo` solo si hay `solicitud` y son 6 dígitos, lo pasa en memoria a las casillas (`recuperar-contrasena`, `@Input codigoInicial`) y borra `solicitud` y el fragmento de la barra de direcciones con `history.replaceState`. **No confirma solo**: el código se usa cuando la persona envía su contraseña nueva.
- Mientras está abierta la recuperación, la página pone `<meta name="referrer" content="no-referrer">` y lo quita al salir.

## Por qué es seguro

- **Vence pronto y sirve una vez:** 15 minutos como máximo, 5 intentos y luego bloqueo, un solo uso (`MarcarConsumidaAsync`). Estas reglas ya existían; no cambiaron.
- **El código no llega a ningún servidor por la URL:** el fragmento (`#…`) no se manda en la petición HTTP ni en el `Referer`, así que no queda en logs de CloudFront/API ni le llega a terceros.
- **Los escáneres de enlaces no lo gastan:** Safe Links de Outlook o Gmail hacen un GET de la página. La página no confirma sola y la API solo cambia la contraseña con `POST /autenticacion/recuperacion/confirmaciones`.
- **Historial:** la URL se limpia en cuanto carga la página. Si quedara en el historial, el código ya habría vencido o se habría usado.
- **Riesgo que queda:** si la persona reenvía el correo, quien lo recibe tiene el enlace completo durante 15 minutos. Ya pasaba antes, porque el código está escrito en el correo.

## Descartado

- *Un botón que «copie»:* imposible en un correo.
- *El código en el query (`&codigo=`):* viajaría al servidor y a los logs.
- *`Referrer-Policy: no-referrer` para todo el sitio:* otras vistas usan Google Maps, cuya llave puede estar restringida por sitio (`Referer`); por eso la regla se pone solo en la recuperación. Ponerla también como cabecera del hosting queda a criterio de quien administra el hosting.
- *Confirmar solo al abrir el enlace:* gastaría el código con cualquier escáner de correo y no hay contraseña que poner.

## Pendiente

- El correo de **registro** (`01-registro-codigo`) tiene el mismo ícono de copiar que lleva a `/app/registro?solicitud=`. Se puede aplicar el mismo cambio (backlog).
