---

## Autor: Santiago

Fecha creacion: 2026-12-16
Estado: aceptada

# ADR — Saldo y turnos de Logi en MongoDB

**Autor:** Santiago
**Fecha:** 2026-12-16
**Estado:** Aceptada

---

## Contexto

Logi gasta dinero en cada pregunta (Gemini) y en cada audio (ElevenLabs), así que el saldo de cada persona lo tiene que
llevar el servidor, sin cobrar dos veces y sin quedar en negativo. El primer prototipo usaba DynamoDB; el resto de la
plataforma guarda sus datos en DocumentDB.

---

## Opciones consideradas

### Opción A — DynamoDB

**Pros:** escrituras condicionales y vencimiento automático; ya funcionaba en el prototipo.
**Contras:** una segunda base de datos que solo usaría Logi, con su propia operación y sus permisos.

### Opción B — MongoDB (DocumentDB en producción, Atlas en PreProd)

**Pros:** es la base que ya usa la plataforma; el cambio de un documento es atómico y un índice TTL borra los turnos.
**Contras:** la Lambda debe entrar a la VPC en producción y necesita salida a internet para llamar a los proveedores.

---

## Decisión

**Se eligió:** Opción B

**Razón:** usar la base de la plataforma. Todo lo que no puede quedar a medias vive en **un solo documento** (la cuenta),
así que no hacen falta transacciones.

---

## Consecuencias

**Positivas:** una sola base; el saldo se puede consultar como cualquier otro dato.
**Negativas:** en producción hace falta VPC, NAT y certificado. Las pruebas corren contra MongoDB, **no** contra DocumentDB.

---

## Impacto en el código

| Módulo / Repo | Cambio |
|---|---|
| `LambdasLogiGho` | `ApiLambdaLogiAsistente`, con `services/saldo_service.py` |
| `SitioLogiGho` | Sin cambios de contrato: consume las rutas `logi/*` |

---

## Historial de cambios

| Fecha | Autor | Cambio |
|---|---|---|
| 2026-12-16 | Santiago | Creación |

---

## Referencias

- [Lambda ApiLambdaLogiAsistente](../../../backend/lambdas-python/logi/ApiLambdaLogiAsistente.md)
