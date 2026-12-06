---

## Autor: Yadilton Torres

Fecha creacion: 2026-12-06
Estado: desarrollo
Tipo: componente

# Componente: PasoClienteComponent

**Selector:** `app-paso-cliente`
**Ubicación:** `src/app/components/modal-creacion-pedidos/components/paso-cliente/`
**Acceso:** Autenticado | paso 1 del `ModalCreacionPedidosComponent`

---

## ¿Qué hace?

Es el paso 1 del [modal de creación de pedidos](modal-creacion-pedidos.component.md): quién recibe el paquete y dónde se entrega. Si el cliente ya compró antes, se escribe su teléfono o su cédula y el formulario se llena solo con su último pedido.

No crea formularios propios: escribe directamente en los controles que le pasa el padre (`guiaForm` y la ciudad destino de `shippingForm`). Así lo que se envía al crear la guía sale de los mismos campos de siempre. La búsqueda **solo lee** pedidos anteriores; el pedido nuevo se crea con lo que quede en pantalla.

---

## Decoradores

| Decorador | Nombre | Tipo | Descripción |
|---|---|---|---|
| `@Input` (requerido) | `guiaForm` | `FormGroup` | Formulario de la guía del padre (nombre, teléfono, cédula, correo, dirección, tipo de entrega) |
| `@Input` (requerido) | `ciudadDestinoControl` | `FormControl` | Ciudad destino de `shippingForm` |
| `@Input` | `ciudades` | `CiudadSelector[]` | Ciudades del selector ("DEPARTAMENTO - CIUDAD"), ya cargadas por el padre |
| `@Output` | `clienteChange` | `EventEmitter<ClienteAnterior \| null>` | Cliente encontrado (o `null`), para el resumen lateral del padre y para ofrecer sus productos en el paso 2 |

---

## UI

Tres bloques numerados:

1. **¿Ya te compró antes?** — buscador por teléfono o cédula. Si lo encuentra, muestra una tarjeta con el nombre, cuántos pedidos tiene y la fecha del último, y el botón «No es este cliente».
2. **¿Quién recibe el paquete?** — nombre, teléfono, cédula y correo. Cédula y correo son «Opcional».
3. **¿Dónde se entrega?** — ciudad (lista propia, [`ListaCiudadesComponent`](modal-creacion-pedidos.component.md#diseno-del-1-a-1-diciembre-2026)), tipo de entrega en dos opciones grandes (en dirección / reclame en oficina) y dirección. Si el cliente tiene otras direcciones, salen para elegir.

Detalles de diseño:

- Un campo que el usuario cambia respecto a lo que se llenó solo queda marcado como **«actualizado»**.
- Las etiquetas con «Opcional» quedan a la misma altura que las demás.
- Los ejemplos empiezan por «Ej:» y se ven en cursiva y más tenues, para que no parezcan datos ya llenos.

---

## Cómo busca

- Busca desde el buscador o desde el campo **Teléfono**, cuando tiene un celular completo y todavía no hay un cliente cargado.
- Espera 400 ms después de la última tecla y no repite la misma búsqueda.
- Si el usuario sigue escribiendo, la respuesta de la búsqueda vieja se descarta (`switchMap`).
- Qué se tomó como teléfono y qué como cédula lo decide `interpretarBusqueda()` (ver [cliente-anterior.md](../core/cliente-anterior.md)).

| Estado (`EstadoBusquedaCliente`) | Qué pasa |
|---|---|
| `inactivo` | Nada escrito, o muy pocos dígitos |
| `buscando` | Consulta en curso |
| `encontrado` | Llena nombre, teléfono, cédula (si el pedido tenía una real), ciudad, tipo de entrega y dirección del pedido más reciente |
| `nuevo` | No hay pedidos anteriores: el número buscado pasa a su campo si estaba vacío |
| `sinRespuesta` | La consulta falló o tardó más de 8 s. Mismo trato que un cliente nuevo; solo cambia el aviso. Volver a escribir el número reintenta |

| Método | Qué hace |
|---|---|
| `elegirDireccion(direccion)` | Cambia a otra dirección anterior del cliente (no cuenta como «actualizado») |
| `nuevaDireccion()` | Deja la dirección en blanco para escribir una nueva; la ciudad se conserva |
| `descartarCliente()` | «No es este cliente»: limpia lo que se llenó solo. Cédula y correo no se tocan porque nunca se llenan solos |
| `actualizado(campo)` | El usuario cambió ese campo respecto a lo que se llenó solo |
| `reset()` | Lo llama el padre al reabrir el modal o en «Crear otro pedido» |

El padre lo monta con `[hidden]` (no `*ngIf`) para que la tarjeta del cliente sobreviva al ir y volver entre pasos.

---

## Servicios y endpoints

| Servicio | Método | Endpoint | Cuándo |
|---|---|---|---|
| `ClienteAnteriorRepository` | `buscar(busqueda, ciudades)` | `metodoGenerico?coleccion=PedidosInter` | Al buscar un cliente |

`ClienteAnteriorRepository` (`components/modal-creacion-pedidos/cliente-anterior.repository.ts`):

- Filtra por `Telefono` y/o `Identificacion(Opcional)` y por las tiendas del usuario (`tiendas_asignadas`).
- Un número con forma de celular se busca en los dos campos, porque muchos pedidos guardan ahí el mismo número. Una cédula se busca solo en la identificación.
- Trae máximo 20 pedidos y espera máximo 8 s.
- **Nunca lanza:** si falla o tarda, devuelve `'sin-respuesta'`, que es distinto de `null` (no hay pedidos anteriores).

---

## Historial de cambios

| Fecha | Autor | Cambio |
|---|---|---|
| 2026-12-06 | Yadilton Torres | Creación: paso 1 del rediseño del 1 a 1, con autollenado del cliente desde sus pedidos anteriores, otras direcciones, «No es este cliente», campos marcados como «actualizado» y ejemplos con «Ej:». |

---

## Observaciones

- El pedido anterior **solo se lee**. No se modifica ningún documento de `PedidosInter`.
- `Identificacion(Opcional)` hoy casi siempre viene en 0, porque el modal enviaba el teléfono o nada. Por eso la cédula solo se llena si el pedido guardó una real.
- Las reglas sin HTTP (interpretar la búsqueda, leer el pedido, traducir la ciudad) están en [cliente-anterior.ts](../core/cliente-anterior.md), con sus pruebas.
