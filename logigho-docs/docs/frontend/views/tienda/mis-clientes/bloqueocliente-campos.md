---

## Autor: Yadilton Torres

Fecha creacion: 2026-12-16  
Estado: desarrollo  
Tipo: colección

# Campos de Bloqueocliente

**Colección:** `Bloqueocliente`  
**Escribe:** [Mis clientes](mis-clientes.md) y los [Avisos al crear guías](../../../core/aviso-clientes.md) (al desbloquear)  
**Lee:** las mismas pantallas, por medio de `ClientesTiendaRepository`

---

## ¿Qué guarda?

El registro de cada vez que alguien **bloquea o desbloquea** a un cliente en una tienda. Cada acción es un documento nuevo: **nunca se edita ni se borra** uno anterior. El estado actual de un cliente en una tienda es el de su documento más reciente:

- último `Accion` = `Bloqueado` → la tienda no puede generarle guías nuevas;
- último `Accion` = `Desbloqueado`, o ningún documento → el cliente funciona normal.

El documento se inserta con el método genérico (`insertarGenerico` en `metodoGenerico?coleccion=Bloqueocliente`), que lo guarda tal cual.

---

## Campos

| Campo | Tipo | Qué es |
| --- | --- | --- |
| `_id` | ObjectId | El que pone Mongo |
| `Id` | número | Id propio, numerado desde 1. Se calcula como el mayor `Id` guardado + 1 (`pipelineUltimoIdBloqueo`) |
| `Telefono` | número | Teléfono del cliente, igual que `PedidosInter.Telefono` (10 dígitos, sin el 57) |
| `Identificacion` | número | Documento del cliente. **Solo se guarda si el cliente no tiene teléfono**; si lo tiene, el campo no va |
| `NombreCliente` | texto | Nombre del cliente al momento de la acción, solo de referencia |
| `Tienda` | texto | Nombre de la tienda, igual que `PedidosInter.Tienda` |
| `Idtienda` | texto | Id de la tienda, igual que `PedidosInter.Idtienda` |
| `Accion` | texto | `Bloqueado` o `Desbloqueado` |
| `Motivo` | texto | Lo que escribió quien hizo el cambio. **Opcional**: vacío si no escribió nada. Hasta 200 caracteres |
| `Usuario` | texto | Correo de quien bloqueó o desbloqueó (`sessionStorage.emailaddress`) |
| `Fecha` | texto | Fecha y hora en ISO 8601 UTC. En pantalla se muestra en hora local |

El cliente se reconoce por `Telefono` o, si no hay, por `Identificacion`: la misma regla con la que la lista agrupa los pedidos (ver [Clientes de la tienda](../../../core/clientes-tienda.md#quien-es-un-cliente)).

---

## Ejemplos

Bloqueo:

```json
{
  "Id": 1,
  "Telefono": 3001234567,
  "NombreCliente": "Cliente de ejemplo",
  "Tienda": "TIENDA EJEMPLO",
  "Idtienda": "100001",
  "Accion": "Bloqueado",
  "Motivo": "Devolvió los últimos pedidos",
  "Usuario": "usuario@tienda.com",
  "Fecha": "2026-12-17T13:47:08.197Z"
}
```

Desbloqueo del mismo cliente en la misma tienda, sin motivo:

```json
{
  "Id": 2,
  "Telefono": 3001234567,
  "NombreCliente": "Cliente de ejemplo",
  "Tienda": "TIENDA EJEMPLO",
  "Idtienda": "100001",
  "Accion": "Desbloqueado",
  "Motivo": "",
  "Usuario": "usuario@tienda.com",
  "Fecha": "2026-12-17T15:52:53.752Z"
}
```

---

## Cómo se lee

| Consulta | Para qué |
| --- | --- |
| `pipelineBloqueos(claves, tiendas)` | Estado actual de los clientes de una página: último documento por cliente y tienda |
| `pipelineBloqueadosDeTiendas(tiendas, tienda)` | Filtro «Bloqueados»: los que siguen bloqueados en esas tiendas |
| `pipelineHistorialBloqueos(clave, tienda, 50)` | Registro de bloqueos del detalle, del más reciente al más antiguo |
| `pipelineUltimoIdBloqueo()` | El mayor `Id`, para numerar el siguiente |

Todas filtran el cliente por `Telefono` y/o `Identificacion` (`filtroClientesBloqueo`) y lo agrupan con `$first` después de ordenar por `Fecha`.

---

## Índices

Los índices se crean a mano en la base:

- `{ Telefono: 1, Tienda: 1 }`
- `{ Identificacion: 1, Tienda: 1 }`
- `{ Id: -1 }`

---

## Historial de cambios

| Fecha | Autor | Cambio |
| --- | --- | --- |
| 2026-12-16 | Yadilton Torres | Creación de la colección: `Id` propio, cliente por `Telefono` (o `Identificacion` sin teléfono), `NombreCliente`, `Idtienda`, `Accion` Bloqueado / Desbloqueado y `Fecha` en UTC |
| 2026-12-17 | Yadilton Torres | `Motivo` opcional también al bloquear; los desbloqueos hechos al crear guías se guardan igual |
