---

## Autor: Santiago

Fecha creacion: 2026-12-16
Estado: PreProd (creada a mano); producción lista en Terraform y pipelines, pendiente de aplicar y del primer despliegue

# Lambda: ApiLambdaLogiAsistente

**Runtime:** Python 3.12 (x86_64)
**Trigger:** API Gateway REST (integración Lambda proxy, autorizador Cognito)
**Handler:** `lambda_function.lambda_handler`
**Código:** `LambdasLogiGho.Python/Functions/Logi/functions/ApiLambdaLogiAsistente`

---

## ¿Qué hace?

Atiende a **Logi**, el asistente de la experiencia [Desarrollador](../../../frontend/experiencias/experiencia-desarrollador.md):
conversa (Gemini), genera la voz (ElevenLabs) y lleva el saldo de cada persona. Contrato de las rutas: [API de Logi](../../../api/logi.md).

```mermaid
flowchart LR
    F["Front"] -->|"token Cognito"| G["API Gateway"]
    G --> L["ApiLambdaLogiAsistente"]
    L --> B[("MongoDB<br/>LogiCuentas · LogiTurnos")]
    L --> IA["Gemini"]
    L --> V["ElevenLabs"]
```

---

## Estructura

```
ApiLambdaLogiAsistente/
├── lambda_function.py        entrada, rutas y orquestación
├── clients/mongo_client.py   conexión a la base
├── services/saldo_service.py saldo y turnos
├── services/proveedores.py   llamadas a Gemini y ElevenLabs
├── utils/cifrador.py         lee las variables cifradas
└── tests/test_lambda.py
```

---

## Datos

| Colección | Un documento por | Contenido |
|---|---|---|
| `LogiCuentas` | persona (`_id` = `sub` de Cognito) | `tokens`, `reservado`, `caracteres`, `abiertos` |
| `LogiTurnos` | turno de conversación o de voz | estado y respuesta; se borra solo a las 24 h (índice TTL `ttl_vence`) |

Las colecciones y el índice los crea la Lambda. PreProd usa MongoDB Atlas; producción usa DocumentDB.
El porqué está en [ADR-LOGI-001](../../../arquitectura/adr/logi/ADR-LOGI-001-saldo-y-turnos-en-mongodb.md).

---

## Cómo cobra

1. Antes de llamar a la IA **aparta** hasta 2048 tokens de la cuenta.
2. Si la IA responde, cobra lo usado y devuelve el resto. Si falla, devuelve todo.
3. Un turno repetido con el mismo texto devuelve la respuesta guardada: no se cobra dos veces.
4. Si la Lambda muere a mitad, lo apartado se libera en la siguiente llamada pasados 5 minutos.
5. La voz descuenta **tokens**, una sola vez por turno: cada letra que dice Lia cuesta `TOKENS_POR_CARACTER_VOZ` tokens (10 por defecto). Si no alcanza el saldo, a esa última respuesta le alcanza lo que quede y el saldo termina en 0; con 0 no hay IA ni voz. Si ElevenLabs falla, se devuelven. El campo `caracteres` de la cuenta ya no se usa.

El **saldo de bienvenida** se crea en la primera llamada de una cuenta, solo si `BIENVENIDA_TOKENS` es mayor que 0.

---

## Idioma

El front envía `idioma` (`es`, `en` o `pt`), el que la persona tiene elegido en la plataforma. En los tres idiomas Logi
responde **siempre** en ese idioma aunque le escriban en otro, para que el texto coincida con la voz (Lia, Madison o Luana).

---

## Variables de entorno

`MONGO_URI`, `GEMINI_API_KEY` y `ELEVENLABS_API_KEY` van **cifradas** con el cifrador de la plataforma, igual que en las
Lambdas .NET. Las demás, en texto normal.

| Variable | Obligatoria | Descripción |
|---|---|---|
| `MONGO_URI` | Sí | Cadena de conexión |
| `MONGO_DB_NAME` | Sí | Base de datos |
| `GEMINI_API_KEY` | Sí | Clave de Gemini |
| `ELEVENLABS_API_KEY` | Sí | Clave de ElevenLabs |
| `ELEVENLABS_VOICE_ID`, `_EN`, `_PT` | No | Voz en español, inglés y portugués |
| `BIENVENIDA_TOKENS` | No | Saldo inicial de tokens |
| `TOKENS_POR_CARACTER_VOZ` | No (10) | Tokens que cuesta cada letra que dice Lia (entero de 1 a 1000). ElevenLabs cobra por letra, así que la voz es lo más caro |
| `BIENVENIDA_CARACTERES` | No | Sin uso desde que la voz se paga con tokens |
| `GRUPO_NOVA` | No | Si se define, solo ese grupo de Cognito recibe saldo inicial. Hoy no está definida |
| `CA_CERT_PATH` | Con DocumentDB | Certificado dentro del paquete |

No hay variables de CORS ni de id del API Gateway: acordado con el líder técnico el 2026-12-16.

---

## Configuración

| Parámetro | PreProd | Producción |
|---|---|---|
| Timeout | 180 s | 180 s (el REST corta a los 29 s; el front a los 12-17 s) |
| Memoria | 512 MB | 512 MB |
| VPC | No | **Sí**: `subnet-0badcdb4420e95a4f` (sale a internet por NAT) y `sg-03c28184ccd5a836f` |
| Concurrencia reservada | Sin tope | **10** (tope de gasto en Gemini/ElevenLabs y de conexiones a DocumentDB) |
| Certificado DocumentDB | No aplica (Atlas) | `CA_CERT_PATH=/var/task/global-bundle.pem` (lo empaqueta el CD) |
| Saldo de bienvenida | 30000 tokens a cualquier usuario | `0` hasta que Iker decida; con saldo > 0, Terraform exige `GRUPO_NOVA` |
| Dueño de la infraestructura | Consola (Santiago) | Terraform `environments/prod/core`, módulo `core-logi-asistente` |

---

## Seguridad

- El acceso lo controla el **autorizador de Cognito** de cada ruta. La identidad sale del `sub` del token, nunca del cuerpo.
- La Lambda responde `Access-Control-Allow-Origin: *` y no valida id de API ni stage (mismo criterio de CORS que
  [ADR-INV-007](../../../arquitectura/adr/inventario/ADR-INV-007-cors-abierto.md)). Solo debe poder invocarla API Gateway.
- El registro en CloudWatch es una línea por llamada, **sin** el texto de la pregunta ni de la respuesta.

---

## Despliegue

Solo por pipeline (dominio core, repositorio `Lambdas_NET_LogiGho`, carpeta `pipelines/core-logi-asistente`):

| Pipeline | Cuándo corre | Qué hace |
|---|---|---|
| `Lambdas-Core-LogiAsistente-CI` | Validación de PR a `release/*` y `main` | Pruebas con MongoDB en contenedor y armado del zip. Sin AWS |
| `Lambdas-Core-LogiAsistente-CD-PreProd` | Merge a `release/*` | Empaqueta, respalda, publica el código y corre las pruebas de humo |
| `Lambdas-Core-LogiAsistente-CD-Prod` | Merge a `main`, con aprobación de Iker | Igual, en producción |

- El pipeline publica el código y agrega, **si faltan**, los secretos cifrados desde el variable group de core en Library
  (nunca pisa un valor existente). Función, rutas `/logi/*`, alarmas, concurrencia, memoria, timeout y variables no sensibles
  son de Terraform, que solo pone las variables al crear la función (`ignore_changes`).
- El zip lleva las dependencias compiladas para Linux, `utils/llave.txt` (llave de la plataforma, tomada de `Recursos.resx`
  al empaquetar; nunca se commitea) y `global-bundle.pem` para el TLS de DocumentDB.
- Pruebas de humo, sin efectos: invocación directa de `GET /logi/saldo` con una cuenta que no existe (403 = llega a la base,
  503 = no llega), `GET /logi/saldo` sin token por el gateway (401 del autorizador) y el preflight `OPTIONS` (permite `Token`).
- Secretos (`MONGO_URI`, `GEMINI_API_KEY`, `ELEVENLABS_API_KEY`): cifrados con AES (`pipelines/core-logi-asistente/cifrar_valor.py`)
  y guardados como secretos (candado) en el variable group de core. Para cambiar uno: quitarlo de la Lambda y volver a correr el CD.

### Alarmas (correo de alarmas de producción)

| Alarma | Se dispara con |
|---|---|
| `LogiAsistente-prod-sin-servicio` | Cualquier `503` (no llega a la base o falta configuración) |
| `LogiAsistente-prod-proveedor-caido` | 5 o más `502` en 10 minutos (Gemini o ElevenLabs) |
| `LogiAsistente-prod-errores-lambda` | Invocaciones fallidas o timeout |
| `LogiAsistente-prod-throttles` | Se llegó a la concurrencia reservada |
| `LogiAsistente-prod-duracion-p95` | p95 por encima de 15 s durante 10 minutos |

### Apagar Logi en una emergencia

`aws lambda put-function-concurrency --function-name ApiLambdaLogiAsistente --reserved-concurrent-executions 0` detiene todo
gasto sin borrar nada. Se vuelve al valor de Terraform aplicando de nuevo `environments/prod/core`.

---

## Pruebas

```bash
docker run -d --rm --name mongo-logi -p 27099:27017 mongo:5.0
pip install pytest -r requirements.txt
python -m pytest tests
docker stop mongo-logi
```

29 pruebas en verde el 2026-12-16, con Gemini y ElevenLabs simulados. **No se ha probado contra DocumentDB.**

---

## Si responde 503

La línea de CloudWatch trae `error` y, si no llegó a la base, `causa`.

| `causa` | Revisar |
|---|---|
| `tls_rechazado` | En Atlas, la lista de IP permitidas |
| `nombre_no_existe` | El servidor de la cadena de conexión |
| `apunta_a_localhost` | La cadena es la de un PC |
| `certificado_no_valido` | `CA_CERT_PATH` |
| `sin_respuesta` | Red: VPC y grupo de seguridad |
| `conexion_cerrada` | Falta `tls=true` en la cadena |

---

## Historial de cambios

| Fecha | Autor | Cambio |
|---|---|---|
| 2026-12-16 | Santiago | Creación y despliegue manual en PreProd. CORS abierto y sin validar id de API ni stage |
| 2026-12-17 | Iker | Producción en Terraform (módulo `core-logi-asistente`) y pipelines CI/CD del dominio core |
| 2026-12-17 | Iker | Memoria 512 MB y timeout 180 s en PreProd y producción |
| 2026-12-17 | Iker | Secretos por Library (variable group de core), no por Terraform |

---

## Observaciones

- Si dos peticiones del mismo turno chocan a la vez, responde `503` en lugar de `409`.
- Reemplaza a las Lambdas de prueba anteriores de Logi, que usaban DynamoDB y siguen creadas en PreProd.
