# Publicaciones del muro y asistente Logi

Fecha: 2026-12-02 · Repo: Angular SitioLogiGho · Código en `SitioLogiGho/src/app/`.

## Publicaciones del muro

El copy original no cambia en la base de datos. Las traducciones viven en el front y se aplican al pintar.

| Pieza | Dónde |
|---|---|
| Traducciones | `core/idioma/publicaciones/publicaciones.en.ts` y `publicaciones.pt.ts` |
| Cómo se reconoce una publicación | Huella del texto original (`huella.ts`) |
| Aplicación en pantalla | Pipe `textoPublicacion` (muro y vista previa de la portada) |

- Editar una publicación o crear una nueva la deja en español hasta transcribirla.
- `{enlace}` en la traducción se reemplaza por el enlace del texto original.
- Las publicaciones y módulos sin traducir se detectan a mano; la detección no es automática.

## Asistente Logi

Logi piensa en español (reglas, guías y búsqueda) y traduce solo al hablar o pintar.

| Pieza | Dónde (`components/logi-assistant/`) |
|---|---|
| Motor | `i18n/logi-texto.ts` y `logi-texto.service.ts` (pipe `logi`) |
| Diccionarios | `i18n/logi.en.ts`, `i18n/logi.pt.ts` (se descargan solo al usar el idioma) |
| Recorrido «Muéstrame cómo» | Busca los botones por su rótulo traducido |

Para una frase nueva: agregarla en los dos diccionarios. `logi-texto.spec.ts` falla si una guía o un consejo no tiene traducción.

Límites: los reportes a soporte y el texto copiado siguen en español; un error ya traducido en pantalla puede recibir la explicación genérica.

## Gesto de la bandera

Al cambiar de idioma el robot hace uno de cuatro gestos al azar con la bandera de Colombia, Brasil o Estados Unidos: la atrapa y gira, hace un rizo con estela, la saca del paquete con confeti o la usa de bastón. El rizo y el paquete salen más seguido y nunca se repite el anterior. Con «reducir movimiento» la bandera solo aparece y desaparece. Código: `logi-bandera.component.*`.
