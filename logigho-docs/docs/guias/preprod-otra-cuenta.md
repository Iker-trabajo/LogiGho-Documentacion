# Levantar PreProd en otra cuenta AWS

Spec 057 · 2026-12-28 · **Lista para usar, sin estrenar.** 18 entornos (4 nuevos y 14 que ya existían) sin IDs fijos en sus recursos. Se comprobó con planes contra la cuenta actual y con una cuenta ficticia; nadie ha hecho aún un `apply` en una cuenta vacía.

**Antes de aplicar en la cuenta nueva:** fusionar los PR 1042 (`mentorias`) y 988 (clientes de la API). Sin ellos `main` no trae todo lo que hoy corre en PreProd. `mentorias` necesita además quitar sus IDs fijos (tarea T7b).

## Cómo está armado

- **Entornos:** cada carpeta de `environments/preprod` es un dominio con su propio estado. `base` (buckets, roles, CDN, notificador), `plataforma` (HTTP API y Lambdas sin dominio), `pancake` y `control-cambios` son nuevos; los otros 14 ya existían.
- **Lo que cambia entre cuentas** está en `cuentas/<nombre>/`: `backend.hcl` (dónde se guarda el estado) y `cuenta.tfvars` (cuenta, nombres de buckets, dominios). Los valores por defecto del código son los de la cuenta actual.
- **IDs de otros dominios:** el REST se busca por nombre; los pools, el CDN y el plan de uso se leen del estado del dominio que los crea.
- **Interruptores:** `reglas_encendidas` (horarios que escriben en la base), `crear_logi_asistente`, `crear_web_acl` y `adoptar_existentes` (solo para comparar con un plan).
- **Regla para código nuevo:** ningún ID, ARN o bucket de una cuenta dentro de un recurso; va como variable o se busca por nombre.

Todos los comandos los corre Iker. `apply` nunca lo hace la IA. En los ejemplos la cuenta nueva se llama `nueva`, su perfil `logigho-preprod-nueva` y la carpeta de exportación `C:\Users\Iker\Desktop\exportacion-preprod`.

## 1. Preparar (a mano, una vez)

1. Crear la cuenta, activar MFA, poner un presupuesto con alerta y configurar el perfil. Comprobar que responde con el número de la cuenta **nueva**:

```powershell
aws sts get-caller-identity --profile logigho-preprod-nueva --query Account --output text
```

2. Crear el bucket de estado (cambiar el nombre; es único en todo AWS), con versiones y sin acceso público:

```powershell
aws s3api create-bucket --bucket logigho-tfstate-nueva --region us-east-1 --profile logigho-preprod-nueva
```

```powershell
aws s3api put-bucket-versioning --bucket logigho-tfstate-nueva --versioning-configuration Status=Enabled --profile logigho-preprod-nueva
```

```powershell
aws s3api put-public-access-block --bucket logigho-tfstate-nueva --public-access-block-configuration "BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true" --profile logigho-preprod-nueva
```

3. En `Terraform_Infraestructura_Logigho`, copiar `cuentas\_plantilla` a `cuentas\nueva`, renombrar `cuenta.tfvars.example` a `cuenta.tfvars` y cambiar todo lo que dice `CAMBIAR`, también en `backend.hcl`. `url_publica_pdf` se llena después de `base`. En `carpeta_codigo` va `"C:/Users/Iker/Desktop/exportacion-preprod"`.

## 2. Exportar código y variables de la cuenta actual (solo lectura)

La carpeta queda con secretos: fuera del repo, no compartirla y borrarla al terminar.

```powershell
python C:\Users\Iker\Desktop\Logigho-repos\Terraform_Infraestructura_Logigho\scripts\exportar_cuenta.py --perfil logigho-preprod-admin --destino C:\Users\Iker\Desktop\exportacion-preprod --artefactos releases/ApiLambdaCargarGuias/d703c90d7a1f80f0962b111996b5e6547e66036f.zip releases/ApiLambdaCrearGuia/d703c90d7a1f80f0962b111996b5e6547e66036f.zip releases/ApiLambdaCrearEtiquetaManual/d703c90d7a1f80f0962b111996b5e6547e66036f.zip releases/ApiLambdaLiquidacionesLogighoAOT/162f68a0cb584cd38b904b986c4736727affa203.zip releases/ApiLambdaProcesoAutomaticoTCC/b662f59d56fd5b5d9510bbee59e64e8c8ad6630c.zip baseline/ApiLambdaPublicarReporteAnalytics.zip
```

Resultado esperado: tres líneas con conteos (variables, código, artefactos), sin líneas `FALLO` ni `SIN VARIABLES`. Este script aún no se ha corrido contra AWS: solo se probó con un SDK falso.

## 3. Aplicar un entorno

Los mismos comandos sirven para todos; solo cambia la carpeta. Ejemplo con `base`:

```powershell
$env:AWS_PROFILE = "logigho-preprod-nueva"
```

```powershell
Set-Location C:\Users\Iker\Desktop\Logigho-repos\Terraform_Infraestructura_Logigho\environments\preprod\base
```

```powershell
terraform init -reconfigure "-backend-config=../../../cuentas/nueva/backend.hcl"
```

```powershell
terraform plan "-var-file=../../../cuentas/nueva/cuenta.tfvars" "-var-file=C:/Users/Iker/Desktop/exportacion-preprod/variables.auto.tfvars.json" "-out=plan.tfplan"
```

Leer el plan. En una cuenta vacía debe decir `0 to change, 0 to destroy`. Si está bien:

```powershell
terraform apply plan.tfplan
```

- En los 4 entornos nuevos (`base`, `plataforma`, `pancake`, `control-cambios`), el código y las variables tienen que ir en el **primer** apply: después Terraform los ignora y mandan los pipelines.
- Los avisos de variables no declaradas son normales: los dos archivos son comunes a todos.
- Si `allowed_account_ids` da error, el perfil o el `backend.hcl` apuntan a otra cuenta. Es la protección; no quitarla.
- `plan.tfplan` puede llevar secretos: git lo ignora; borrarlo al terminar.
- Al volver a la cuenta actual: `$env:AWS_PROFILE = "logigho-preprod-admin"` y `terraform init -reconfigure "-backend-config=../../../cuentas/actual/backend.hcl"`.

`datos` y `core` piden además la cadena de conexión cifrada. Se toma de la exportación, sin mostrarla. Para `datos`:

```powershell
$v = (Get-Content C:/Users/Iker/Desktop/exportacion-preprod/variables.auto.tfvars.json -Raw -Encoding UTF8 | ConvertFrom-Json).variables_funciones
```

```powershell
$env:TF_VAR_mongodb_connection_string = $v.ApiLambdaPublicarReporteAnalytics.MONGODB_CONNECTION_STRING
```

Para `core` (el app client sale de `terraform output app_client_id` en `autenticacion`):

```powershell
$env:TF_VAR_mongodb_connection_string = $v.ApiLambdaPreferenciasUsuario.CADENA_CONEXION
```

```powershell
$env:TF_VAR_cognito_client_ids = '["APP_CLIENT_ID_NUEVO"]'
```

## 4. Orden

| Paso | Entornos | Detalle |
|---|---|---|
| 1 | `datos`, solo el REST | agregar `"-target=aws_api_gateway_rest_api.replica"` al `plan`; los demás buscan ese REST por nombre |
| 2 | `cuenta` | OIDC y roles de los pipelines |
| 3 | `base` | buckets, roles, CDN y notificador. Con `terraform output cdn_guias_dominio` se llena `url_publica_pdf` (`https://` y barra final) |
| 4 | subir los ZIP iniciales | comando abajo |
| 5 | `autenticacion` | pool, app client y rutas |
| 6 | `datos`, solo el autorizador | agregar `"-target=aws_api_gateway_authorizer.cognito"` al `plan`; lo necesita `core` |
| 7 | `pedidos`, `inventario`, `servicio-publico`, `guias`, `novedades`, `financiero`, `metricas`, `cobro-servicios`, `mentorias` | en cualquier orden |
| 8 | `plataforma` | HTTP API, Lambdas sin dominio y pool externo |
| 9 | `core`, `logi-connect-portal`, `procesos-automaticos` | `core` crea también Logi |
| 10 | `datos` completo | sin `-target`: publica el REST con todas las rutas |
| 11 | `pancake`, `control-cambios` | |
| 12 | cargar código y variables | sección 5 |

Terraform avisa que `-target` es para casos especiales. Aquí solo se usa en los pasos 1 y 6.

Orden por estrenar. Si `base` falla porque el bucket `guias_tcc` no existe, no crearlo a mano: es de `pedidos`. Desde esa carpeta, agregar `"-target=module.tcc_guias_bucket.aws_s3_bucket.guias"` al `plan`, aplicar y volver a `base`.

Paso 4, con el nombre del bucket `artefactos` de `cuenta.tfvars`:

```powershell
aws s3 cp C:\Users\Iker\Desktop\exportacion-preprod\artefactos s3://logigho-artefactos-nueva/ --recursive --profile logigho-preprod-nueva
```

## 5. Cargar código y variables

Las Lambdas de los dominios que ya existían nacen casi todas con un ZIP marcador, sin el código real. Este paso les pone el código y las variables de hoy, cambiando los IDs viejos por los nuevos. No toca las variables que Terraform ya puso.

1. Copiar `cuentas\_plantilla\mapa.json.example` a `cuentas\nueva\mapa.json` y llenar los 19 valores:

| Valor | De dónde sale |
|---|---|
| Los dos REST | `aws apigateway get-rest-apis --query "items[].[name,id]" --output table` |
| Los dos HTTP API | `aws apigatewayv2 get-apis --query "Items[].[Name,ApiId]" --output table` |
| Pool y app client de autenticación | `terraform output` en `autenticacion` |
| Pools de integradores y personas, plan de uso | `terraform output` en `guias` (`identidad`, `plan_uso_id`) |
| App client externo | `terraform output cliente_externo_id` en `plataforma` |
| CDN | `terraform output cdn_guias_dominio` en `base` |
| Cuenta, buckets y prefijo | los de `cuenta.tfvars` |

2. Simular. No escribe nada; lista por función qué cambiaría:

```powershell
powershell -ExecutionPolicy Bypass -File C:\Users\Iker\Desktop\Logigho-repos\Terraform_Infraestructura_Logigho\scripts\cargar_lambdas.ps1 -Perfil logigho-preprod-nueva -Origen C:\Users\Iker\Desktop\exportacion-preprod -Mapa C:\Users\Iker\Desktop\Logigho-repos\Terraform_Infraestructura_Logigho\cuentas\nueva\mapa.json -Bucket logigho-artefactos-nueva
```

3. Si la lista está bien, el mismo comando con `-Aplicar` al final. Al repetirlo, todas las que tienen código deben decir `al dia`.

El script se niega a correr sobre la cuenta actual y sobre producción. Solo se ha probado con un AWS simulado. Las variables que hoy apuntan al REST de producción (en `ApiLambdaCargarGuias`, `ApiLambdaCrearEtiquetaManual` y `ApiLambdaNovedadesInterReportes`) quedan igual.

## 6. Lo que Terraform no resuelve

- **EC2:** quedan manuales; las revisa Iker. `ws-inter` está en la cuenta vieja: no cerrarla sin moverla (M-643).
- **`BUCKET_NAME`** (`ApiLambdaPutObjectAOT`, `ApiLambdaGetObjectMetadataAOT`, `ApiLambdaGetMultiObjectZipAOT`): va cifrado. Hay que cifrar el nombre del bucket nuevo y ponerlo en la exportación antes del paso 8.
- **Claves OTP:** Terraform crea el secreto vacío. Sin valor, el registro y la recuperación de contraseña fallan:

```powershell
$r = New-Object System.Security.Cryptography.RNGCryptoServiceProvider; $k = { $b = New-Object byte[] 32; $r.GetBytes($b); [Convert]::ToBase64String($b) }; $f = Join-Path $env:TEMP "otp.json"
```

```powershell
@{ actual = @{ id = "k1"; valor = (& $k) }; anterior = @{ id = "k0"; valor = (& $k) } } | ConvertTo-Json -Compress | Set-Content -Path $f -Encoding ascii
```

```powershell
aws secretsmanager put-secret-value --profile logigho-preprod-nueva --region us-east-1 --secret-id logigho/preprod/autenticacion/otp-claves --secret-string "file://$f"; Remove-Item $f
```

- **Correo (SES):** verificar otra vez `logigho.com` (registros DNS) y los correos de prueba; la cuenta nueva nace en sandbox.
- **Servidor MCP:** nace apagado. Crear el app client `mcp-gateway` en el pool de integradores, poner su ID en `mcp_cliente_id_delegado` y aplicar `guias` otra vez. Su secreto se cifra y va en `Mcp__SecretoDelegado`; el exportado es del cliente viejo.
- **Integradores de prueba:** sus app clients, API keys y suscripciones se crean de nuevo; reciben URL y `client_id` nuevos.
- **Pool externo:** su configuración está en `plataforma/cognito.tf`. El esquema y las mayúsculas no se pueden cambiar después.
- **Usuarios de Cognito:** no se copian las contraseñas y cambia el `sub`. `ApiUsuariosTiendas` en Mongo lo usa.
- **Terceros:** cambiar la URL en Slack y ClickUp.
- **Pipelines:** los roles `azdo-*` conservan el nombre. En Azure DevOps hay que apuntar cada service connection al rol de la cuenta nueva, y cambiar los valores fijos de los YAML listados abajo.
- **Front:** `environment.preprod.ts` (REST, HTTP API, pool y app client) y `conexion-rapida.ts` (REST público).
- **CloudFront (distinto de hoy a propósito):** la cuenta actual usa el plan gratuito, que se activa por consola. Un Web ACL propio cuesta aparte; por eso `crear_web_acl` nace apagado.
- **Base compartida:** mientras las dos cuentas usen la misma base, dejar `reglas_encendidas = false`: apaga ClickUp y el horario de métricas. Los demás horarios (Pancake, inventario, guías, novedades, procesos) ya nacen apagados, igual que hoy. `mentorias` trae un reloj cada 15 minutos: apagarlo con `vinculo_habilitado = false` cuando entre.

YAML con la cuenta, el REST, el CDN o el bucket de la cuenta actual (observado en `origin/main`, 2026-12-28):

- `Lambdas_NET_LogiGho/pipelines/`: `cd-preprod.yml` de `autenticacion`, `cobro-servicios`, `core`, `core-exportacion-s3`, `core-logi-asistente`, `datos`, `inventario`, `liquidaciones`, `metricas`, `novedades`, `pedidos`, `procesos-automaticos`, `servicio-publico/consultar-pedidos` y `servicio-publico/historial-pedido`; `release-preprod.yml` de `cotizaciones` y `datos`.
- `DOTNET_API_PUBLICA/pipelines/plataforma-publica/cd-preprod.yml`.
- `Terraform_Infraestructura_Logigho/pipelines/guias/infra-preprod.yml`.

## 7. Comprobar

```powershell
python C:\Users\Iker\Desktop\Logigho-repos\tools\inventario-aws\inventario.py logigho-preprod-nueva C:\Users\Iker\Desktop\inventario-nueva
```

Comparar con el inventario de la cuenta anterior.
