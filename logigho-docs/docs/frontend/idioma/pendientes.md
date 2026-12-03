# Pendientes y mejoras

Estado a 2026-12-02. Fuente: ficha de dominio `frontend-idioma` y observación en `origin/preprod`.

## Deuda técnica

| Tema | Detalle | Etiqueta |
|---|---|---|
| Textos en servicios puros | Textos armados en servicios o utilidades que se crean con `new` en las specs (por ejemplo `pedidos-aurora.fila.ts`, `despacho.rules.ts`, `novedades.rules.ts`, `etiquetaRangoFechas`) siguen en español en pt y en | mejora |
| Meses a mano | Nombres de mes y fechas escritos a mano o con `es-CO` fijo: migrar a `FormatoService` | mejora |
| Rango de fechas | `views/tienda/entregas/entregas.component.ts` anota que los meses abreviados siguen en español, pendiente de `FormatoService` | mejora |
| Funciones duplicadas | `mis-servicios.helpers.ts` duplica funciones de `core/domain` para traducir. Mantenerlas alineadas | mejora |
| Publicaciones nuevas | Salen en español hasta transcribirlas. Ver [Publicaciones y asistente](publicaciones-y-asistente.md) | operación |
| Faltas en español | Se conservaron tal cual para que `es` sea idéntico. Corregirlas es historia aparte | mejora |

## Calidad de traducción

- Los textos `pt` y `en` fueron propuestos por IA. Faltan revisión nativa de los niveles 2 y 3.
- Términos "inciertos" del [Glosario](glosario.md): guía, despacho, cobro, recaudo, novedad, planilla, pauta.
- Pendiente confirmar tuteo o "usted" y el registro de pt ("você").

## Fuera de alcance (historias aparte)

- Correos multilingües.
- Excel (cabeceras y hojas multilingües).
- PDF y textos legales.
- Menú y títulos de módulo que vienen de la BD.
- SEO / hreflang.

## Sugerencia de siguiente paso

1. Revisión nativa de pt y en.
2. Arreglar `environment.spec.ts`.
3. Conseguir revisor nativo pt y en.
4. Migrar servicios puros y meses a `FormatoService`.
