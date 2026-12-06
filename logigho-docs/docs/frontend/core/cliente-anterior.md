---

## Autor: Yadilton Torres

Fecha creacion: 2026-12-06
Estado: desarrollo

# Módulo de dominio: cliente-anterior.ts

**Ubicación:** `src/app/core/domain/cliente-anterior.ts`
**Usado por:** [`PasoClienteComponent`](../components/paso-cliente.md), `ClienteAnteriorRepository` y el paso 2 del `ModalCreacionPedidosComponent` (productos que el cliente pidió antes)

---

## ¿Qué hace?

Reglas **puras** del autollenado de «Crear pedido 1 a 1». Al escribir el teléfono o la cédula de alguien que ya compró, se buscan sus pedidos anteriores en `PedidosInter` y se llenan sus datos. Aquí solo vive la lógica sin HTTP: decidir qué se escribió, leer un pedido guardado y convertirlo a lo que usa el formulario.

Existe aparte del componente para poder probar cada regla sin pintar nada, igual que [reglas-modalidad-pago.ts](reglas-modalidad-pago.md).

---

## Regla de negocio

- **Teléfono o cédula:** 10 dígitos que empiezan por 3 son un celular colombiano (también con indicativo `57`). Lo demás se toma como cédula o NIT. Con menos de 7 dígitos no se busca.
- **Solo pedidos que coinciden de verdad:** el campo `Telefono` a veces trae dos números (`"300.../311..."`) o viene como `{ $numberLong }`. Se leen todos los formatos y se descartan los pedidos que no coinciden.
- **Ciudad:** el pedido guarda el **nombre** de la ciudad, no el código DANE. Se traduce al valor del selector ("DEPARTAMENTO - CIUDAD") en este orden: código DANE exacto → ciudad + departamento → ciudad única con ese nombre. Si no hay coincidencia segura queda vacía y el usuario la elige a mano. Bogotá se reconoce con "BOGOTA, D.C." o "CUNDINAMARCA".
- **Direcciones:** hasta 5 distintas, de la más reciente a la más antigua.
- **Productos:** los del último pedido y hasta 5 distintos que ha pedido antes. Solo se ofrecen si son de la misma tienda elegida.

Campos de `PedidosInter` que se leen (verificados contra un export real de la colección):

| Campo | Cómo viene |
|---|---|
| `Telefono` | Número, `{ $numberLong }` o texto con dos números |
| `NombreCompleto`, `Direccion` | Texto |
| `Identificacion(Opcional)` | Hoy casi siempre 0 |
| `Ciudad` | Nombre de la ciudad |
| `Departamento` | "CIUDAD/DEPARTAMENTO" |
| `TipoEntrega` (o `TipoDeEntrega`) | 1 = entrega en dirección, 2 = reclame en oficina |
| `FechaCarga` | "AAAA-MM-DD HH:mm:ss" |

---

## API del módulo

| Función | Descripción |
|---|---|
| `interpretarBusqueda(texto)` | Devuelve `{ tipo: 'telefono' \| 'documento', digitos }`, o `null` si hay muy pocos dígitos |
| `soloDigitos(valor)` / `leerNumeroMongo(valor)` | Limpian números guardados como número, texto o `$numberLong` |
| `telefonosDelPedido(pedido)` / `pedidoCoincide(pedido, busqueda)` | Teléfonos de un pedido y si coincide con lo buscado |
| `documentoDelPedido(pedido)` | Cédula real del pedido, o `""` |
| `tipoEntregaDelPedido(pedido)` | `'ENTREGA EN DIRECCION'` o `'RECLAME EN OFICINA'` |
| `productosDelPedido(pedido)` | Productos con su cantidad (`IdStockN` es el `idproducto` del catálogo) |
| `resolverCiudad(pedido, ciudades)` | Valor del selector de ciudad, o `""` |
| `armarClienteAnterior(pedidos, busqueda, ciudades)` | Arma el `ClienteAnterior` con los pedidos que coinciden, o `null` |
| `datosParaFormulario(cliente, direccion?)` | Lo que el autollenado deja en el formulario |
| `camposCambiados(...)` | Campos que el usuario cambió respecto a lo que se llenó solo (sin espacios de más ni mayúsculas) |

Constantes: `MIN_DIGITOS_BUSQUEDA = 7`, `MAX_DIRECCIONES = 5`, `MAX_PRODUCTOS_ANTERIORES = 5`.

---

## Endpoints que consume

Este módulo no consume endpoints. La consulta a `PedidosInter` la hace `ClienteAnteriorRepository` (ver [paso-cliente.md](../components/paso-cliente.md#servicios-y-endpoints)).

---

## Historial de cambios

| Fecha | Autor | Cambio |
|---|---|---|
| 2026-12-06 | Yadilton Torres | Creación del módulo para el autollenado del paso Cliente del 1 a 1. |

---

## Observaciones

- Tests: `cliente-anterior.spec.ts` (28 pruebas): interpretar la búsqueda, lectura de números guardados, cédula, tipo de entrega, ciudad, armar el cliente, y formulario y cambios.
- Nada de esto modifica pedidos: el pedido anterior solo se lee.
