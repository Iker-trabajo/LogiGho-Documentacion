---

## Autor: Yadilton Torres

Fecha creacion: 2026-12-22  
Estado: desarrollo  
Tipo: colección

# Campos de AccesoProveedores

**Colección:** `AccesoProveedores`  
**Escribe:** el panel del Administrador en [Proveedores](../proveedores/proveedores.md#publico-o-privado-administrador)  
**Lee:** Proveedores, Productos y las pantallas que crean pedidos, por medio de `VisibilidadProveedoresRepository`

---

## ¿Qué guarda?

Si un proveedor es **público** o **privado** y, si es privado, qué tiendas lo ven. Hay **un documento por proveedor**. Si llegara a haber varios del mismo, manda el de `FechaActualizacion` más reciente.

Un proveedor **sin documento** está «Sin definir»: no les aparece a los vendedores (ver [las reglas](../../../core/visibilidad-proveedores.md#reglas)).

---

## Campos

| Campo | Tipo | Qué es |
| --- | --- | --- |
| `_id` | ObjectId | El que pone Mongo |
| `IdProveedor` | texto | `Tienda.Id` del proveedor |
| `NombreProveedor` | texto | Nombre de la tienda al guardar, de referencia |
| `Visibilidad` | texto | `Publico` o `Privado`. Un valor que no se reconoce cuenta como privado |
| `TiendasAutorizadas` | lista de texto | `Tienda.Id` de cada tienda que lo ve. Vacía si es público |
| `ActualizadoPor` | texto | Correo de quien hizo el último cambio |
| `FechaActualizacion` | texto | Fecha y hora en ISO 8601 UTC |

El **ecosistema no se guarda**: en pantalla sirve para marcar todas sus tiendas de una vez. Una tienda que entre después al ecosistema **no** queda autorizada sola.

---

## Ejemplos

Proveedor público:

```json
{
  "IdProveedor": "100001",
  "NombreProveedor": "PROVEEDOR EJEMPLO",
  "Visibilidad": "Publico",
  "TiendasAutorizadas": [],
  "ActualizadoPor": "usuario@tienda.com",
  "FechaActualizacion": "2026-12-22T15:20:11.000Z"
}
```

Proveedor privado que ven dos tiendas:

```json
{
  "IdProveedor": "100002",
  "NombreProveedor": "PROVEEDOR EJEMPLO 2",
  "Visibilidad": "Privado",
  "TiendasAutorizadas": ["100010", "100011"],
  "ActualizadoPor": "usuario@tienda.com",
  "FechaActualizacion": "2026-12-22T15:24:40.000Z"
}
```

---

## Cómo se guarda

| Acción | Llamada |
| --- | --- |
| Leer | `consultarGenerico` en `metodoGenerico?coleccion=AccesoProveedores`. Un 404 cuenta como colección vacía |
| Definir un proveedor | Vuelve a leer la colección y hace `actualizarGenerico` si ya tiene documento, o `insertarGenerico` si no |
| Publicar por ecosistema | `insertarGenerico` con los nuevos y `actualizarGenerico` de los que ya existían, de a 5 |

---

## Historial de cambios

| Fecha | Autor | Cambio |
| --- | --- | --- |
| 2026-12-22 | Yadilton Torres | Creación de la colección: un documento por proveedor, `Visibilidad` y `TiendasAutorizadas` |
