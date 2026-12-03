# Idioma de la plataforma (es / pt-BR / en-US)

Fecha: 2026-12-02 · Historia 040 · Spec `specs/040_selector_idioma/` · Repo: Angular SitioLogiGho

!!! success "Estado: en producción"
    El selector de idioma está **encendido en producción** desde el 2026-12-02 (PR 846). Verificado en `logigho.com/app/login`: el selector aparece y al elegir English cambian los textos.

!!! info "Logi Connect, publicaciones y asistente Logi"
    Logi Connect ya está traducido en `main`. Las publicaciones del muro y el asistente Logi se traducen con la entrega descrita en [Publicaciones y asistente](publicaciones-y-asistente.md).

## Qué es

Cualquier usuario puede ver la plataforma en **español**, **portugués de Brasil** o **inglés de EE. UU.** y cambiar de idioma **sin recargar** la página.

- El español queda **idéntico** al de antes. Cada clave `es` es el texto exacto que ya existía.
- El idioma elegido se guarda en el navegador (`localStorage['lg-idioma']`).
- Si falta una traducción, se muestra el español. Nunca la clave.

## Para quién es esta documentación

Para desarrolladores de LogiGho que van a:

- agregar o cambiar un texto visible,
- migrar una pantalla nueva al sistema de idioma,
- revisar un PR que toca textos,
- apagar el selector en una emergencia.

## Dónde está en pantalla

El componente `app-selector-idioma` aparece en:

| Lugar | Archivo |
|---|---|
| Login | `src/app/components/login/login.component.html` |
| Cabecera clásica | `src/app/layout/default-layout/default-header/default-header.component.html` |
| Cabecera Aurora | `src/app/experiencias/aurora/shell/cabecera-aurora.component.html` |
| Menú móvil | `src/app/layout/menu-movil/menu-movil.component.html` |

Rutas relativas a `SitioLogiGho/` en el repo Angular SitioLogiGho.

## Recorrido

```mermaid
flowchart TD
    A[Arranque de la app] --> B["provideIdioma(environment.selectorIdiomaActivo)"]
    B --> C{Bandera encendida?}
    C -- No --> D[Idioma fijo en es]
    C -- Si --> E["Lee localStorage lg-idioma"]
    E --> F{Valor valido?}
    F -- No --> D
    F -- Si --> G[Idioma guardado]
    D --> H[Carga diccionario raiz]
    G --> H
    H --> I[Navegacion: resolver carga el scope de la ruta]
    I --> J[Pantalla pintada con Transloco]
    J --> K[Usuario elige otro idioma en el selector]
    K --> L["IdiomaService.cambiar"]
    L --> M[Guarda en localStorage y recarga raiz y scopes abiertos]
    M --> N[Cambia idioma activo y html lang]
    N --> J
    M -.evento storage.-> O[Otras pestanas se sincronizan]
```

## Mapa de esta sección

| Página | Para qué |
|---|---|
| [Arquitectura](arquitectura.md) | Cómo funciona por dentro |
| [Cómo traducir un texto](como-traducir-un-texto.md) | Guía paso a paso con código real |
| [Reglas](reglas.md) | Lo que nunca se traduce y lo que queda fuera |
| [Pruebas y verificación](pruebas-y-verificacion.md) | `npm run test:i18n` y pruebas locales |
| [Bandera y despliegue](bandera-y-despliegue.md) | `selectorIdiomaActivo` y cómo apagarlo |
| [Glosario](glosario.md) | Términos aprobados e inciertos |
| [Pendientes](pendientes.md) | Deuda y mejoras |
| [Cambios de dic 2026](../../changelog/idioma-2026-12.md) | Qué se liberó y cuándo |

## Discrepancias

Donde la ficha de dominio (`docs/architecture/dominios/frontend-idioma.md`) y el código difieren, **manda el código**.

| Tema | Ficha de dominio | Código observado (`origin/preprod`) |
|---|---|---|
| Bandera en producción | `false` en `environment.ts` | `selectorIdiomaActivo: true` desde PR 846 (`SitioLogiGho/src/environments/environment.ts`) |
| `environment.spec.ts` | "falla si prod la enciende" | La spec ya espera la bandera encendida en producción |
| Logi Connect | "solo en español" | Traducido y en `main` |
| Rama de la ficha | `feature/cambio-idioma` | Ya integrada a `preprod` (PR 838, 841) |
