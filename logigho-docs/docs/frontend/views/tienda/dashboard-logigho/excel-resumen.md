---

## Autor: Yadilton Torres

Fecha creacion: 2026-12-28  
Estado: desarrollo  
Tipo: servicio

# Servicio: ExcelResumenService

**Ubicación:** `src/app/views/tienda/dashboard-logigho/services/excel-resumen.service.ts` y `services/excel/`  
**Usado por:** [Resumen de operación](resumen-operacion.md), botón **Descargar en Excel**

---

## ¿Qué hace?

Descarga un libro de Excel con **los mismos filtros, cifras y permisos** que se ven en la pantalla. Lleva colores, gráficas que se pueden editar y fórmulas vivas: si se filtra una hoja, su total cambia. No consulta nada por su cuenta: usa lo que ya llegó a la pantalla.

El archivo se llama como lo que se está viendo, por ejemplo `Resumen de operación - Octubre 2026 - ENVIA.xlsx`, sin los signos que Windows no acepta.

---

## Hojas

| Hoja | Qué trae |
| --- | --- |
| Resumen | Las cinco cifras con su cambio, dos gráficas (entregas y devoluciones por mes, y pedidos por día según en qué van), los filtros aplicados y el destino de entrega |
| Detalle por día | Las cifras de cada día del período |
| Los 6 meses | Cada mes, que se abre en sus días con el **+** de la izquierda |
| Transportadoras | Las mismas cifras por transportadora |
| Tiendas | Las mismas cifras por tienda, con su ecosistema. Solo si hay más de una |
| Estados | Cada categoría, que se abre en los nombres que usó la transportadora |
| Trayectos | Costo promedio por trayecto. Solo con permiso para ver costos |
| Qué significa cada cifra | Qué es y cómo se calcula cada una, para quien reciba el archivo por fuera de LogiGho |

Los totales usan `SUBTOTAL`: suman solo lo que está a la vista del filtro. Las hojas van en el idioma activo.

---

## Descarga

```
Descargar en Excel
  → ¿ya llegaron los seis meses?
      no → aviso «Van N de 6 meses» y se espera
      sí → se arman las hojas → se descarga
```

| Método | Qué hace |
| --- | --- |
| `pedir()` | Pide el libro. Si faltan meses espera a que lleguen, para no entregarlo a medias |
| `cancelar()` | Deja de esperar |
| `reintentar()` | Vuelve a pedir los meses que fallaron y descarga otra vez |
| `cerrarAviso()` | Quita el aviso |

`app-aviso-excel` muestra en qué va, sin tapar la pantalla:

| Paso | Qué dice |
| --- | --- |
| Trayendo | Cuántos meses van, con **Cancelar**. A los 20 s (`ESPERA_LARGA`) explica que el servidor está lento |
| Armando | «Armando las hojas…» |
| Listo | El nombre del archivo. Se cierra solo a los 8 s (`TIEMPO_LISTO`), salvo con el mouse encima |
| Incompleto | Qué meses no llegaron, con **Traer lo que falta y descargar** |
| Error | **Intentar de nuevo** |

---

## Archivos

| Archivo de `services/excel/` | Responsabilidad |
| --- | --- |
| `hojas-resumen.ts` | Qué lleva cada hoja y en qué orden |
| `portada-excel.ts` | La hoja Resumen |
| `tabla-excel.ts` | Hoja con tabla: títulos fijos, filtros, grupos, barras y total |
| `grafica-excel.ts` | Las gráficas |
| `estilos-excel.ts` | Los estilos de las celdas |
| `libro-excel.ts` | Junta las partes en el archivo `.xlsx` |
| `xml-excel.ts` | Ayudas: celdas, rangos, fechas y nombres de hoja |

---

## Endpoints que consume

Ninguno.

---

## Historial de cambios

| Fecha | Autor | Cambio |
| --- | --- | --- |
| 2026-12-28 | Yadilton Torres | Libro con ocho hojas, gráficas editables, fórmulas vivas y aviso de avance |

---

## Observaciones

- Tests: `excel-resumen.service.spec.ts` (9 pruebas), `hojas-resumen.spec.ts` (10), `libro-excel.spec.ts` (7) y `aviso-excel.component.spec.ts` (6).
- **La librería `xlsx` del proyecto solo se usa para empacar el archivo:** su versión gratuita no guarda colores ni gráficas. Por eso las hojas se escriben en `services/excel/`.
- El código del Excel se descarga solo al pedir el libro, para no hacer más pesada la pantalla.
