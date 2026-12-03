## Autor: Santiago

Fecha creacion: 2026-12-02
Estado: desarrollo

---
## Lambda: ApiLambdaGuardaTablaS3AOT

**Trigger:** Step Function (una invocación por colección). También se puede invocar a mano para pruebas.
**AOT:** Sí

---

## ¿Qué hace?

Exporta una colección de MongoDB a un archivo CSV en S3. Para las colecciones grandes (`PedidosInter` y
`LiquidacionesLogigho`) exporta solo los últimos meses (7 por defecto); las demás salen completas.

---

## Accionador

| Tipo | Descripción |
| ---- | ----------- |
| `Step Function` | Invocación periódica, una por colección. El evento lleva el pedido en `body` (JSON como texto). |

---

## Request

```json
{
  "headers": {},
  "body": "{\"nombreTabla\":\"PedidosInter\",\"bucketName\":\"<bucket>\",\"key\":\"PedidosInter.csv\"}"
}
```

| Campo | Tipo | Requerido | Descripción |
| ----- | ---- | --------- | ----------- |
| `nombreTabla` | `string` | Sí | Colección a exportar |
| `bucketName` | `string` | No | Bucket de destino. Si no viene, usa la variable `BUCKET_NAME` |
| `key` | `string` | No | Nombre del archivo. Por defecto `{nombreTabla}.csv` |

El evento debe traer `headers`, aunque sea vacío (`{}`): si falta, la lambda responde `500`.

Los meses **no** van en el cuerpo: salen de la variable de entorno `MESES_SINCRONIZACION`.

---

## Response

### Exitoso (`statusCode` 200)

```json
{
  "Error": false,
  "NumeroPaginas": 0,
  "TotalRegistros": 0,
  "Resultado": { "result": "Carga por lotes completada" }
}
```

`NumeroPaginas` y `TotalRegistros` no se llenan (siempre 0).

### Errores

| Código | Cuándo |
| ------ | ------ |
| `500` | Excepción no controlada (`Error: true` y el mensaje en `Mensaje`) |

Al invocarla directamente, AWS responde `StatusCode 200` aunque la respuesta de la lambda traiga `500`: hay que
revisar el cuerpo de la respuesta o los registros.

---

## Variables de entorno

| Variable | Requerida | Descripción |
| -------- | --------- | ----------- |
| `CADENA_CONEXION` | Sí | Conexión a la base, cifrada |
| `DATABASE_NAME` | Sí | Base de datos |
| `BUCKET_NAME` | No | Bucket por defecto cuando el evento no trae `bucketName` |
| `MESES_SINCRONIZACION` | No | Meses a exportar de las colecciones grandes. Si falta, no es un número o es 0 o menor, usa 7 |

---

## Flujo interno

```
FunctionHandler
  -> calcula la fecha de corte (solo colecciones grandes)
  -> DocumentRepository.ObtenerCamposUnicosAsync        (recorre la colección para sacar las columnas)
  -> DocumentRepository.ObtenerDocumentoParaleloS3Async (lee por páginas de 50.000)
  -> S3Private.UploadCsvBatchAsync                      (sube el CSV por partes)
```

El corte se hace por `_id`: el ObjectId guarda la fecha de creación y siempre tiene índice.

---

## Dependencias externas

| Servicio | Uso |
| -------- | --- |
| `S3` | Destino del CSV |
| `CloudWatch Logs` | Registro de páginas, partes y errores |
| `Step Functions` | La invoca por colección |

---

## Historial de cambios

| Fecha | Autor | Cambio |
| ----- | ----- | ------ |
| 2026-12-02 | Santiago | Filtro por meses en `PedidosInter` y `LiquidacionesLogigho`, configurable con `MESES_SINCRONIZACION` (7 por defecto). Probado en PreProd; pendiente de PR |

---

## Observaciones

- El filtro usa la fecha de **creación**, no la de actualización. No borra nada en la base.
- Desde este cambio, los CSV de esas dos colecciones traen solo los últimos meses.
- No tiene pruebas automáticas. No se ha probado con el volumen de producción.
