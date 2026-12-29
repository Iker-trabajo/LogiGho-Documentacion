# Levantar PreProd en otra cuenta AWS

Spec 057 · 2026-12-29 · **Lista para usar, sin estrenar.** Un solo script (`scripts/levantar_cuenta.ps1`) levanta los 19 entornos de PreProd en una cuenta vacía. Se comprobó con planes contra la cuenta actual y con AWS simulado; nadie ha hecho aún un `apply` en una cuenta vacía.

## Cómo está armado

- **Entornos:** cada carpeta de `environments/preprod` es un dominio con su propio estado. `base` (buckets, roles, CDN, notificador), `plataforma` (HTTP API y Lambdas sin dominio), `pancake` y `control-cambios` se crearon para la réplica; los otros 15 ya existían.
- **Lo que cambia entre cuentas** está en `cuentas/<nombre>/`: `backend.hcl` (dónde se guarda el estado) y `cuenta.tfvars` (cuenta, nombres de buckets, dominios). Los valores por defecto del código son los de la cuenta actual.
- **IDs de otros dominios:** el REST se busca por nombre; los pools, el CDN y el plan de uso se leen del estado del dominio que los crea.
- **Interruptores:** `reglas_encendidas` (horarios que escriben en la base), `crear_logi_asistente`, `crear_web_acl` y `adoptar_existentes` (solo para comparar con un plan).
- **Regla para código nuevo:** ningún ID, ARN o bucket de una cuenta dentro de un recurso; va como variable o se busca por nombre.

Todos los comandos los corre Iker; la IA nunca aplica. En los ejemplos la cuenta nueva se llama `nueva`, su perfil `logigho-preprod-nueva` y la carpeta de exportación `C:\Users\Iker\Desktop\exportacion-preprod`.

## 1. Preparar la cuenta (a mano, una vez)

1. Crear la cuenta, activar MFA, poner un presupuesto con alerta y configurar el perfil. Debe responder con el número de la cuenta **nueva**:

```powershell
aws sts get-caller-identity --profile logigho-preprod-nueva --query Account --output text
```

2. Tener el Terraform de `main` actualizado y acceso de lectura a la cuenta vieja (perfil `logigho-preprod-admin`). De ahí salen el código y las variables: exportar **antes** de cerrarla.

## 2. Revisar (no escribe en AWS)

```powershell
powershell -ExecutionPolicy Bypass -File C:\Users\Iker\Desktop\Logigho-repos\Terraform_Infraestructura_Logigho\scripts\levantar_cuenta.ps1 -Cuenta nueva -Perfil logigho-preprod-nueva -Exportacion C:\Users\Iker\Desktop\exportacion-preprod
```

La primera vez crea `cuentas\nueva\` con los nombres ya puestos (terminan en el número de la cuenta), muestra los 26 pasos y dice qué falta. Lo normal es que falte solo esto:

- **`cuentas\nueva\cifradas.tfvars.json`:** el `BUCKET_NAME` de `ApiLambdaPutObjectAOT`, `ApiLambdaGetObjectMetadataAOT` y `ApiLambdaGetMultiObjectZipAOT` va cifrado. Descifrar el valor de hoy para ver qué bucket usa cada una, cifrar el nombre del bucket nuevo que le corresponde (está en `cuenta.tfvars`) y pegarlo. Con `-SinCifradas` el script sigue sin ellos, pero esas 3 Lambdas quedan apuntando a los buckets viejos.

Repetir el comando hasta que diga `Todo listo`.

## 3. Aplicar

El mismo comando con `-Aplicar`. Pide escribir el número de la cuenta y sigue solo:

```powershell
powershell -ExecutionPolicy Bypass -File C:\Users\Iker\Desktop\Logigho-repos\Terraform_Infraestructura_Logigho\scripts\levantar_cuenta.ps1 -Cuenta nueva -Perfil logigho-preprod-nueva -Exportacion C:\Users\Iker\Desktop\exportacion-preprod -Aplicar
```

| Pasos | Qué hace |
|---|---|
| Antes del 1 | exporta la cuenta vieja si la carpeta está vacía y crea el bucket de estado |
| 1 a 4 | REST, roles de los pipelines, bucket de TCC y `base` (buckets, roles, CDN, notificador) |
| 5 a 7 | ZIP iniciales, `autenticacion` y autorizador del REST |
| 8 a 20 | los demás dominios |
| 21 | `datos` completo: publica el REST con todas las rutas |
| 22 y 23 | `pancake` y `control-cambios` |
| 24 a 26 | mapa de IDs viejos a nuevos, código y variables de las Lambdas, claves OTP |

Resultado esperado: `PreProd creado en la cuenta <número>`.

**Si se detiene**, muestra la causa y con qué `-Desde N` seguir. Repetir un paso ya hecho no daña nada. Casos previstos:

- **Un plan quiere destruir:** no lo aplica. Revisarlo antes de seguir.
- **Un rol recién creado todavía no se reconoce:** esperar un minuto y repetir con `-Desde N`.
- **CloudFront pide verificar la cuenta:** puede pasar en cuentas nuevas. Abrir un caso con soporte de AWS y seguir desde el paso 4.

**Para volver a aplicar un solo entorno** en la cuenta nueva, agregar `-Solo`, por ejemplo `-Solo guias`.

Cuidados:

- La carpeta de exportación queda con secretos: fuera del repo, no compartirla y borrarla al terminar.
- El script se niega a correr sobre la cuenta actual de PreProd y sobre producción.
- No toca el `.terraform` con que se trabaja la cuenta actual: guarda lo suyo en `.terraform.d\cuentas\nueva`, en la carpeta del usuario.
- Las variables que hoy apuntan al REST de producción (en `ApiLambdaCargarGuias`, `ApiLambdaCrearEtiquetaManual` y `ApiLambdaNovedadesInterReportes`) quedan igual.

## 4. Lo que queda a mano

- **EC2:** quedan manuales; las revisa Iker. `ws-inter` está en la cuenta vieja: no cerrarla sin moverla (M-643).
- **Correo (SES):** verificar otra vez `logigho.com` (registros DNS) y los correos de prueba; la cuenta nueva nace en sandbox.
- **Servidor MCP:** nace apagado. Crear el app client `mcp-gateway` en el pool de integradores, poner su ID en `mcp_cliente_id_delegado` y aplicar `guias` otra vez con `-Solo guias`. Su secreto se cifra y va en `Mcp__SecretoDelegado`; el exportado es del cliente viejo.
- **Integradores de prueba:** sus app clients, API keys y suscripciones se crean de nuevo; reciben URL y `client_id` nuevos.
- **Pool externo:** su configuración está en `plataforma/cognito.tf`. El esquema y las mayúsculas no se pueden cambiar después.
- **Usuarios de Cognito:** no se copian las contraseñas y cambia el `sub`. `ApiUsuariosTiendas` en Mongo lo usa.
- **Terceros:** cambiar la URL en Slack y ClickUp.
- **Pipelines:** los roles `azdo-*` conservan el nombre. En Azure DevOps hay que apuntar cada service connection al rol de la cuenta nueva, y cambiar los valores fijos de los YAML listados abajo.
- **Front:** `environment.preprod.ts` (REST, HTTP API, pool y app client) y `conexion-rapida.ts` (REST público).
- **CloudFront (distinto de hoy a propósito):** la cuenta actual usa el plan gratuito, que se activa por consola. Un Web ACL propio cuesta aparte; por eso `crear_web_acl` nace apagado.
- **Base compartida:** mientras las dos cuentas usen la misma base, dejar `reglas_encendidas = false`: apaga ClickUp, el horario de métricas y el reloj de `mentorias`. Los demás horarios (Pancake, inventario, guías, novedades, procesos) ya nacen apagados, igual que hoy.

YAML con la cuenta, el REST, el CDN o el bucket de la cuenta actual (observado en `origin/main`, 2026-12-28):

- `Lambdas_NET_LogiGho/pipelines/`: `cd-preprod.yml` de `autenticacion`, `cobro-servicios`, `core`, `core-exportacion-s3`, `core-logi-asistente`, `datos`, `inventario`, `liquidaciones`, `metricas`, `novedades`, `pedidos`, `procesos-automaticos`, `servicio-publico/consultar-pedidos` y `servicio-publico/historial-pedido`; `release-preprod.yml` de `cotizaciones` y `datos`.
- `DOTNET_API_PUBLICA/pipelines/plataforma-publica/cd-preprod.yml`.
- `Terraform_Infraestructura_Logigho/pipelines/guias/infra-preprod.yml`.

## 5. Comprobar

```powershell
python C:\Users\Iker\Desktop\Logigho-repos\tools\inventario-aws\inventario.py logigho-preprod-nueva C:\Users\Iker\Desktop\inventario-nueva
```

Comparar con el inventario de la cuenta anterior.
