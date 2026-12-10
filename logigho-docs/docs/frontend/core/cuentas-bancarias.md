---

## Autor: Yadilton Torres

Fecha creacion: 2026-12-10  
Estado: activo  
Tipo: utilidad compartida

# Utilidad: Cuentas bancarias (formato, estado y escritura)

**Ubicación:** `src/app/shared/utils/cuentas-bancarias.ts`  
**Pruebas:** `cuentas-bancarias.spec.ts` (28)  
**Colección:** `CuentasBancarias`  
**Dónde se usa:** [Mi perfil](../views/tienda/perfil/perfil.md#cuentas-bancarias), [Panel comercial](../views/comercial/panel-comercial/panel-comercial.md#cuentas-bancarias), Seguimiento de clientes, los 3 desembolsos (normal, apalancamiento e inversionista), Novedades y el listado `cuentasbancarias`

---

## ¿Qué hace?

Reúne en un solo lugar las reglas de la colección `CuentasBancarias`, que antes estaban repetidas en cada pantalla:

- **Leer** las cuentas venga el registro en la forma vieja o en la nueva.
- **Leer toda la colección**, página por página.
- Saber el **estado** de una cuenta y si sirve para un desembolso.
- Saber cuándo **dos cuentas son la misma** (banco + tipo + número).
- **Planear** cada cambio (crear, editar, cambiar tiendas, activar o inactivar) sin escribir nada: los repositorios solo envían lo que el plan dice.

Con esto **una cuenta bancaria puede estar en varias tiendas** y tiene **un solo estado**.

---

## Las dos formas del registro

### Vieja (todas las que ya existían)

Una entrada por tienda; el estado y los datos del banco se repiten en cada una. No se toca hasta que alguien edita esa cuenta.

```json
{
  "CuentasBancoTienda": [
    { "IdTienda": "10", "Tienda": "akazuki", "Estado": "Activa", "CuentaBancaria": { "Id": "…", "TipoCuenta": {}, "Banco": {}, "Persona": {} } }
  ]
}
```

### Nueva (cuentas creadas desde Mi perfil, y las viejas cuando se editan)

El estado y los datos del banco van **una sola vez**, con la lista de tiendas. Siempre los mismos campos y en el mismo orden (`formaCuenta`); lo que no se sabe queda vacío (`''`), nunca se inventa.

```json
{
  "Id": "cta_…",
  "CorreoUsuario": "cliente@correo.com",
  "Estado": "Activa",
  "FechaEstado": "2026-12-09T20:15:00.000Z",
  "UsuarioEstado": "cliente@correo.com",
  "FechaCreacion": "2026-12-09T20:15:00.000Z",
  "CuentaBancaria": { "Id": "…", "TipoCuenta": {}, "Banco": {}, "Persona": {} },
  "Tiendas": [ { "IdTienda": "10", "Tienda": "akazuki" } ]
}
```

| Campo | Descripción |
| --- | --- |
| `Id` | Nombre fijo de la cuenta (`cta_…`). Una vez puesto no cambia |
| `CorreoUsuario` | Dueño de la cuenta, en minúsculas. Así se encuentra aunque no tenga tiendas |
| `Estado` | `Activa` o `Inactiva` (ver [Estado de las cuentas](../views/tienda/perfil/cuentas-estado.md)) |
| `FechaEstado` / `UsuarioEstado` | Cuándo y quién cambió el estado por última vez |
| `FechaCreacion` | Solo en las cuentas creadas así; de las viejas no se sabe y queda vacía |
| `CuentaBancaria` | Banco, tipo, número y titular, con la forma de siempre (`armarDatosCuentaBancaria`) |
| `Tiendas` | Tiendas que usan la cuenta. **Puede estar vacía** (cuenta sin tiendas todavía) |
| `Eliminada` / `FechaEliminada` | Solo si se eliminó: se marca, **no se borra** el registro |

`esFormaNueva(doc)` dice en qué forma viene un registro.

---

## Funciones

### Lectura

| Función | Qué hace |
| --- | --- |
| `entradasCuentas(doc)` | Devuelve las cuentas de un registro como **entradas por tienda**, en cualquiera de las dos formas. En la nueva, cada tienda recibe el estado y los datos del banco. Una cuenta sin tiendas o eliminada no da entradas: así no sale en desembolsos. **Siempre leer con esta función** |
| `leerTodasLasCuentas(consumo, descompresion)` | Toda la colección, página por página (tope de 200 páginas). Antes los desembolsos leían solo la página 1 y una cuenta en la página 2 no salía |
| `estadoCuenta(valor)` | Vacío o `Activa` → activa; `Inactiva` → inactiva. Un `Pendiente` viejo se lee como inactiva |
| `cuentaUtilizable(entrada)` | Solo una cuenta activa (o vieja, sin estado) sirve para pedir un desembolso |
| `estadoMasRestrictivo(estados)` | Si alguno es inactiva, inactiva |
| `claveCuenta(cuenta)` / `claveDeDatos(...)` | Lo que hace única a una cuenta: banco + tipo + número (RN-03). El mismo celular en Nequi y en Daviplata son dos cuentas |
| `normalizarNumeroCuenta(numero)` | Número sin espacios, puntos ni guiones, solo para comparar |

### Listas de los formularios

`TIPOS_DOCUMENTO_CUENTA`, `TIPOS_CUENTA_BANCARIA` y `BANCOS_CUENTA`: las mismas opciones en Mi perfil y en el Panel comercial.

### Escritura (planes)

Estas funciones **no escriben**: dicen qué registro cambiar y cómo. Se prueban sin base.

| Función | Qué hace |
| --- | --- |
| `armarCuentaNueva(correo, tiendas, cuentaBancaria)` | Un registro nuevo, **activo**, con sus tiendas (pueden ser ninguna) |
| `planearCambioCuenta(documentos, clave, …, cambio, opciones)` | Arma el cambio de una cuenta que ya existe, en registros viejos, nuevos o en los dos. Nunca toca otras cuentas |
| `formaCuenta(datos)` | Pone los campos en el orden de siempre |

`planearCambioCuenta` trabaja de dos maneras:

| Opción | Uso | Resultado |
| --- | --- | --- |
| `pasarAFormaNueva: true` | Ediciones: agregar o quitar tiendas, corregir datos | La cuenta queda en **un registro con la forma nueva** (el que ya tenga, uno viejo que solo tenía esta cuenta, o uno que se inserta). Sus entradas salen de los registros viejos y las demás cuentas de esos registros quedan igual |
| `pasarAFormaNueva: false` | Comercial activa o inactiva | Solo cambia el estado **donde ya está**, sin mover nada |

Si no encuentra la cuenta lanza `CuentaNoEncontradaError` (*"No se encontró la cuenta: recarga la página e inténtalo de nuevo."*).

---

## Reglas

- **Ningún registro se borra.** Eliminar marca `Eliminada` y le quita las tiendas.
- Antes de escribir, los repositorios **vuelven a leer** la colección para no pisar cambios hechos mientras la pantalla estaba abierta.
- El plan se envía en orden (insertar primero, luego actualizar). Si falla después de una parte, se avisa que quedó **a medias**.
- Una cuenta vieja **sin número** no se puede pasar a la forma nueva: no se sabe cuáles entradas son la misma cuenta. Se cambia solo esa entrada, como antes.
- Solo se usan tiendas **con ID LOGI**: los desembolsos buscan la cuenta por la tienda.

---

## Historial de cambios

| Fecha | Autor | Cambio |
| --- | --- | --- |
| 2026-12-09 | Yadilton Torres | Creación: formato nuevo (una cuenta en varias tiendas, estado una vez), lectura de las dos formas y planes de escritura |
| 2026-12-10 | Yadilton Torres | `leerTodasLasCuentas` en los 3 desembolsos, Novedades y el listado; sin estado «Pendiente»: las cuentas nuevas nacen activas |

---

## Observaciones

- **Backend:** confirmar que `actualizarGenerico` actualiza solo los campos enviados y no reemplaza el registro completo (los planes dependen de eso).
- Los desembolsos muestran 8 etiquetas repetidas en el usuario de prueba (misma cuenta en varias tiendas); ya pasaba antes.
