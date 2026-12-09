---

## Autor: Santiago Vargas
Fecha creacion: 2026-12-08
Estado: desarrollo

# Componente: SelectorEcosistemasComponent

**Selector:** `app-selector-ecosistemas`
**Ubicación:** `src/app/views/tienda/pauta/components/selector-ecosistemas`
**Lo usa:** [`PautaComponent`](../pauta.md)

---

## ¿Qué hace?

Desplegable con **casillas** para marcar **varios ecosistemas** a la vez en Pauta. Se ve igual que `app-lista-opciones` porque usa su mismo SCSS (`styleUrls`), pero es un componente aparte: **no modifica** `app-lista-opciones`, que es compartido y solo permite elegir uno.

> Pendiente con Iker: si se aprueba, este comportamiento puede pasar a `app-lista-opciones` como una opción `[multiple]` para que otras pantallas lo usen.

---

## Entradas y salidas

| Nombre | Tipo | Descripción |
|---|---|---|
| `opciones` | `OpcionLista[]` | Ecosistemas que se pueden marcar (sin la opción «Todos»); solo `valor` y `etiqueta`, sin cantidades. |
| `valores` | `string[]` | Marcados. Vacío = todos. |
| `etiqueta` / `icono` | `string` | Igual que en `app-lista-opciones`. |
| `textoTodos` | `string` | Texto del botón sin nada marcado («Todos los ecosistemas»). |
| `textoVarios` | `(n) => string` | Texto con más de 2 marcados («3 ecosistemas»). |
| `(valoresChange)` | `string[]` | Nueva lista marcada, en el orden de las opciones. |

---

## Comportamiento

- El botón muestra «Todos los ecosistemas», los nombres si son 1 o 2 («BTK, COMERCIAL») o «N ecosistemas».
- Marcar no cierra el menú, para poder elegir varios seguidos. Se cierra al hacer clic afuera, con `Esc` o al abrir otro desplegable.
- **Quitar todos** vacía la selección (vuelve a mostrar todos los ecosistemas). **Marcar todos** / **Marcar resultados** agrega lo que se ve (con la búsqueda, solo los resultados).
- Buscador desde 9 opciones. Teclado: `Enter` o `Espacio` marcan; en celular se ve como hoja inferior (mismo SCSS).

---

## Pruebas

`selector-ecosistemas.component.spec.ts`: texto del botón, marcar/desmarcar en orden, «Quitar todos» y «Marcar resultados», y que no se cierre al marcar.

---

## Historial de cambios

| Fecha | Autor | Cambio |
|---|---|---|
| 2026-12-08 | Santiago Vargas | Creación (HU fix-pautas). |
