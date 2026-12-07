# Autenticación

Contrato de las rutas de cuentas de LogiGho. Dominio dueño: `autenticacion` (código en `Lambdas_NET_LogiGho/LambdasLogiGho.Aplicacion/AWS/Autenticacion/`). Estado (2026-11-03): **desplegado y probado en PreProd** `createUser`, `users`, el registro, el inicio de sesión, el cambio de contraseña con código y la asignación de acceso (PR 575, 576 y 577). La **recuperación de contraseña** (PR 579) y la restricción de `GET /users` para el rol `Red social` (PR 578) se activan al completar esos PR. Producción se sube junto con el front, después del aval de Iker.

## Entorno de PreProd (para construir y probar el front)

| Dato | Valor |
|---|---|
| Base del API | `https://8u5isw5u30.execute-api.us-east-1.amazonaws.com/PreProd` |
| User pool de Cognito | `us-east-1_NtFz4uKGk` |
| App client (sin secreto) | `37n1vom76u3godto2losctoh2v` |
| Correos de prueba | SES está en *sandbox*: solo llegan correos a direcciones verificadas **o a cualquier dirección de un dominio verificado** (`logigho.com` ya lo está). Para probar con un correo externo, pide a Iker que lo habilite (ver abajo). Otra dirección no recibe el código, aunque la petición responda 202 |
| Remitente de los correos | `Equipo Seguridad LogiGho <no-reply@logigho.com>` (no tiene buzón: las respuestas no las lee nadie) |
| CORS | `*` (decisión de Iker; la identidad va en el header `Token`, no en cookies) |

Estos identificadores no son secretos; ya van en el bundle del front.

!!! warning "El front de PreProd debe apuntar a estos recursos"
    En la revisión del 2026-11-03, `environment.preprod.ts` del front apuntaba a un user pool (`us-east-1_mncKiG8Fo`), un app client y un API (`g3iz6qk3f0`) que **no existen en la cuenta de PreProd**. Con esa configuración una cuenta creada en PreProd no puede iniciar sesión. Para probar el flujo completo, `cognitoUserPoolId`, `cognitoAppClientId` y la URL del API de estas rutas deben ser los de la tabla. El API de PreProd (`8u5isw5u30`) tiene las rutas de autenticación; confirma con backend si tiene también las demás que usa el front antes de apuntar todo ahí.

!!! tip "Habilitar un correo de prueba en el sandbox (lo hace Iker)"
    `python tools/ses-preprod/habilitar_correo.py correo@ejemplo.com` manda a ese correo el mensaje de verificación de Amazon; al abrir el enlace queda habilitado. Con `--alias base@dominio --prefijo front --desde 1 --hasta 5` verifica `base+front1@dominio` … `+front5`, que llegan al mismo buzón. Con `--estado` lista lo verificado. Las direcciones `@logigho.com` no necesitan este paso mientras el buzón exista. En producción SES sale del sandbox y esto no aplica (backlog M-225).

!!! note "Los correos pueden llegar a *Correo no deseado*"
    En Hotmail/Outlook los correos de PreProd llegaron a spam. Marcar "No es correo no deseado" ayuda. La causa de fondo (falta de DMARC en `logigho.com` y SPF sin SES) se resuelve antes de producción (M-224).

## Cómo se autentica una persona

1. El front inicia sesión directo contra **Cognito** (SRP) con el user pool de LogiGho. No hay una ruta de login en el API.
2. Cognito devuelve un `id_token` (JWT RS256). El front lo guarda en `sessionStorage` (`id_token`).
3. Cada llamada del usuario al API manda ese token en el header **`Token`** (no en `Authorization`).
4. La lambda verifica el token (firma con las llaves públicas del pool, emisor, `token_use`, vigencia y que el `client_id` sea uno de los autorizados). Un token falso o vencido responde `401`.
5. El **rol** del usuario nunca sale del token ni del cuerpo: la lambda lo lee de la colección `Users`, buscando por `cognitoId` (el `sub` del token).

!!! warning "`headersecurity` no es autenticación"
    El header `headersecurity` viaja dentro del bundle de Angular, así que cualquiera lo conoce. Las rutas de este dominio **lo ignoran**. Sigue viajando en otras rutas mientras se migran una a una (backlog M-193).

## Formato de respuesta de error

Las lambdas del dominio responden JSON con esta forma:

```json
{ "Error": true, "Codigo": "PROHIBIDO", "Mensaje": "No tienes permiso para crear usuarios.", "Motivos": null }
```

- `Codigo` es estable y sirve para decidir qué mostrar. `Mensaje` es texto para la persona.
- `Motivos` solo trae datos útiles y seguros (motivos de la política de contraseña, roles rechazados, campos rechazados). Nunca trae la contraseña ni datos internos.
- Un error inesperado responde `500 ERROR_INTERNO` sin detalle. El detalle queda en los logs del servidor, también sin datos personales.

## Política de contraseña

La misma que exige el user pool: **8 a 256 caracteres**, al menos una minúscula, una mayúscula, un número y un símbolo, sin espacios al inicio ni al final y sin caracteres de control. Símbolos válidos: `^ $ * . [ ] { } ( ) ? " ! @ # % & / \ , > < ' : ; | _ ~ ` = + -`.

Cuando falla, la respuesta es `400 POLITICA_CONTRASENA` y `Motivos` lista una o varias de estas claves:

| Clave | Significado |
|---|---|
| `Vacia` | No se envió contraseña |
| `Corta` / `Larga` | Menos de 8 o más de 256 caracteres |
| `SinMinuscula` / `SinMayuscula` / `SinNumero` / `SinSimbolo` | Falta ese tipo de carácter |
| `EspaciosExtremos` | Empieza o termina con espacio |
| `CaracteresInvalidos` | Lleva caracteres de control |

## Quién puede qué

| Acción | Roles |
|---|---|
| Crear usuarios y editar sus datos | `Administrador`, `Comercial`, `CEO`, `Desarrollador` |
| Dar o cambiar roles y tiendas de usuarios **existentes** | `Administrador`, `Desarrollador` |
| Al **crear**, asignar roles que no son de administración | Todos los de la primera fila |
| Al crear, asignar `Administrador`, `Comercial`, `CEO` o `Desarrollador` | Solo `Administrador` y `Desarrollador` |
| Dar acceso (roles y tiendas) a **cualquier** cliente desde la vista de clientes de Comercial | `Administrador`, `Desarrollador` (todos los roles) y `Comercial`/`CEO` (solo los de la lista configurable `ROLES_ASIGNABLES_COMERCIAL`: hoy `Tienda`, `Inversionista`, `Proveedor`, `Dropshipper`) |
| Cambiar o recuperar la contraseña | Cualquier persona con acceso al correo de la cuenta, **sin sesión y sin la contraseña actual**: recibe un código al correo (sección *Recuperación de contraseña*). El cambio con sesión y contraseña actual (`/cambio-pass`) se **reemplazó** por este flujo y se eliminará |
| Editar los propios datos de contacto | Cualquier usuario autenticado |

Las listas salen de las variables `ROLES_ADMINISTRACION` y `ROLES_GESTION_PRIVILEGIOS` de cada lambda; si faltan, nadie puede nada. Los nombres de rol se comparan exactos (sin ignorar mayúsculas).

---

## `POST /createUser` — crear un usuario

Requiere header `Token` de una persona con rol de administración.

**Body** (la misma forma que ya envía la vista de usuarios):

```json
{
  "Usuario": {
    "email": "nuevo@tienda.com",
    "numTelefono": "3001234567",
    "tipoDocumento": "CC",
    "documento": "123456789",
    "autorizaDatos": true,
    "roles": ["Tienda"],
    "tiendas": ["TIENDA1"]
  },
  "Contrasena": "Segura#2026x",
  "TipoUsuario": "Tienda"
}
```

- `numTelefono` y `documento` pueden ir como texto o número.
- `TipoUsuario` es una etiqueta opcional de texto libre (`custom:TipoUsuario` en Cognito); **no decide ningún permiso**. Si no hay un valor real, no lo envíes o envía `N/A`. Los valores de los ejemplos (`Interno`, etc.) no significan nada.
- El `username` que mande el front **se ignora**: se calcula como el prefijo del correo, en minúsculas.
- Al menos un rol. Ningún texto pasa de 100 caracteres y el correo no pasa de 254.

| Código HTTP | `Codigo` | Cuándo |
|---|---|---|
| 200 | `OK` | Usuario creado en Cognito (contraseña permanente) y en `Users` |
| 400 | `DATOS_INVALIDOS` | Faltan datos o el cuerpo no es válido |
| 400 | `POLITICA_CONTRASENA` | La contraseña no cumple (ver `Motivos`) |
| 401 | `NO_AUTORIZADO` | Sin `Token`, falso o vencido |
| 403 | `PROHIBIDO` | Sin registro en `Users` o sin rol de administración |
| 403 | `ROL_NO_PERMITIDO` | Pidió un rol que su rol no puede asignar (`Motivos` lista los rechazados) |
| 409 | `USUARIO_DUPLICADO` | Ya existe una cuenta con ese correo (sin distinguir mayúsculas) |
| 500 | `ERROR_INTERNO` | Fallo inesperado. Si el guardado en `Users` falla, la cuenta de Cognito se elimina para no dejar usuarios huérfanos. Entre 2026-11-18 y el arreglo de 2026-11-20 todas las llamadas daban 500 en producción por `Collation` (ADR-AUT-003) |

No se envía correo a la persona creada: `createUser` no manda mensajes. Cognito no le pide cambiar la contraseña en el primer ingreso.

## Cambio de contraseña (reemplazado)

El cambio de contraseña con sesión y contraseña actual (`POST /cambio-pass/codigo` y `POST /cambio-pass`) **ya no es parte del contrato**. Se reemplazó el 2026-11-03 por la [Recuperación de contraseña](#recuperacion-de-contrasena-olvide-mi-contrasena-y-cambio-desde-el-perfil), que sirve igual para «olvidé mi contraseña» y para «cambiar contraseña» desde el perfil, sin contraseña actual.

!!! warning "Para el equipo de front: migrar"
    El modal actual de cambiar contraseña llama a `/cambio-pass`. Hay que **migrarlo al flujo de recuperación** (dos pantallas: pedir el código y escribir código y contraseña nueva). Las dos rutas viejas siguen respondiendo en PreProd solo mientras el front termina sus pruebas, y **se eliminarán** (rutas y código) cuando esas pruebas pasen. El front (rama `feature/inicio-sesion-la-red`) ya usa solo las rutas de recuperación para recuperar y cambiar la contraseña. Desde el PR 577 `POST /cambio-pass` exige además `Codigo` y `SolicitudId`, así que el modal actual ya no funciona en PreProd.

## `/users` — usuarios (GET, POST, PUT)

Todos los métodos requieren header `Token` y que la persona tenga registro en `Users`.

**`GET /users?page=1&email=...`**: sin cambios en la forma de la respuesta (`Resultado` comprimido en gzip y `NumeroPaginas`). Cualquier usuario con un rol de trabajo puede consultar (restringirlo más queda en M-199, porque el front lo usa al iniciar sesión y en listados). **Quien solo tiene el rol `Red social` (o ninguno) recibe únicamente su propio registro**: el filtro y la página que envíe se ignoran. Es así porque cualquier persona puede crear esa cuenta con el registro por autoservicio (PR 578).

**`PUT /users?_id=<id>`** con un cuerpo parcial de campos a cambiar:

| Campo | Quién lo puede cambiar |
|---|---|
| `_id`, `cognitoId`, `email`, `username`, `createdAt` | Nadie por esta ruta (`400 CAMPOS_PROTEGIDOS`) |
| `roles`, `tiendas`, `idtiendas`, `idMensajero` | Roles de gestión de privilegios, y nunca sobre sí mismos (`403 PRIVILEGIOS_NO_PERMITIDOS`) |
| Cualquier otro | Roles de administración sobre cualquiera; cualquier usuario sobre su propio registro |

Nombres de campo que empiezan con `$` o llevan punto se rechazan (`400 DATOS_INVALIDOS`). Si el `_id` no existe responde `404 NO_ENCONTRADO`.

**`POST /users`**: queda para quien tenga rol de administración y solo con roles que pueda asignar. Un documento nuevo no puede reutilizar el `cognitoId` de una cuenta ya registrada (`409 USUARIO_DUPLICADO`). Para crear personas usa `/createUser`, que además crea la cuenta de Cognito.

## `POST /registerContact` — formulario de contacto (público)

Es el formulario de la landing y no exige sesión. Solo acepta `POST` (los demás métodos responden `405`).

- Cuerpo: un arreglo con 1 a 3 contactos, o un contacto suelto.
- Campos aceptados: `userName`, `email`, `phoneNumber`, `source`, `comienzo`, `city`, `NombreComercio`, `ventasPorMes`, `businessType` (texto de hasta 200 caracteres) e `isColombian` (booleano). Cualquier otro campo se descarta.
- Obligatorios: `userName`, `email` válido y `phoneNumber`.
- **No acepta aún los campos de empresa** (`tipoPersona`, `razonSocial`, `nit`, `representanteLegal`): se descartan en silencio. La lambda es net8 con Native AOT y subirla a net10 es una tarea aparte (M-421). Una empresa que no termina el registro llega a Comercial solo con `NombreComercio`; si lo termina, la fila se completa al confirmar.
- `fechaRegistro` y `estado` (`No Contactado`) los pone el servidor; lo que mande el front se ignora.
- Responde `200 OK`, `400 DATOS_INVALIDOS` o `500 ERROR_INTERNO`.

## `POST /obtenerTokenAuth` — token de servicio

La usan **servicios** (Hoko Wallet, Guías, Liquidaciones, intereses de apalancamiento), no el front. Contrato de éxito sin cambios: el cuerpo trae usuario y clave (la clave en Base64) y el token vuelve en el header `Token`. Cambios de seguridad sin romper el contrato: un cuerpo inválido responde `400`, los errores ya no devuelven el mensaje interno de Cognito y se retiró `Access-Control-Allow-Credentials`. La sustitución por credenciales de máquina (OAuth2 `client_credentials`) está en el backlog (M-194).

## Registro por autoservicio con código (spec 008)

Rutas **públicas** (sin `Token`). La persona se registra, recibe un código de 6 dígitos por correo, define su contraseña y **queda activa de inmediato con el rol `Red social`** (sin tiendas). Después Comercial le da el acceso real desde su vista de clientes (siguiente sección). No hay aprobación previa.

```mermaid
sequenceDiagram
  participant P as Persona
  participant F as Front
  participant A as API
  P->>F: llena el formulario
  F->>A: POST /autenticacion/registro/solicitudes
  A-->>F: 202 (siempre igual)
  A->>P: correo con código y enlace ?solicitud=id
  P->>F: abre el enlace, escribe código y contraseña
  F->>A: POST /autenticacion/registro/confirmaciones
  A-->>F: 201 estado ACTIVO
  F->>A: login directo contra Cognito (correo + contraseña)
```

### `POST /autenticacion/registro/solicitudes`

Usa **los mismos nombres de campo del formulario público de contacto** (`/registerContact`), más `autorizaDatos`:

```json
{
  "userName": "Ana Pérez",
  "email": "ana@tienda.com",
  "phoneNumber": "3001234567",
  "source": "Instagram",
  "comienzo": "Ya vendo",
  "city": "Bogotá",
  "NombreComercio": "Tienda Ana",
  "ventasPorMes": "10-50",
  "businessType": "Moda",
  "isColombian": true,
  "autorizaDatos": true
}
```

- **Obligatorios para crear la cuenta:** el correo es lo único que usa Cognito (más la contraseña, que llega en la confirmación). `userName` se usa para saludar en el correo y `phoneNumber` se guarda en `Users`. El resto de campos solo sirve para crear el contacto de Comercial si el front no lo guardó antes con `/registerContact`; está en revisión reducirlos cuando el front confirme qué guarda por su lado. Hoy son obligatorios `userName`, `email` válido, `phoneNumber` y `autorizaDatos: true`. Los demás son opcionales. Textos de hasta 200 caracteres; cuerpo de hasta 16 KB; un campo con tipo equivocado es `DATOS_INVALIDOS`.
- El correo se pasa a minúsculas.
- **Responde 202 con el mismo cuerpo exista o no el correo** (para que nadie descubra qué correos están registrados). Si el correo ya tiene cuenta no se manda código: se manda un aviso de "este correo ya tiene una cuenta".
- Máximo 3 solicitudes por correo por hora; pasado el límite sigue respondiendo 202 pero no envía nada.

| Código HTTP | `Codigo` | Cuándo |
|---|---|---|
| 202 | `OK` | "Si el correo puede registrarse, recibirás un código." |
| 400 | `DATOS_INVALIDOS` | Falta un obligatorio, `autorizaDatos` no es `true`, tipo equivocado, cuerpo demasiado grande, `tipoPersona` desconocido o empresa incompleta o con NIT inválido |

#### Persona natural o empresa (spec 039)

El mismo cuerpo acepta cuatro campos **opcionales** para registrarse como empresa. Sin `tipoPersona` la solicitud se trata como **persona natural**, exactamente como antes: los clientes que no los envían no cambian.

| Campo | Tipo | Regla |
|---|---|---|
| `tipoPersona` | texto | `Natural` o `Juridica` (sin distinguir mayúsculas). Vacío o ausente = `Natural`. Otro valor: `400 DATOS_INVALIDOS` |
| `razonSocial` | texto | **Obligatoria si es `Juridica`**. Hasta 200 caracteres |
| `nit` | texto | **Obligatorio si es `Juridica`**, con dígito de verificación (ver abajo) |
| `representanteLegal` | texto | **Obligatorio si es `Juridica`**. Hasta 200 caracteres |

```json
{
  "tipoPersona": "Juridica",
  "razonSocial": "Mi Empresa SAS",
  "nit": "900.123.456-8",
  "representanteLegal": "Ana Pérez",
  "NombreComercio": "Mi Tienda",
  "userName": "Ana Pérez",
  "email": "ana@empresa.com",
  "phoneNumber": "3001234567",
  "city": "Bogotá",
  "source": "facebook",
  "comienzo": "3 meses",
  "isColombian": true,
  "autorizaDatos": true
}
```

- **`userName` es la persona de contacto**: en empresa, el representante legal. `NombreComercio` es el nombre comercial (opcional; si no se envía, Comercial ve la razón social).
- **NIT.** Se aceptan puntos, espacios y guion (`900.123.456-8`, `900123456 - 8`); sin guion, el último dígito se toma como dígito de verificación (`9001234568`). La base debe tener de 6 a 10 dígitos y el dígito se calcula con el algoritmo de la DIAN (pesos `3, 7, 13, 17, 19, 23, 29, 37, 41, 43, 47, 53, 59, 67, 71` de derecha a izquierda; `resto = suma % 11`; dígito = `resto > 1 ? 11 - resto : resto`). El servidor lo guarda **normalizado** como `NNNNNNNNN-D`. Un NIT con dígito equivocado o formato inválido es `400 DATOS_INVALIDOS`. Ejemplos válidos: `800197268-4` (el de la DIAN) y `900123456-8`.
- **Persona natural** ignora y descarta `razonSocial`, `nit` y `representanteLegal` aunque se envíen.
- El campo con tipo equivocado (por ejemplo `nit` como número) es `400 DATOS_INVALIDOS`.
- La respuesta sigue siendo **202 igual** exista o no el correo: validar el NIT no revela si hay una cuenta.
- **No hay verificación contra la DIAN ni el RUES** y **no se bloquea un NIT repetido** (mejora M-422): el dígito solo descarta errores de digitación.

**El correo** trae el código, su vigencia (15 minutos), el enlace `{URL_REGISTRO}?solicitud=<solicitudId>` y el aviso "si no fuiste tú, ignora este correo". El enlace **no lleva el código ni el correo**. `URL_REGISTRO` hoy es `https://www.logigho.com/app/registro` en PreProd; las pantallas del front viven bajo `/app`; si la ruta cambia, se cambia con una variable de la lambda, sin redesplegar código.

!!! warning "`solicitudId` es solo el valor del parámetro, no la dirección completa"
    El enlace del correo es `https://www.logigho.com/app/registro?solicitud=0Am4r9F-...`. El front debe tomar **solo el valor del parámetro `solicitud`** (en Angular: `route.snapshot.queryParamMap.get('solicitud')`) y enviarlo tal cual en el cuerpo. Si se envía la dirección completa, el servidor no encuentra la solicitud y responde `410 SOLICITUD_VENCIDA` (a propósito no distingue entre «no existe» y «venció»). Ese error no gasta intentos del código.

### `POST /autenticacion/registro/solicitudes/reenvio`

```json
{ "solicitudId": "kT3..." }
```

Envía un código nuevo; **el anterior deja de servir** y los intentos vuelven a cero. Espera 60 segundos entre envíos y máximo 3 por hora.

| Código HTTP | `Codigo` | Cuándo |
|---|---|---|
| 202 | `OK` | Código nuevo enviado |
| 429 | `DEMASIADAS_SOLICITUDES` | Antes de 60 s o más de 3 por hora |
| 410 | `SOLICITUD_NO_DISPONIBLE` | No existe, venció o ya se usó: empezar de nuevo |

### `POST /autenticacion/registro/confirmaciones`

```json
{ "solicitudId": "kT3...", "codigo": "123456", "contrasena": "Segura#2026x" }
```

Crea la cuenta (Cognito y `Users` con rol `Red social`) y actualiza o crea la fila de `RegisterContact` (`estado: "Registrado en plataforma"`, `userId`), **sin duplicar** el contacto que el formulario de la landing ya haya guardado. Si algo falla al crear, la cuenta de Cognito se borra para no dejar huérfanos.

**Cómo queda el usuario en `Users`** (spec 039). Todo registro nuevo lleva `tipoPersona`; la empresa agrega el NIT y el subdocumento `empresa`. Los usuarios anteriores no tienen `tipoPersona`: **los lectores deben tratar su ausencia como `Natural`**.

| Campo | Persona natural | Empresa (`Juridica`) |
|---|---|---|
| `tipoPersona` | `"Natural"` | `"Juridica"` |
| `tipoDocumento` | `""` | `"NIT"` |
| `documento` | `""` | NIT normalizado, p. ej. `"900123456-8"` |
| `empresa` | no existe | `{ razonSocial, nombreComercial?, representanteLegal: { nombre } }` |
| `roles` / `tiendas` | `["Red social"]` / `[]` | `["Red social"]` / `[]` |

`empresa.nombreComercial` solo existe si la persona lo dio. La empresa **no recibe tiendas ni acceso real** al registrarse: Comercial se lo asigna después, igual que a una persona natural. En `RegisterContact` la fila de la empresa lleva además `tipoPersona`, `razonSocial`, `nit`, `representanteLegal` y `NombreComercio` (el nombre comercial o, si no lo dio, la razón social).

| Código HTTP | `Codigo` | Cuándo |
|---|---|---|
| 201 | `OK` + `"estado": "ACTIVO"` | Ya puede iniciar sesión con su correo y su contraseña |
| 400 | `POLITICA_CONTRASENA` | La contraseña no cumple (`Motivos`). **No gasta intento** |
| 400 | `CODIGO_INVALIDO` | Código incorrecto; máximo **5 intentos**, después la solicitud se bloquea |
| 400 | `DATOS_INVALIDOS` | Falta `solicitudId`, `codigo` o `contrasena` |
| 409 | `SOLICITUD_YA_USADA` | Esa solicitud ya se usó |
| 409 | `CORREO_YA_REGISTRADO` | Se creó una cuenta con ese correo mientras tanto |
| 410 | `SOLICITUD_VENCIDA` | Venció (15 minutos), no existe o la clave del código fue retirada |
| 429 | `DEMASIADOS_INTENTOS` | Solicitud bloqueada por 5 códigos incorrectos: empezar de nuevo |
| 500 | `ERROR_INTERNO` | Fallo inesperado |

## Recuperación de contraseña (olvidé mi contraseña y cambio desde el perfil)

Rutas **públicas** (sin `Token`) y un solo flujo para dos pantallas: «Olvidé mi contraseña» (en el ingreso) y «Cambiar contraseña» (en el perfil). Decisión 2026-11-03: **no se pide la contraseña actual**; el factor es el código de un solo uso que llega al correo de la cuenta. Es tan seguro como el resto del sistema porque quien controla el correo ya puede recuperar la cuenta, y contra quien solo tiene una sesión abierta el código basta. Desde el perfil, el front llama a las mismas rutas con el correo del usuario.

```mermaid
sequenceDiagram
  participant P as Persona
  participant F as Front
  participant A as API
  P->>F: escribe su correo
  F->>A: POST /autenticacion/recuperacion/solicitudes
  A-->>F: 202 (siempre igual)
  A->>P: correo con código y enlace ?solicitud=id#codigo=123456
  P->>F: abre el enlace (el código ya viene puesto) y escribe la contraseña nueva
  F->>A: POST /autenticacion/recuperacion/confirmaciones
  A-->>F: 200 contraseña actualizada
  A->>P: correo de aviso del cambio
  F->>A: login directo contra Cognito con la contraseña nueva
```

### `POST /autenticacion/recuperacion/solicitudes`

```json
{ "email": "ana@tienda.com" }
```

- **Responde 202 con el mismo cuerpo exista o no la cuenta** (no revela qué correos están registrados). Si la cuenta existe, guarda la solicitud y manda el código al correo. Si no existe, no hace nada.
- El `solicitudId` **no** viaja en la respuesta: solo llega en el enlace del correo, `{URL_RECUPERACION}?solicitud=<solicitudId>#codigo=<código>` (desde 2026-12-07). El código va en el fragmento (`#`): el navegador no lo manda al servidor ni en el `Referer`. El front lo precarga en las casillas, lo borra de la barra de direcciones y solo lo envía cuando la persona confirma. Ver [ADR-AUT-005](../arquitectura/adr/autenticacion/ADR-AUT-005-boton-del-correo-de-recuperacion-trae-el-codigo.md). `URL_RECUPERACION` hoy es `https://www.logigho.com/app/recuperar`; el equipo de front define la ruta final y se cambia con una variable.
- Límites: 60 segundos entre envíos y 3 por hora por correo; pasado el límite sigue respondiendo 202 sin enviar nada.
- Las cuentas creadas con una red social (Google, etc.) no tienen contraseña propia: el cambio falla con `500` en la confirmación. Pendiente decidir el mensaje (backlog).

| Código HTTP | `Codigo` | Cuándo |
|---|---|---|
| 202 | `OK` | «Si existe una cuenta con ese correo, recibirás un código.» |
| 400 | `DATOS_INVALIDOS` | Falta `email`, no tiene forma de correo o el cuerpo no es válido |

### `POST /autenticacion/recuperacion/confirmaciones`

```json
{ "solicitudId": "kT3...", "codigo": "123456", "contrasena": "Nueva#2026y" }
```

Pone la contraseña nueva en la cuenta que pidió el código, **cierra todas sus sesiones** (refresh tokens) y manda un correo de aviso del cambio. El front debe llevar a la pantalla de ingreso. El `id_token` ya emitido sigue aceptándose hasta que venza (hasta 60 minutos; observación M-215).

| Código HTTP | `Codigo` | Cuándo |
|---|---|---|
| 200 | `OK` | Contraseña actualizada |
| 400 | `POLITICA_CONTRASENA` | La nueva no cumple (`Motivos`). **No gasta intento** |
| 400 | `CODIGO_INVALIDO` | Código incorrecto; máximo **5 intentos**, después se bloquea |
| 400 | `DATOS_INVALIDOS` | Falta `solicitudId`, `codigo` o `contrasena` |
| 409 | `SOLICITUD_YA_USADA` | Ese código ya se usó |
| 410 | `SOLICITUD_VENCIDA` | Venció (15 minutos), no existe, es de otro tipo (un código de registro no sirve aquí) o la cuenta ya no existe: pedir uno nuevo |
| 429 | `DEMASIADOS_INTENTOS` | Bloqueada por 5 códigos incorrectos: pedir uno nuevo |
| 500 | `ERROR_INTERNO` | Fallo inesperado |

Reglas para el front:
- Pantalla «olvidé mi contraseña»: pide el correo y muestra siempre «Si existe una cuenta, te enviamos un código».
- Pantalla del enlace: toma **solo el valor** del parámetro `solicitud`, guárdalo en memoria (no en `localStorage`) y quítalo de la barra con `history.replaceState`.
- «Reenviar código»: vuelve a llamar a `solicitudes` con el correo (hay 60 s de espera y máximo 3 por hora). Cada solicitud genera un código y un enlace nuevos; los anteriores siguen valiendo hasta que venzan, así que la persona debe usar el correo más reciente.
- `contrasena` nunca va a logs ni a la auditoría genérica (`RUTAS_SIN_AUDITORIA`: agrega `recuperacion/solicitudes` y `recuperacion/confirmaciones`).

## Asignación de acceso por Comercial (vista de clientes)

Para que Comercial convierta a una persona registrada (`Red social`) en un cliente con acceso real **sin tener la pantalla de usuarios**. Ambas rutas requieren `Token` y rol de administración (`Administrador`, `Comercial`, `CEO`, `Desarrollador`).

### `GET /autenticacion/roles-asignables`

Devuelve los roles que **quien consulta** puede dar. Úsalo para llenar el selector.

```json
{ "Error": false, "Codigo": "OK", "Mensaje": "", "Motivos": null, "Roles": ["Tienda", "Inversionista", "Proveedor", "Dropshipper"] }
```

Para `Administrador` y `Desarrollador` son todos los roles activos; para `Comercial` y `CEO`, solo los de la lista configurable `ROLES_ASIGNABLES_COMERCIAL` (nunca roles de administración). Errores: `401 NO_AUTORIZADO`, `403 PROHIBIDO`.

### `POST /autenticacion/usuarios/{usuarioId}/acceso`

```json
{ "roles": ["Tienda"], "tiendas": ["TIENDA1"] }
```

- `usuarioId`: el `userId` de la fila de `RegisterContact` (se guarda al registrarse) **o** el `_id` del usuario en `Users`. Cualquiera de los dos sirve.
- `roles`: lista no vacía. `tiendas` es opcional: si no se envía, se conservan las que tiene; si se envía, **reemplaza** la lista.
- **Quien asigna solo controla los roles que puede asignar**: los demás roles del usuario se conservan. Y **se quita siempre el rol inicial `Red social`**, salvo que se pida a propósito. Ejemplo: un cliente con `Red social`, a quien Comercial asigna `Tienda`, queda solo con `Tienda`.
- Comercial puede cambiar a **cualquier cliente**, pero no a un usuario con rol de administración, ni a sí mismo.
- Queda un registro en la colección de auditoría (quién, a quién, roles antes y después), sin datos personales.

| Código HTTP | `Codigo` | Cuándo |
|---|---|---|
| 200 | `OK` | Acceso actualizado |
| 400 | `DATOS_INVALIDOS` | Cuerpo roto, `roles` vacío, o nombres en blanco |
| 401 | `NO_AUTORIZADO` | Sin `Token`, falso o vencido (se evalúa **antes** que el cuerpo) |
| 403 | `PROHIBIDO` | Sin registro en `Users` o sin rol de administración |
| 403 | `ROL_NO_PERMITIDO` | Pidió un rol que no puede dar (`Motivos` lista los rechazados) |
| 403 | `AUTO_ASIGNACION_NO_PERMITIDA` | Intentó cambiar su propio acceso |
| 403 | `USUARIO_PROTEGIDO` | Comercial intentó cambiar a alguien con rol de administración |
| 404 | `NO_ENCONTRADO` | No existe ese usuario |
| 500 | `ERROR_INTERNO` | Fallo inesperado |

Para cambiar roles de usuarios que ya tienen acceso, o los de otro administrador, sigue sirviendo la vista de usuarios (`PUT /users`, solo `Administrador` y `Desarrollador`).
