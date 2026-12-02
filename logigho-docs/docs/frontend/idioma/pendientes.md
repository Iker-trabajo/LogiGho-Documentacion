# Pendientes y mejoras

Estado a 2026-12-02. Fuente: ficha de dominio `frontend-idioma` y observación en `origin/preprod`.

## En curso

!!! warning "Logi Connect"
    La traducción de Logi Connect está **en curso** en la rama `feature/2026-12-02-logi-connect-idioma`. Hoy sigue en español en producción.

    Observado en `origin/preprod`: ya existe el scope `logiconnect` (`src/i18n/logiconnect/{es,pt,en}.json`), registrado en `diccionarios.ts` y cargado en la ruta `logi-connect` y en `administracion`. La rama en curso completa la migración de las pantallas. Cuando se libere, actualizar esta página y el comentario de `environment.ts`.

## Deuda técnica

| Tema | Detalle | Etiqueta |
|---|---|---|
| Textos en servicios puros | Textos armados en servicios o utilidades que se crean con `new` en las specs (por ejemplo `pedidos-aurora.fila.ts`, `despacho.rules.ts`, `novedades.rules.ts`, `etiquetaRangoFechas`) siguen en español en pt y en | mejora |
| Meses a mano | Nombres de mes y fechas escritos a mano o con `es-CO` fijo: migrar a `FormatoService` | mejora |
| Rango de fechas | `views/tienda/entregas/entregas.component.ts` anota que los meses abreviados siguen en español, pendiente de `FormatoService` | mejora |
| Funciones duplicadas | `mis-servicios.helpers.ts` duplica funciones de `core/domain` para traducir. Mantenerlas alineadas | mejora |
| `environment.spec.ts` | Espera producción apagada, pero la bandera está encendida. Ver [Bandera y despliegue](bandera-y-despliegue.md) | corregir |
| Faltas en español | Se conservaron tal cual para que `es` sea idéntico. Corregirlas es historia aparte | mejora |

## Calidad de traducción

- Los textos `pt` y `en` fueron propuestos por IA. Faltan revisión nativa de los niveles 2 y 3.
- Términos "inciertos" del [Glosario](glosario.md): guía, despacho, cobro, recaudo, novedad, planilla, pauta.
- Pendiente confirmar tuteo o "usted" y el registro de pt ("você").

## Fuera de alcance (historias aparte)

- Correos multilingües.
- Excel (cabeceras y hojas multilingües).
- PDF y textos legales.
- Asistente Logi en pt y en (hoy "solo en español").
- Menú y títulos de módulo que vienen de la BD.
- SEO / hreflang.

## Sugerencia de siguiente paso

1. Terminar y liberar Logi Connect.
2. Arreglar `environment.spec.ts`.
3. Conseguir revisor nativo pt y en.
4. Migrar servicios puros y meses a `FormatoService`.
