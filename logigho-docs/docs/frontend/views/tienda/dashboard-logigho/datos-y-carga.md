---

## Autor: Yadilton Torres

Fecha creacion: 2026-12-28  
Estado: desarrollo  
Tipo: repositorio y servicios

# Datos y carga del Resumen de operación

**Ubicación:** `src/app/views/tienda/dashboard-logigho/repository/` y `services/`  
**Usado por:** [Resumen de operación](resumen-operacion.md)

---

## ¿Qué hace?

Trae los pedidos ya sumados por el servidor, un mes a la vez, y guarda en memoria lo que llegó para no repetir consultas.

| Pieza | Scope | Responsabilidad |
| --- | --- | --- |
| `resumen-operacion.pipeline.ts` | Funciones puras | Arma las agregaciones de Mongo |
| `ResumenOperacionRepository` | `providedIn: 'root'` | Único punto que habla con el servidor. Solo lee |
| `ResumenOperacionService` | La pantalla | Decide qué mes se pide y en qué orden |
| `ResumenGuardadoService` | `providedIn: 'root'` | Memoria de la sesión |

---

## Consulta

`consultarConPipeline` envía la agregación a `PedidosInter`. Cómo se arma (`pipelineResumen`):

1. **Fecha y tiendas:** `FechaCarga` dentro del rango y las tiendas del usuario con `filtroTiendas`, la misma de [Clientes de la tienda](../../../core/clientes-tienda.md#consultas).
2. **Límite por `_id`:** `FechaCarga` no tiene índice y `_id` sí. Se busca desde los pedidos guardados 7 días antes del rango (`MARGEN_DIAS`), para que el servidor no recorra toda la colección. No lleva tope final, porque hay pedidos que se guardan después de su fecha.
3. **Solo los campos necesarios.** Los tres costos se piden solo si `puedeVerCostos()`.
4. **Agrupar** por día, tienda, transportadora, estado, trayecto y tipo de entrega, con la cantidad de pedidos, las ventas, el costo y las guías con costo.

Los nombres se agrupan como están guardados y el navegador los unifica con las [Reglas de cálculo](reglas-de-calculo.md): convertirlos pedido por pedido en el servidor es lo que más demora. Los montos que Mongo no puede leer como número viajan en la clave del grupo (`ventasTexto` y `costoTexto`) y se leen en el navegador, para que ninguno se pierda.

| Función | Qué devuelve |
| --- | --- |
| `pipelineResumen(tiendas, rango, conCostos)` | Los pedidos agrupados |
| `pipelineConteo(tiendas, rango)` | Cuántos pedidos hay en el rango |
| `pipelineTiendas(tiendas)` | `Id`, `NombreTienda` y `Ecosistema` de las tiendas del usuario |
| `idDelDia(fecha, dias)` / `guardadosDesde(fecha)` | El primer `_id` posible de un día y el límite de la búsqueda |

---

## Repositorio

| Método | Qué hace |
| --- | --- |
| `tiendasDelUsuario()` | Las tiendas de `sessionStorage.tiendas_asignadas` |
| `pedidosDelMes(mes)` | Los pedidos de un mes, con sus dos quincenas a la vez. Sin tiendas devuelve vacío y no consulta (RN-01) |
| `tiendas()` | Las tiendas por su `Id` (RN-13) |

**Comprobación de que llegó todo:** con cada quincena se pide también el conteo. Si llegan menos pedidos de los que hay, se consulta otra vez; si siguen faltando, falla con `ResumenIncompletoError`. Es mejor un error que una cifra equivocada.

**Consulta pesada:** si una quincena falla por tiempo, por tamaño (413), por error del servidor (500 o más) o por venir incompleta, se parte en dos **una sola vez** (`MAX_PARTICIONES`) y las mitades van una después de la otra.

---

## Orden de carga (RN-14)

```
Abrir la pantalla
  → lo guardado en la sesión se muestra de una vez, con su hora
  → tiendas y ecosistemas
  → mes elegido → mes anterior → los demás del gráfico, de a uno
```

- El gráfico usa **6 meses** (`MESES_GRAFICO`): los últimos seis o, si el elegido es más viejo, los seis que terminan en él.
- Al cambiar de mes se espera 300 ms (`ESPERA_CAMBIO`): si se pasan varios seguidos, solo se pide el último. La fila anterior se abandona.
- **Un mes que falla** no frena a los demás ni se repite solo: queda **Intentar de nuevo**.
- **Recargar** vuelve a traer solo el mes elegido y mientras tanto conserva lo que se veía.
- Al salir de la pantalla no se piden más meses.

---

## Memoria de la sesión

| Constante | Valor | Para qué |
| --- | --- | --- |
| `VIGENCIA` | 10 min | Pasado ese tiempo lo guardado se muestra y se actualiza por detrás |
| `MAX_MESES_GUARDADOS` | 8 | Al pasarse sale el que lleva más tiempo |

- Vive solo en memoria: no se escribe en `localStorage` ni en `sessionStorage`, y se pierde al recargar el navegador.
- Se borra si cambia el usuario, sus tiendas o su permiso para ver costos. Lo que pidió una persona no se guarda si al llegar ya entró otra.
- **Los filtros** pasan de una experiencia a otra una sola vez. Al volver desde otra pantalla empiezan vacíos.

---

## Historial de cambios

| Fecha | Autor | Cambio |
| --- | --- | --- |
| 2026-12-28 | Yadilton Torres | Consulta agrupada en el servidor, carga de a un mes y memoria de la sesión |

---

## Observaciones

- Tests: `resumen-operacion.repository.spec.ts` (17 pruebas), `resumen-operacion.service.spec.ts` (12) y `resumen-guardado.service.spec.ts` (5).
- Producción corre sobre **Amazon DocumentDB**: solo se usan etapas y operadores que tiene. Ver la lista en [Clientes de la tienda](../../../core/clientes-tienda.md#consultas).
- **Índice de `PedidosInter`:** conviene tener uno por `Tienda` + `FechaCarga`. Mientras no exista, el límite por `_id` es necesario.
