# Lambdas Python

## Descripción

Funciones serverless escritas en Python que complementan el backend .NET.

## Lambdas documentadas

> Completar a medida que se documente cada lambda.

| Lambda | Trigger | Descripción | Estado |
|---|---|---|---|
| [ApiLambdaLogiAsistente](logi/ApiLambdaLogiAsistente.md) | API Gateway | Asistente Logi: saldo, conversación y voz | Desarrollo (PreProd) |

## Estructura típica de una Lambda

```python
def handler(event, context):
    # lógica aquí
    return {
        'statusCode': 200,
        'body': '...'
    }
```
