# Cómo traducir un texto

Guía paso a paso. Rutas relativas a `SitioLogiGho/`.

!!! info "Antes de empezar"
    Lee las [Reglas](reglas.md). La más importante: **el valor que se compara, envía o guarda nunca se traduce**. Solo se traduce lo que el usuario lee.

## 1. Agregar la clave en los tres idiomas

Cada texto va en `es`, `pt` y `en`, con la **misma clave**. Los tres archivos viven juntos en `src/i18n/<scope>/`.

Ejemplo real (scope `componentes`, parte `b`):

=== "es (`b.es.json`)"

    ```json
    "formatoTitulo": "Formato no permitido",
    "formatoTexto": "Solo se permiten imágenes en formato JPG, PNG o WEBP."
    ```

=== "pt (`b.pt.json`)"

    ```json
    "formatoTitulo": "Formato não permitido",
    "formatoTexto": "Somente imagens nos formatos JPG, PNG ou WEBP são permitidas."
    ```

=== "en (`b.en.json`)"

    ```json
    "formatoTitulo": "Format not allowed",
    "formatoTexto": "Only JPG, PNG or WEBP images are allowed."
    ```

Reglas para la clave:

- Anidada y en `camelCase`: `componentes.creacionProductos.formatoTitulo`. El primer segmento es el scope.
- El nombre del scope va en minúsculas, sin guiones.
- El texto `es` es **exactamente** el que había (con sus faltas, si las tenía).
- Usa los términos del [Glosario](glosario.md).
- No dejes valores vacíos.

Parámetros: `{{nombre}}` igual en los tres idiomas. Plurales: ICU con llave simple (ver [Arquitectura](arquitectura.md#transpilador-icu)).

## 2. Usar el texto en una plantilla

Importa `TranslocoPipe` en el componente y usa el pipe `transloco`.

```ts
// menu-acciones.component.ts
import { TranslocoPipe } from '@jsverse/transloco';

@Component({ imports: [CommonModule, TranslocoPipe], /* ... */ })
```

```html
<!-- menu-acciones.component.html -->
<button [title]="'componentes.menuAcciones.masAcciones' | transloco">
```

```html
<!-- login.component.html -->
<span>{{ 'publico.login.sinCuenta' | transloco }}</span>
```

Con parámetros: `{{ 'tienda.guardado.titulo' | transloco: { guia: numero } }}`.

## 3. Usar el texto en TypeScript

Inyecta `TranslocoService` y llama `translate()`:

```ts
// actualizacion-campos.component.ts
{ titulo: this.transloco.translate('componentes.actualizacionCampos.grupoTienda'), campos: ... }
```

`translate()` es síncrono. Solo funciona si el diccionario ya está cargado. Por eso cada ruta carga su scope con un resolver (paso 5).

## 4. Textos de Swal con `ventana()`

`ventana()` (`core/idioma/ventana.ts`) traduce solo los campos de texto de un `Swal.fire`: `title`, `text`, `html`, `confirmButtonText`, `cancelButtonText`, `denyButtonText`, `inputPlaceholder`. Lo demás queda igual.

```ts
// creacion-productos.component.ts
Swal.fire(ventana(this.transloco, {
  icon: 'error',
  title: 'componentes.creacionProductos.formatoTitulo',
  text: 'componentes.creacionProductos.formatoTexto',
}));
```

Con parámetros (tercer argumento):

```ts
Swal.fire(ventana(this.transloco, { icon: 'success', title: 'tienda.guardado.titulo' }, { guia }));
```

!!! warning "Solo traduce valores que son clave"
    Si pasas un texto que ya viene del backend, `ventana()` lo intentaría traducir como clave. Un texto que no está en el diccionario se muestra tal cual, pero no lo pases por `ventana()` si no es una clave tuya.

## 5. Un scope nuevo

Solo si el área no tiene diccionario. Antes de crearlo, mira si no cabe en uno existente.

1. Crea `src/i18n/<scope>/es.json`, `pt.json`, `en.json` (o por partes: `a.es.json`, `a.pt.json`, ...). Nombre en minúsculas y sin guiones.
2. Registra el scope en `src/app/core/idioma/diccionarios.ts`:

    ```ts
    muro: {
      es: () => import('../../../i18n/muro/es.json'),
      pt: () => import('../../../i18n/muro/pt.json'),
      en: () => import('../../../i18n/muro/en.json'),
    },
    ```

3. Agrega su `es` en `src/i18n/es-pruebas.ts`, con la clave `<scope>/es`:

    ```ts
    import muroEs from './muro/es.json';
    // ...
    'muro/es': muroEs,
    ```

4. Carga el scope en la ruta (`src/app/app.routes.ts`):

    ```ts
    {
      path: 'tienda',
      loadChildren: () => import('./views/tienda/routes').then((m) => m.routes),
      resolve: { i18n: cargarScope('tienda') }
    }
    ```

5. Corre `npm run test:i18n`. Si falta el registro o el `es` de pruebas, falla (regla P5).

Si un scope crece, divídelo en partes (`a`, `b`, `c`) y únelas con `unir(...)` en el registro. Ninguna clave de primer nivel puede repetirse entre partes (regla P8).

## 6. Valores de contrato: etiqueta

Cuando el texto que se muestra viene de un valor de contrato (estado, rol, tipo), usa el pipe `etiqueta` con un mapa valor a clave y luego `transloco`:

```ts
// etiquetas-aurora.ts
export const ETIQUETAS_AURORA: MapaEtiquetas = {
  Dashboard: 'aurora.riel.dashboard',
  Inicio: 'aurora.riel.inicio',
};
```

```html
<h2>{{ g.nombre | etiqueta: etiquetas | transloco }}</h2>
```

El valor `g.nombre` sigue siendo el de siempre para comparar. Solo cambia lo que se pinta. Si el valor no está en el mapa, sale crudo.

## 7. Formatos

No formatees a mano. Inyecta `FormatoService`:

```ts
private readonly formato = inject(FormatoService);

this.formato.moneda(300000);          // es: "$ 300.000"  pt y en: "COP " + número del idioma
this.formato.fecha(valor, true);      // con hora, en Bogotá
this.formato.mes(12);                 // nombre del mes en el idioma activo
this.formato.fechaNegocio(valor);     // "AAAA-MM-DD", igual en los tres idiomas
```

## 8. Verifica

1. `npm run test:i18n` (ver [Pruebas y verificación](pruebas-y-verificacion.md)).
2. `ng serve --configuration preprod`, cambia a pt y en, y revisa la pantalla.
3. Revisa que en `es` todo se vea igual que antes.

## Lista rápida

- [ ] Clave en `es`, `pt` y `en` con los mismos parámetros.
- [ ] `es` idéntico al texto anterior.
- [ ] Ningún valor de contrato traducido.
- [ ] Scope cargado por resolver en la ruta.
- [ ] Scope nuevo: registro en `diccionarios.ts` y `es-pruebas.ts`.
- [ ] `npm run test:i18n` en verde.
