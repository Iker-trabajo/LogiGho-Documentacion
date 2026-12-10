---

## Autor: Yadilton Torres

Fecha creacion: 2026-11-19  
Estado: activo  
Tipo: modelo de datos

# Estado de las cuentas bancarias (activa / inactiva)

**Colección:** `CuentasBancarias`  
**Quién lo cambia:** [Panel comercial](../../comercial/panel-comercial/panel-comercial.md#cuentas-bancarias)  
**Quién lo respeta:** [Mi perfil](perfil.md#cuentas-bancarias)

---

## ¿Qué hace?

Permite que Comercial **inactive una cuenta bancaria** para que la persona ya no la vea en Mi perfil, sin borrarla. Así los desembolsos y novedades viejos que la usaron siguen mostrando a qué cuenta se pagó.

Para cambiar de cuenta: Comercial inactiva la vieja y la persona agrega la nueva. Si la persona necesita volver a usar la misma, Comercial la **reactiva** (no se crea un registro repetido).

---

## Campos

Desde el 9 de diciembre de 2026 hay dos formas de registro (ver [Cuentas bancarias](../../../core/cuentas-bancarias.md)). En la **nueva**, `Estado`, `FechaEstado` y `UsuarioEstado` van **una sola vez** en el registro y valen para todas sus tiendas. En la **vieja** van en **cada cuenta** de la lista `CuentasBancoTienda`, al lado de `IdTienda`:

```json
{
  "IdTienda": "10",
  "Tienda": "akazuki",
  "CuentaBancaria": { "Id": "…", "Banco": { "Nombre": "Bancolombia" }, "...": "..." },
  "Estado": "Inactiva",
  "FechaEstado": "2026-11-19T20:15:00.000Z",
  "UsuarioEstado": "comercial@logigho.com"
}
```

| Campo | Tipo | Descripción |
| --- | --- | --- |
| `Estado` | `"Activa"` \| `"Inactiva"` | **Opcional.** Sin el campo, la cuenta cuenta como **activa** (así no hubo que migrar las cuentas viejas) |
| `FechaEstado` | ISO en UTC | Cuándo se cambió por última vez |
| `UsuarioEstado` | correo en minúsculas | Quién la cambió (`sessionStorage.emailaddress`) |

Se lee con `estadoCuenta()`, sin mayúsculas. Un `Pendiente` que haya quedado de pruebas se lee como inactiva. Las cuentas nuevas **nacen activas**.

Si una cuenta vieja está en varias tiendas con estados distintos, manda el más restrictivo: si alguna es inactiva, inactiva (`estadoMasRestrictivo`).

---

## Cómo se guarda

`PanelComercialRepository.cambiarEstadoCuenta(cuenta, activa, correoCliente)`:

1. Vuelve a leer `CuentasBancarias` justo antes de escribir, para no pisar una cuenta que se haya agregado mientras el panel estaba abierto.
2. Arma el cambio con `planearCambioCuenta(..., { pasarAFormaNueva: false })`: cambia el estado **en todas las tiendas de la cuenta**, donde ya está, sin mover nada. Si no la encuentra, **no escribe nada** y avisa *"No se encontró la cuenta: recarga el panel e inténtalo de nuevo."*
3. Cambia solo `Estado`, `FechaEstado` y `UsuarioEstado` y conserva lo demás.
4. `actualizarGenerico` en `metodoGenerico?coleccion=CuentasBancarias`: con los campos de estado (forma nueva) o con `{ CuentasBancoTienda }` (forma vieja).

Las cuentas viejas **sin número** se cambian como antes: solo esa entrada, porque no se sabe cuáles entradas son la misma cuenta.

---

## Dónde se respeta

| Pantalla | Comportamiento |
| --- | --- |
| Mi perfil | No muestra las inactivas. No deja registrar de nuevo una cuenta inactiva (mismo número, banco y tienda): pide hablar con un asesor |
| Panel comercial | Muestra todas, activas primero, con etiqueta y botón Activar / Inactivar. No deja cambiar las tiendas de una inactiva |
| Desembolso, Desembolso apalancamiento, Desembolso inversionista | Solo ofrecen cuentas activas (`cuentaUtilizable`). Leen todas las páginas y los dos formatos |
| Novedades | Muestra todas (activas e inactivas), con los dos formatos: los roles altos necesitan ver a qué cuenta se pagó |

---

## Historial de cambios

| Fecha | Autor | Cambio |
| --- | --- | --- |
| 2026-11-19 | Yadilton Torres | Creación del campo `Estado` y su uso en Mi perfil y Panel comercial. Probado en PreProd (inactivar y reactivar) |
| 2026-12-09 | Yadilton Torres | Estado una sola vez en la forma nueva; activar o inactivar cambia todas las tiendas de la cuenta |
| 2026-12-10 | Yadilton Torres | Cuentas nuevas activas (sin «Pendiente»); los 3 desembolsos solo ofrecen cuentas activas |

---

## Observaciones

- **Backend:** confirmar que `actualizarGenerico` actualiza solo los campos enviados y no reemplaza el registro completo.
- Una cuenta que se reactiva conserva los campos con `Estado: "Activa"`.
