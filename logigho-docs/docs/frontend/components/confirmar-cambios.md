---

## Autor: Yadilton Torres

Fecha creacion: 2026-12-10  
Estado: activo  
Tipo: componente compartido

# Componente: Confirmar cambios

**Selector:** `app-confirmar-cambios`  
**Ubicación:** `src/app/shared/components/confirmar-cambios/`  
**Pruebas:** `confirmar-cambios.component.spec.ts` (2)  
**Dónde se usa:** [Mi perfil](../views/tienda/perfil/perfil.md), [Panel comercial](../views/comercial/panel-comercial/panel-comercial.md) y otras pantallas que guardan con confirmación

---

## ¿Qué hace?

Antes de guardar muestra **qué va a cambiar** (antes → después) y pide confirmar.

---

## Uso

```html
<app-confirmar-cambios
  [titulo]="'¿Cambiar las tiendas de esta cuenta bancaria?'"
  [textoConfirmar]="'Sí, guardar'"
  [cambios]="cambios"
  (confirmar)="guardar()"
  (cancelar)="cerrar()" />
```

| Entrada / salida | Descripción |
| --- | --- |
| `titulo` | Vacío: «¿Guardar los cambios?» (traducido) |
| `textoConfirmar` | Vacío: «Sí, guardar» (traducido) |
| `cambios` | Lista de `CambioConfirmar { campo, antes, despues }` |
| `confirmar` / `cancelar` | Eventos de los botones |

**Teclado:** Enter confirma (el foco empieza en Confirmar), Esc cancela y Tab no sale de la ventana (`appModalTeclado`).

---

## Diseño

- El mismo de las demás ventanas de La Red: telón con **fondo borroso** (`lg.modal-telon`), panel con la línea cálida (`lg.modal-panel`), título (`lg.modal-titulo`) y **X** para cerrar.
- **Listas como etiquetas:** si un valor trae varios elementos separados por «, » (por ejemplo, tiendas), se muestran como etiquetas (`esLista`, `etiquetas`):

| Etiqueta | Cuándo | Cómo se ve |
| --- | --- | --- |
| `queda` | Estaba y sigue | Normal |
| `nueva` | Se agrega | Verde con «+» |
| `sale` | Se quita | Roja y tachada |

---

## Historial de cambios

| Fecha | Autor | Cambio |
| --- | --- | --- |
| 2026-12-10 | Yadilton Torres | Estilo de las demás ventanas (fondo borroso, línea cálida, X) y listas como etiquetas nueva / queda / sale |
