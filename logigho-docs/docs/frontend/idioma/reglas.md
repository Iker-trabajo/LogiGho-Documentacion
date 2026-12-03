# Reglas del idioma

Fuentes: spec 040 (`specs/040_selector_idioma/spec.md`) y el código de `core/idioma/`.

## 1. Los valores de contrato nunca se traducen

!!! danger "Regla principal"
    Lo que se compara, envía, guarda o recibe del backend **no cambia con el idioma**. Solo cambia el texto que el usuario lee.

No se traducen:

- roles, estados y enumerados de cobro,
- `shippingType` y comodines,
- el `value` de un `<option>`,
- cabeceras, hojas y nombres de archivos Excel y PDF,
- claves de storage,
- textos que devuelve el backend.

### Separación valor / etiqueta

Mal: comparar contra el texto mostrado.

```ts
if (estado === this.transloco.translate('tienda.estado.activo')) { /* ... */ }
```

Bien: comparar contra el valor y traducir solo al pintar.

```html
<option [value]="e.valor">{{ (e.valor | etiqueta: ETIQUETAS_ESTADO) | transloco }}</option>
```

El pipe `etiqueta` (`core/idioma/etiqueta.pipe.ts`) convierte un valor en clave. Si el valor no está en el mapa, devuelve el valor crudo (nunca vacío ni `undefined`). Los nombres de módulos que vienen de la base de datos se muestran tal cual.

## 2. El español queda idéntico

- Cada clave `es` es el texto exacto de antes, incluidas sus faltas de ortografía.
- Las faltas se anotan en el backlog como **mejora**. No se corrigen dentro de este cambio.
- Si un componente se ve distinto en `es`, es un error.

## 3. Formatos con `FormatoService`

- Sin `LOCALE_ID` y sin `registerLocaleData` global. Los pipes de Angular existentes siguen como estaban.
- Número, moneda, fecha y mes pasan por `FormatoService` (`core/idioma/formato.service.ts`).
- La moneda es siempre COP. En `es` sale como hoy (`formatearPesos`). En `pt` y `en` sale con el prefijo `COP` para que el `$` no se confunda con dólares o reales.
- Las fechas usan la zona `America/Bogota`. El día de negocio no cambia con el idioma.
- `fechaNegocio` (`AAAA-MM-DD`) es un formato técnico y es igual en los tres idiomas.
- `FormatoService` es solo de presentación. Lo que se envía al backend no pasa por ahí.

## 3.1 Glosario y ortografía

- Portugués: pt-BR. Está prohibido el portugués de Portugal (`ecrã`, `utilizador`, `telemóvel`, `registo`, `ficheiro`...).
- Inglés: en-US. Está prohibida la ortografía británica (`colour`, `cancelled`, `organisation`...).
- `npm run test:i18n` lo revisa con `src/i18n/glosario-prohibido.json` (regla P6).
- Registro: pt usa "você" (ver [Glosario](glosario.md)).

## 4. Lo que queda fuera

Sigue en español en `pt` y `en`:

| Pieza | Nota |
|---|---|
| Correos | Historia aparte |
| Excel (cabeceras, hojas) | Es contrato. Historia aparte |
| PDF | Historia aparte |
| Textos legales | Sin traducir |
| Asistente Logi | Se traduce al hablar y al pintar. Ver [Publicaciones y asistente](publicaciones-y-asistente.md) |
| Menú y títulos de módulo que vienen de la BD | Se muestran tal cual |
| Mensajes del backend | No se traducen en el front |
| SEO / hreflang | Fuera de alcance |
| Logi Connect | En curso en una rama aparte. Ver [Pendientes](pendientes.md) |

## 5. El selector solo decide, no filtra

- La bandera `selectorIdiomaActivo` apagada deja la plataforma fija en español.
- El idioma del navegador solo se **sugiere** (`IdiomaService.sugerido()`). Nunca se aplica solo ni pisa la elección guardada.
- Si falta una traducción, se ve el español. No se muestra la clave.
