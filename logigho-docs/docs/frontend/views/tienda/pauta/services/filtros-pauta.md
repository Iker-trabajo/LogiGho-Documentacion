---

## Autor: Santiago Vargas
Fecha creacion: 2026-12-07
Estado: desarrollo

# Reglas: filtros y orden de Pauta (`filtros-pauta.ts`)

**Ubicación:** `src/app/views/tienda/pauta/services/filtros-pauta.ts`
**Tipo:** funciones puras (no llaman al backend ni tocan la vista). Las usa [`PautaComponent`](../pauta.md).

---

## ¿Qué hace?

Reúne las reglas de la tabla de Pauta para que se puedan probar solas: ecosistema de cada tienda, filtros combinados, orden por columna y lectura segura de lo guardado en `sessionStorage`.

---

## Reglas

| # | Regla |
|---|---|
| R1 | Todos los filtros se **suman**: texto Y fechas Y ecosistema Y plataforma. Dentro de Ecosistema y de Plataforma se pueden marcar **varios**: trae los de **cualquiera** de ellos (BTK **o** COMERCIAL; Meta **o** TikTok). Ninguno marcado = todos. |
| R2 | Si `Desde` queda después de `Hasta`, se borra `Hasta` (no se filtra con un rango imposible). |
| R3 | Con una fila en edición no se filtra, ordena, pagina, descarga ni importa, y no se puede editar otra fila. |
| R4 | Primero se filtra, después se ordena y al final se pagina. Cambiar filtro u orden vuelve a la página 1. |
| R5 | Totales, contador y Excel usan exactamente lo filtrado y en el orden que se ve. |
| R6 | `Limpiar` quita todos los filtros; el orden se queda. |
| R7 | Filtros y orden se recuerdan en la pestaña (`sessionStorage`). Lo inválido vuelve al valor por defecto y los ecosistemas marcados que ya no existen se quitan (si no queda ninguno, es «Todos»). |
| R8 | Si falla la consulta a `Tienda`, la tabla carga igual, el filtro de ecosistema se apaga y la columna muestra `—`. |
| R9 | Ecosistema vacío, `N/A` o `No definido` = «Sin ecosistema». Se compara sin espacios de sobra y en mayúsculas. Si una tienda tiene varios documentos con ecosistemas distintos, gana el que más se repite; si empatan, el primero A-Z. |
| R10 | Plataforma(s) marcada(s) = monto **válido** mayor a 0 en alguna de ellas (vacío o mal guardado no cuenta). Lo que no tiene valor va **al final en los dos sentidos**. Empates: fecha más reciente, tienda A-Z, `_id`. |

Orden al tocar un encabezado:

| Columna | 1.er clic | 2.º clic | 3.er clic |
|---|---|---|---|
| Tienda, ID | A-Z / menor a mayor (▲) | Z-A (▼) | Fecha más reciente |
| Fecha | Más antigua primero (▲) | — | Fecha más reciente |
| Meta, TikTok, Google, Otros | Mayor a menor (▼) | Menor a mayor (▲) | Fecha más reciente |

---

## Funciones

| Función | Qué hace |
|---|---|
| `normalizarEcosistema(valor)` | Mayúsculas, sin espacios de sobra; rellenos (`N/A`, `No definido`…) → `''`. |
| `mapaEcosistemas(tiendas)` | `Idtienda → ecosistema` con los documentos de `Tienda` (regla R9). Devuelve también los Id con ecosistemas distintos (`conflictos`). |
| `montoNumerico(valor)` | Número si es entero ≥ 0 bien guardado; si no, `null`. |
| `corregirRango(desde, hasta)` | Regla R2. |
| `filtrarPauta(registros, filtros)` | Regla R1. El texto busca en fecha, ID, tienda, ecosistema y montos. |
| `ordenarPauta(registros, orden)` | Copia ordenada (regla R10); no toca la lista original. |
| `siguienteOrden(actual, columna)` / `sentidoInicial(columna)` | Ciclo de clics del encabezado. |
| `leerEstadoVista(crudo)` | Lee `{ filtros, orden }` de `sessionStorage` validando cada campo (regla R7). Acepta también el formato anterior con un solo `ecosistema`. |

**Constantes:** `ORDEN_INICIAL` (`Fecha` desc), `FILTROS_VACIOS` / `filtrosVacios()`, `SIN_ECOSISTEMA` (`'__sin__'`), `PLATAFORMAS_PAUTA`. En `FiltrosPauta`, `ecosistemas` y `plataformas` son listas. El estado guardado con el formato viejo (`plataforma` suelta) se sigue leyendo.

---

## Pruebas

`filtros-pauta.spec.ts` cubre cada regla; `pauta.component.spec.ts` cubre la vista (una sola consulta a `Tienda` con `campos=Id,Ecosistema`, filtros combinados con totales, ciclo de orden, bloqueo con fila en edición, que al guardar no se mande `Ecosistema`, cancelar con la fila filtrada, falla de `Tienda` y vista recordada).

---

## Historial de cambios

| Fecha | Autor | Cambio |
|---|---|---|
| 2026-12-07 | Santiago Vargas | Creación (HU fix-pautas: «ordenar por fecha y pauta»). |
| 2026-12-08 | Santiago Vargas | Varios ecosistemas a la vez (`ecosistemas: string[]`). |
