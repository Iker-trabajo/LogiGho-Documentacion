# Mentorías

Un **mentor** trae vendedores (sus **estudiantes**) a LogiGho y gana una comisión por cada guía **entregada** de las tiendas de sus estudiantes. La comisión la asume LogiGho: la tienda del estudiante no paga nada.

!!! warning "Estado al 2026-12-28"
    El código está en la rama de liberación y se está probando en PreProd. **Aún no está en producción.** El vínculo automático por link está construido y sin desplegar. El paso de los referidos antiguos a mentoría es una entrega siguiente.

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
    A[Comercial crea el mentor] --> A2[Rol Mentor y aviso en la campana]
    A2 --> B[Controller define la comisión]
    B --> B2[Correo de bienvenida con link y comisión]
    B2 --> C[Estudiantes se registran con el link]
    C --> C2[Cada 15 min se vinculan ellos y sus tiendas nuevas]
    C2 --> D[La tienda despacha y la guía se entrega]
    D --> E[Liquidaciones paga a la tienda de mentoría]
    D --> F[Resumen mensual de pedidos]
    F --> G[El mentor ve sus conteos en Mi mentoría]
```

## Avisos al mentor

- **Al crearlo:** se le suma el rol `Mentor` sin tocar los demás y recibe una notificación en la campana. No lleva montos. Si tenía la sesión abierta, debe volver a entrar para ver «Mi mentoría».
- **Al fijar su comisión por primera vez:** recibe **un solo** correo con su link y lo que gana. Los cambios siguientes no mandan correo.
- Si el correo falla, la comisión queda guardada y la pantalla lo dice. Guardarla de nuevo lo reintenta.

## Vínculo automático por link

El link es `https://www.logigho.com/app/registro?mentor=CODIGO`. El registro guarda el código en el usuario y un reloj (EventBridge, cada 15 minutos) invoca la misma lambda, que:

1. Vincula como estudiante a quien tenga el código de un mentor **activo**.
2. Asigna a ese mentor las tiendas que el estudiante haya creado **después** de su alta. Aplica también a los estudiantes agregados a mano.

Una asignación empieza a pagar comisión, así que ante la duda no asigna y la tienda queda como «Asignable» para que decida una persona:

| No se asigna sola | Por qué |
|---|---|
| Tienda anterior al alta del estudiante | No la trajo el mentor |
| Compartida con alguien que no es estudiante de ese mentor | No es claro de quién es |
| Quitada antes por un administrador | Se respeta su decisión |
| Con referido activo, de mentoría o con nombre repetido | Regla de asignación |

Tampoco se vuelve a vincular a un estudiante que un administrador quitó. Un código mal escrito se ignora y el registro sigue normal.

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
| `GET /mentorias/mi-organigrama/ganancias` | Mentor |

Las listas paginan con `pagina` y `tamano` (20 por defecto, máximo 100). Los errores responden `{ "error": "codigo", "mensaje": "texto" }`.

## Datos

| Colección | Contenido |
|---|---|
| `Mentores` | Mentor, tienda que cobra, código del link, comisión y estado |
| `MentoriaEstudiantes` | Qué usuario es estudiante de qué mentor |
| `MentoriaAsignaciones` | Tiendas vigentes. Es lo que lee liquidaciones |
| `MentoriaHistorial` | Cada cambio, con quién y cuándo. Solo se agregan registros |

Los conteos del mentor salen de `ResumenMensualPedidos`, que ya viene sumado por tienda y mes. `ventas` son los pedidos **no anulados**.

La ganancia del mentor sale de `LiquidacionesLogigho` (solo los registros con su `IdMentor`), sumada por mes de liquidación. Necesita el índice `ix_IdMentor` creado antes de desplegar.

## Pantallas

### Administración → Mentorías

Lista de mentores con su comisión, estudiantes y tiendas. Un mentor sin comisión aparece marcado, porque no cobra hasta que se defina. El panel **Estudiantes** muestra las tiendas de cada uno y explica por qué una no se puede asignar: referido activo, otro mentor o nombre ambiguo. **Historial** lista cada cambio.

Para crear un mentor, su tienda de mentoría debe existir antes y ser de tipo `Mentoria`.

### Mi mentoría

- **Tu red:** el mentor en el centro y sus estudiantes alrededor. Quien más vende se ve más grande y más cerca. Tocar a un estudiante muestra sus cifras; tocar el centro vuelve a toda la red. El «+» abre una tarjeta con el enlace para invitar.
- **Tu equipo:** los tres estudiantes que más venden en el periodo.
- **Periodo:** este mes, 3, 6 o 12 meses, o «Ver todo» (hasta 5 años).
- **Tu ganancia:** lo que se le ha liquidado por la mentoría en el periodo. Siempre llega oculta y se consulta solo al tocar el ojo.
- **Mes a mes** y **Quién mueve tu red:** cada estudiante se abre en el resumen de sus tiendas.

El único dinero que ve el mentor es **su propia comisión**. **Nunca** ve recaudos, fletes, saldos, correos, teléfonos ni datos de clientes finales de sus estudiantes. La respuesta se arma con una lista cerrada de campos y una prueba exige ese conjunto exacto.

## Puesta en marcha por entorno

1. Terraform `environments/<entorno>/mentorias`: lambda, rutas, alarmas, reloj de vínculo y rol de despliegue. El grupo de variables del pipeline necesita `RESEND_API_KEY` (cifrada): sin ella el despliegue se detiene.
2. Publicar el API Gateway (`create-deployment`) **antes** del despliegue: la prueba de humo espera 401 y, sin publicar, la ruta responde 403.
3. Pipeline `Lambdas-Mentorias-CD-PreProd` o `Lambdas-Mentorias-CD-Prod`.
4. Índices de las colecciones (incluidos `Users.codigoMentor` y `LiquidacionesLogigho.IdMentor`) y registros de menú (`Modulo`) con el rol `Mentor`. Van **antes** del despliegue de la lambda.
5. Confirmar el correo de suscripción a las alarmas.

**Comprobación:** `GET /mentorias/mentores` sin token debe responder 401. Un 502 indica que la lambda todavía tiene el código inicial de Terraform.

**Reversión:** pasar el mentor a INACTIVO detiene sus pagos nuevos sin tocar código.
