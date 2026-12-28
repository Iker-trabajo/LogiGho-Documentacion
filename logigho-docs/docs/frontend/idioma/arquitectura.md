# Arquitectura del idioma

Todo el código vive en `SitioLogiGho/src/app/core/idioma/` (se importa desde `core/idioma`, ver `index.ts`). Los textos viven en `SitioLogiGho/src/i18n/`.

## Piezas

| Pieza | Archivo | Qué hace |
|---|---|---|
| Tipos y constantes | `idioma.tipos.ts` | `Idioma = 'es' / 'pt' / 'en'`, `LOCALE_POR_IDIOMA`, `CLAVE_IDIOMA`, `ZONA_NEGOCIO`, token `SELECTOR_IDIOMA_ACTIVO` |
| `IdiomaService` | `idioma.service.ts` | Idioma activo (signal), guarda y lee storage, sincroniza pestañas, fija `<html lang>` |
| Providers | `idioma.providers.ts` | `provideIdioma(bandera)`: Transloco, cargador, transpilador, datepicker, inicializador |
| Cargador | `diccionario.loader.ts` | Resuelve `es`, `pt`, `<scope>/<idioma>` contra el registro |
| Registro | `diccionarios.ts` | `DICCIONARIOS`: mapa con `import()` dinámico |
| Resolver | `cargar-scope.resolver.ts` | `cargarScope('tienda')` en las rutas |
| Transpilador | `transpilador-idioma.ts` | ICU solo donde hace falta |
| Formatos | `formato.service.ts` | Número, moneda, fecha, mes |
| Etiquetas | `etiqueta.pipe.ts` | Valor de contrato a clave de traducción |
| Avisos | `ventana.ts` | Traduce los textos de `Swal.fire` |
| Calendario | `datepicker-idioma.ts` | Meses y días de ng-bootstrap por idioma |
| Selector | `shared/components/selector-idioma/selector-idioma.component.ts` | Botón con bandera y menú accesible |

Librerías: `@jsverse/transloco` y `@jsverse/transloco-messageformat`, ambas `8.4.0` (`package.json`).

## Idiomas y locales

| Código | Locale `Intl` | Nombre visible | Bandera |
|---|---|---|---|
| `es` | `es-CO` | Español | Colombia |
| `pt` | `pt-BR` | Português | Brasil |
| `en` | `en-US` | English | EE. UU. |

Las banderas son SVG propios dentro del componente. Los emoji de bandera no se ven en Windows.

## Arranque

`app.config.ts` llama `...provideIdioma(environment.selectorIdiomaActivo)`.

`provideIdioma` registra:

1. El token `SELECTOR_IDIOMA_ACTIVO` con el valor de la bandera.
2. `provideTransloco` con `availableLangs`, `defaultLang: 'es'`, `fallbackLang: 'es'`, `reRenderOnLangChange: true` y el cargador `DiccionarioLoader`.
3. `provideTranslocoMessageformat()` y luego `provideTranslocoTranspiler(TranspiladorIdioma)`.
4. `NgbDatepickerI18n` con `DatepickerIdioma`.
5. `provideAppInitializer(() => inject(IdiomaService).iniciar())`.

!!! note "Transloco siempre está activo"
    Las plantillas usan `| transloco` en todos los entornos. La bandera no quita Transloco. Solo decide si el usuario puede salir del español.

### `IdiomaService.iniciar()`

1. Con la bandera encendida, lee `localStorage['lg-idioma']` (dentro de `try/catch`). Si no hay valor o no es válido, usa `es`.
2. Con la bandera apagada, usa `es` y **no lee el storage**.
3. Carga el diccionario raíz y los scopes ya abiertos.
4. Fija el idioma activo y `document.documentElement.lang`.

El arranque espera el diccionario raíz. Así el primer pintado no muestra claves.

## Diccionarios y cargador por `import()`

`diccionarios.ts` es un registro explícito. Cada diccionario se importa con `import()` dinámico y sale como **chunk propio con hash**. No hay peticiones HTTP de JSON. No depende del rewrite del hosting ni del caché del service worker.

```ts
tienda: {
  es: unir(() => import('../../../i18n/tienda/a.es.json'), () => import('../../../i18n/tienda/b.es.json'), () => import('../../../i18n/tienda/c.es.json')),
  pt: unir(() => import('../../../i18n/tienda/a.pt.json'), () => import('../../../i18n/tienda/b.pt.json'), () => import('../../../i18n/tienda/c.pt.json')),
  en: unir(() => import('../../../i18n/tienda/a.en.json'), () => import('../../../i18n/tienda/b.en.json'), () => import('../../../i18n/tienda/c.en.json')),
},
```

- La clave `''` es el diccionario raíz (`src/i18n/{es,pt,en}.json`).
- `unir(...)` junta las partes (`a`, `b`, `c`) de un scope grande en un solo diccionario.
- Si una ruta no existe en el registro, el cargador devuelve `{}` y se cae al español.

### Estructura de `src/i18n/`

- Raíz: `es.json`, `pt.json`, `en.json` con claves como `comun`, `layout`, `aurora`, `publico`, `compartido`, `selectorIdioma`.
- Un scope por área: `tienda`, `logistica`, `componentes`, `administracion`, `controller`, `ceo`, `inversionista`, `tarjetas`, `directorops`, `dropshipping`, `analytics`, `comercial`, `logiconnect`, `muro`, `exportdata`, `integracion`, `usuario`.
- `tienda`, `logistica`, `componentes` y `administracion` van por partes (`a.es.json`, `b.es.json`, ...).
- `es-pruebas.ts` junta todos los `es` para las pruebas.
- `glosario-prohibido.json` lista términos vetados por idioma.

## Scopes y resolver

Cada área de `app.routes.ts` carga su scope **antes** de activar la ruta:

```ts
// SitioLogiGho/src/app/app.routes.ts
resolve: { i18n: cargarScope('tienda'), i18nCeo: cargarScope('ceo') }
```

Esto sirve para que `translate()` síncrono (los avisos Swal) nunca devuelva la clave.

- La ruta del shell carga `componentes` (textos de componentes compartidos).
- Una ruta puede cargar varios scopes con varios resolvers (`administracion` carga también `logiconnect` y `tienda`).
- `IdiomaService.cargarScope` apunta el scope en un `Set`. Al cambiar de idioma se recargan raíz y scopes abiertos **antes** de repintar.

## Transpilador ICU

`TranspiladorIdioma` extiende el de messageformat, pero solo lo usa si el texto tiene `plural`, `select` o `selectordinal` (expresión regular `ICU`). El resto usa el transpilador normal con `{{param}}`.

Por qué: un parámetro con llaves (un mensaje del backend con JSON, por ejemplo) no debe romper la traducción.

Dos sintaxis, según el caso:

| Caso | Sintaxis de variable |
|---|---|
| Texto normal | `{{cantidad}}` |
| Texto con plural o select ICU | `{cantidad}` (llave simple) |

Ejemplo real (`administracion/b.es.json`):

```json
"sobrescribiran": "Se sobrescribirán {cantidad, plural, one {# periodo} other {# periodos}} con ajuste propio:"
```

## Fallback a español

La configuración usa `missingHandler: { useFallbackTranslation: true, logMissingKey: isDevMode(), allowEmpty: false }`.

- Si falta una clave en `pt` o `en`, se muestra el texto en español.
- En desarrollo se registra la clave faltante en consola.
- Un valor vacío no se acepta.

## Cambio de idioma y sincronización entre pestañas

`IdiomaService.cambiar(idioma)`:

1. Si la bandera está apagada o el valor no es válido, no hace nada.
2. Guarda en `localStorage['lg-idioma']` (con `try/catch`; si el storage falla, vale solo para la sesión).
3. `aplicar()` carga raíz y scopes abiertos en el idioma nuevo, fija el idioma activo y `<html lang>`.

Las plantillas se repintan en caliente (`reRenderOnLangChange: true`).

Con la bandera encendida, el servicio escucha el evento `storage` de la ventana. Si otra pestaña cambia `lg-idioma` a un valor válido, esta pestaña aplica el mismo idioma.

`sugerido()` devuelve el idioma del navegador. Solo sugiere: nunca se aplica solo ni pisa la elección guardada.

## Formatos

`FormatoService` (y las funciones `formatearNumero`, `formatearMoneda`, `formatearFecha`, `fechaNegocio`, `nombreMes`) usan el locale del idioma activo.

- No hay `LOCALE_ID` ni `registerLocaleData` global.
- Moneda: siempre COP. En `es` sale como antes (`formatearPesos`). En `pt` y `en` sale `COP` más el número con los separadores del idioma (`Intl.NumberFormat`).
- Fechas: zona `America/Bogota` (`ZONA_NEGOCIO`). El día calendario no cambia con el idioma.
- `fechaNegocio` devuelve `AAAA-MM-DD` igual en los tres idiomas.

Ver [Reglas](reglas.md).
