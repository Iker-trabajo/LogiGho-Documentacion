---

## Autor: Santiago

Fecha creacion: 2026-12-07
Estado: desarrollo
Tipo: vista y componente

# Vista y componente: ventanas de Crear y Actualizar de Tiendas, Roles y Usuarios

**Ubicación:**

- Crear: `src/app/views/administracion/{tiendas,roles,usuarios}`
- Actualizar: `src/app/components/actualizacion-campos` (componente compartido que abre `app-tables`)
- Reglas: `src/app/components/actualizacion-campos/campos-colecciones.ts`

**Acceso:** Autenticado, con los roles que ya tenían esas pantallas (no cambió).

---

## ¿Qué hace?

Las seis ventanas (Crear y Actualizar de Tiendas, Roles y Usuarios) tienen el mismo diseño, por secciones, y funcionan igual:

- **ESC** cierra. Si hay cambios sin guardar, pregunta antes de salir.
- **Al Actualizar**, antes de guardar muestra el antes y después de cada campo.
- **Datos fijos** (ids, correo del usuario, fechas): se ven bloqueados y se pueden copiar.
- **Campos obligatorios**: llevan `*`. Al intentar crear con alguno vacío, el aviso dice cuáles faltan, se marcan en rojo y la ventana baja hasta el primero.
- **Los avisos** de éxito, error, "sin cambios" y "falta completar" usan los colores del modo activo (claro, oscuro o Aurora).

---

## Reglas por colección

| Colección | Regla |
| --- | --- |
| Tienda | El tipo se elige en tarjetas (Dropshipping, Propia, Proveedor). **Máximo 2.** Los valores viejos guardados que no son tarjeta no cuentan para el máximo y no se borran. |
| Tienda | Propia o Proveedor **exigen ciudad y dirección**, al crear y al actualizar. |
| Tienda | La ciudad se elige por nombre y se guarda el código DANE. Sucursal solo admite números. Remitente es opcional; vacío se guarda `N/A`. |
| Tienda | Al crear se puede poner la **foto de la tienda** (opcional). Si no sube, la tienda se crea igual y sale un aviso. Ver [Foto de la tienda](../../../components/foto-tienda.md). |
| Tienda | No se editan: Id y nombre. Transportadora e Integración no se muestran; el dato no se borra. |
| Rol | El nombre no se edita al actualizar. Crear pide nombre y descripción. |
| Usuario | Se edita el `username`: de 3 a 60 caracteres, en minúsculas, sin espacios ni tildes (`a-z 0-9 . _ + -`). El servidor también lo valida y rechaza repetidos. |
| Usuario | No se editan: correo, id de Cognito, fechas y autorización de datos. |
| Usuario | Crear pide usuario, documento, teléfono, correo, rol, tiendas (salvo si el único rol es Inversionista), contraseña y estado. |

---

## Qué se envía al guardar (Actualizar)

- **Tiendas y Roles:** solo los campos que cambiaron, más el `_id`. Lo que no viaja no se toca.
- **Usuarios:** solo los campos que cambiaron, a `PUT /users` (ver [Autenticación](../../../../backend/autenticacion.md)).
- Los campos bloqueados nunca se envían.

Bloquear en el front evita errores en pantalla, pero no es seguridad: la validación real está en el backend.

---

## Búsquedas por correo

El perfil de tienda, los usuarios de una tienda y la creación de la cuenta del dueño buscan al usuario por **correo** (antes por `username`), porque el `username` ahora puede cambiar. Prueban el correo tal como está y en minúsculas.

---

## Arreglo: casillas que no se marcaban

En Crear Usuario y en Configuración de entregas, el clic en el fondo de la ventana usaba la expresión `$event.target === $event.currentTarget && cerrar()`. Cuando el clic era en una casilla, la expresión daba `false`, y Angular, al recibir `false` de un manejador de la plantilla, llama a `preventDefault()`: la casilla no se marcaba. Ahora un método del componente (`alClicEnTelon`) hace la comparación y no devuelve nada.

---

## Pruebas

- `actualizacion-campos.component.spec.ts`: campos bloqueados, solo cambios en el cuerpo, máximo 2 tipos, ubicación obligatoria y `username` válido.
- `usuarios.component.spec.ts`: las casillas de rol, tiendas y "Todas" se marcan con clic real.
