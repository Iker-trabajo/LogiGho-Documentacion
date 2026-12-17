---

## Autor: Yadilton Torres

Fecha creacion: 2026-12-14  
Estado: desarrollo  
Tipo: utilidad compartida

# Utilidad: Categoría de costos de una tienda

**Ubicación:** `src/app/shared/utils/categoria-tienda.ts`  
**Pruebas:** `categoria-tienda.spec.ts` (4)  
**Colecciones:** `Tienda` y `CategoriasCostosTransporte`  
**Dónde se usa:** [Panel comercial](../views/comercial/panel-comercial/panel-comercial.md#estado-y-categoria-de-costos-de-la-tienda) (la pone) y [Costos Transporte Tienda](../views/director-de-operaciones/costostransportetienda/components/categorias-costos.md) (la aprueba y copia los fletes)

---

## ¿Qué hace?

Deja en un solo lugar cómo se lee y se guarda la categoría de costos de una tienda, para que Comercial y Operaciones entiendan lo mismo.

---

## Campos en `Tienda`

| Campo | Valor |
| --- | --- |
| `IdCategoriaCostos` | Id enumerado de la categoría (`"1"`, `"2"`…), no el `_id`. Sin el campo o vacío = sin categoría |
| `ValidacionCategoria` | `false`: la puso Comercial y falta aprobarla. `true`: aprobada por Operaciones |

- Los dos se guardan **siempre juntos**, para que no quede la aprobación de otra categoría.
- Si la tienda tiene categoría pero no el campo de validación, cuenta como **por aprobar**: nunca se da por aprobada una que nadie aprobó.

---

## Colección `CategoriasCostosTransporte`

Un documento por categoría:

```json
{
  "IdCategoriaCostos": "1",
  "Categoria": "A",
  "Estado": "ACTIVO",
  "FechaCreacion": "2026-12-12T15:30:00.000Z",
  "FechaActualizacion": "2026-12-12T15:30:00.000Z",
  "Costos": [
    {
      "IdTransportadora": "10002",
      "Transportadora": "Envia",
      "EstadoGuia": "ENTREGA",
      "FleteUrbano": 8020,
      "FleteRegional": 11200,
      "FleteNacional": 14700,
      "FleteReexpedido": 36750,
      "FleteNacionalMetropolitano": 14700,
      "FleteNacionalMunicipal": 14700,
      "PorcentajeKiloAdicional": 35,
      "PorcentajeRecaudo": 4,
      "PorcentajeSeguro": 2.5
    }
  ]
}
```

- `IdCategoriaCostos` es el mayor + 1 y **no cambia** al editar.
- `Costos` lleva un bloque por transportadora y tipo de guía, con los 9 valores en números.
- Las fechas van en hora universal (UTC) y en pantalla se muestran en hora de Colombia.

---

## Funciones

| Función | Para qué |
| --- | --- |
| `leerCategoriaDeTienda(tienda)` | `{ idCategoria, validada }` de una tienda |
| `camposCategoriaTienda(idCategoria, validada)` | Los dos campos para guardar. Sin categoría nunca queda aprobada |
| `leerNombresCategorias(docs)` | Id, nombre y estado, ordenadas. Es lo que ve Comercial: **nunca lleva fletes** |

---

## Quién escribe qué

| Acción | Dónde | `ValidacionCategoria` | Fletes |
| --- | --- | --- | --- |
| Comercial pone o cambia la categoría | Panel comercial | `false` | No cambian |
| Operaciones asigna o aprueba | Costos Transporte Tienda | `true` | Se copian de la categoría |
| Quitar la categoría | Operaciones; Comercial solo si no estaba aprobada | `false` | No cambian |

---

## Historial de cambios

| Fecha | Autor | Cambio |
| --- | --- | --- |
| 2026-12-14 | Yadilton Torres | Creación: campos de la tienda, colección de categorías y lectura sin fletes para Comercial |

---

## Observaciones

- La separación entre Comercial y Operaciones es de pantalla: el backend debe validar que Comercial no escriba en `CostosTransporteTienda`.
- Un proceso que reescriba la tienda **completa** debe conservar `IdCategoriaCostos` y `ValidacionCategoria`; si no, la tienda queda sin categoría.
