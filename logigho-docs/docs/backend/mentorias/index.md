# Mentorías

Un **mentor** trae vendedores (sus **estudiantes**) a LogiGho y gana una comisión por cada guía **entregada** de las tiendas de sus estudiantes. La comisión la asume LogiGho: la tienda del estudiante no paga nada.

!!! warning "Estado al 2026-12-28"
    El código está en la rama de liberación y se está probando en PreProd. **Aún no está en producción.** El registro automático con el link del mentor y el paso de los referidos antiguos a mentoría son entregas siguientes.

## Quién hace qué

| Acción | Roles |
|---|---|
| Ver mentores, estudiantes, tiendas e historial | Comercial, Controller, CEO, Administrador, Desarrollador |
| Crear y editar mentores, agregar estudiantes, asignar tiendas | Comercial, CEO, Administrador, Desarrollador |
| Fijar la comisión | **Solo Controller** |
| Ver «Mi mentoría» | **Solo Mentor**, y solo lo suyo |

Los permisos los decide el servidor con el usuario del token. Nunca se acepta un rol ni un mentor enviado por el navegador.

## Reglas de la comisión

- **Valor fijo:** pesos por cada guía entregada.
- **Porcentaje:** porcentaje del recaudo, solo en guías **contra pago**.
- Solo cuentan las entregas hechas desde la fecha en que la tienda se asignó al mentor.
- Una guía paga una sola vez.
- Una tienda tiene un solo mentor, y un estudiante tiene un solo mentor.
- Si la tienda ya tiene un referido activo del modelo anterior, gana ese referido y la mentoría no paga.
- Un mentor nuevo nace **sin comisión** y no cobra hasta que Controller la define.
- Un mentor inactivo no cobra.

El pago lo hace `ApiLambdaLiquidacionesLogighoAOT` en el [motor legacy](../lambdas-dotnet/lambdas/ApiLambdaLiquidacionesLogighoAOT/legacy.md): inserta en `LiquidacionesLogigho` un registro con `Estado = "Referido"` y `Origen = "Mentoria"` hacia la tienda de mentoría. Al usar el mismo estado del referido, el saldo y el control de guías ya pagadas funcionan sin cambios. El motor dinámico (TCC) no paga esta comisión.

## Flujo

```mermaid
flowchart LR
    A[Comercial crea el mentor] --> B[Controller define la comisión]
    B --> C[Comercial agrega estudiantes y asigna tiendas]
    C --> D[La tienda despacha y la guía se entrega]
    D --> E[Liquidaciones paga a la tienda de mentoría]
    D --> F[Resumen mensual de pedidos]
    F --> G[El mentor ve sus conteos en Mi mentoría]
```

## Lambda y rutas

`ApiLambdaMentorias` (.NET 10, Clean Architecture) es un API pequeño con todas las rutas del dominio en el REST del sitio. No usa `metodoGenerico`.

| Método y ruta | Permiso |
|---|---|
| `GET /mentorias/mentores` | ver |
| `POST /mentorias/mentores` | estructura |
| `PUT /mentorias/mentores/{idMentor}` | estructura |
| `PUT /mentorias/mentores/{idMentor}/comision` | Controller |
| `GET /mentorias/mentores/{idMentor}/estudiantes` | ver |
| `GET /mentorias/usuarios?buscar=` | ver |
| `GET /mentorias/tiendas-mentoria?buscar=` | ver |
| `POST /mentorias/estudiantes` | estructura |
| `GET /mentorias/estudiantes/{cognitoSub}/tiendas` | ver |
| `DELETE /mentorias/estudiantes/{cognitoSub}` | estructura |
| `POST /mentorias/asignaciones` | estructura |
| `DELETE /mentorias/asignaciones/{idTienda}` | estructura |
| `GET /mentorias/historial` | ver |
| `GET /mentorias/mi-organigrama` | Mentor |
| `GET /mentorias/mi-organigrama/ventas?desde=&hasta=` | Mentor |

Las listas paginan con `pagina` y `tamano` (20 por defecto, máximo 100). Los errores responden `{ "error": "codigo", "mensaje": "texto" }`.

## Datos

| Colección | Contenido |
|---|---|
| `Mentores` | Mentor, tienda que cobra, código del link, comisión y estado |
| `MentoriaEstudiantes` | Qué usuario es estudiante de qué mentor |
| `MentoriaAsignaciones` | Tiendas vigentes. Es lo que lee liquidaciones |
| `MentoriaHistorial` | Cada cambio, con quién y cuándo. Solo se agregan registros |

Los conteos del mentor salen de `ResumenMensualPedidos`, que ya viene sumado por tienda y mes. `ventas` son los pedidos **no anulados**.

## Pantallas

### Administración → Mentorías

Lista de mentores con su comisión, estudiantes y tiendas. Un mentor sin comisión aparece marcado, porque no cobra hasta que se defina. El panel **Estudiantes** muestra las tiendas de cada uno y explica por qué una no se puede asignar: referido activo, otro mentor o nombre ambiguo. **Historial** lista cada cambio.

Para crear un mentor, su tienda de mentoría debe existir antes y ser de tipo `Mentoria`.

### Mi mentoría

- **Resumen del periodo:** ventas y en qué quedaron: entregadas, en curso o devueltas. `En curso` son las ventas que todavía no terminan.
- **Ventas por mes**, hasta 12 meses.
- **Organigrama:** el mentor, su tienda de mentoría, sus estudiantes y sus tiendas propias.
- **Estudiantes y sus tiendas:** al tocar una tienda, el resumen muestra solo sus cifras.

El mentor **nunca** ve dinero, saldos, correos, teléfonos ni datos de clientes finales. La respuesta se arma con una lista cerrada de campos y una prueba exige ese conjunto exacto.

## Puesta en marcha por entorno

1. Terraform `environments/<entorno>/mentorias`: lambda, rutas, alarmas y rol de despliegue.
2. Publicar el API Gateway (`create-deployment`) **antes** del despliegue: la prueba de humo espera 401 y, sin publicar, la ruta responde 403.
3. Pipeline `Lambdas-Mentorias-CD-PreProd` o `Lambdas-Mentorias-CD-Prod`.
4. Índices únicos de las colecciones y registros de menú (`Modulo`) con el rol `Mentor`.
5. Confirmar el correo de suscripción a las alarmas.

**Comprobación:** `GET /mentorias/mentores` sin token debe responder 401. Un 502 indica que la lambda todavía tiene el código inicial de Terraform.

**Reversión:** pasar el mentor a INACTIVO detiene sus pagos nuevos sin tocar código.
