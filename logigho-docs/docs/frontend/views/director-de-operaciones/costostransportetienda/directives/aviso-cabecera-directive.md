## Autor: Yadilton Torres

Fecha creacion: 2026-12-14

Estado: desarrollo

## Directiva: AvisoCabeceraDirective

**Selector:** `[appAvisoCabecera]`
**Ubicación:** `directives/aviso-cabecera.directive.ts`
**Tests:** `aviso-cabecera.directive.spec.ts`

---

## ¿Qué hace?

Muestra el aviso (`.tip`) que está dentro de una cabecera de la tabla de [Cobertura](../components/cobertura-costos.md) al pasar el mouse o llegar con el teclado. La usan **Categoría** y las transportadoras.

El aviso se pinta en la capa superior del navegador (`popover`), por encima de la página y **sin ocupar espacio**. Dentro de la tabla, con una o dos filas, la estiraba: salía la barra de desplazamiento, la cabecera se corría, el aviso se cerraba y todo volvía a empezar.

---

## Uso

```html
<th class="col-cat th-tr" tabindex="0" appAvisoCabecera>
  Categoría <span class="th-tr__i" aria-hidden="true">ⓘ</span>
  <div class="tip" role="tooltip">…</div>
</th>
```

El diseño del aviso (`.tip`) está en `cobertura-costos.scss`; la directiva solo lo muestra y lo ubica.

---

## Dónde sale

1. Debajo de la cabecera, centrado.
2. Si no cabe, encima.
3. Si tampoco cabe, a un lado, sin tapar la cabecera.

Nunca se sale de la pantalla: si hace falta se corre, y la flecha sigue apuntando al centro de la cabecera (`--tip-flecha`).

| Se cierra con | Nota |
|---|---|
| Quitar el mouse o el foco | |
| Esc | |
| Desplazar o cambiar el tamaño de la página | La cabecera cambia de sitio |

Al filtrar con un clic las columnas cambian de lugar: el aviso se vuelve a ubicar.

---

## Pruebas

4 casos en `aviso-cabecera.directive.spec.ts`: sale debajo en la capa superior, no cambia el alto de la página, si no cabe debajo sale encima, y se oculta al salir, con Esc y al desplazar.
