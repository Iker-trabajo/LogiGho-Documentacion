# Gestión de novedades (spec 055)

Un solo solucionador de novedades para integradores y para la plataforma. Fecha: 2026-12-16. Contrato público: [Novedades](../../api/publica/novedades.md).

## Dónde vive

| Pieza | Ubicación |
|---|---|
| Reglas (tipos, longitudes, nuevo destino) | `Logigho.Guias.Dominio/Novedades/` |
| Casos de uso `ConsultarNovedad` y `GestionarNovedad` | `Logigho.Guias.Aplicacion/CasosUso/` |
| Adaptador de Envía (consulta y gestión) | `Logigho.Guias.Infraestructura/Transportadoras/Envia/` |
| Puerta del integrador | `ApiLambdaGuias`: `GET /v1/pedidos/{id}/novedad`, `POST /v1/pedidos/{id}/novedad/gestiones` |
| Puerta de la plataforma | `ApiLambdaPortal`: `GET /portal/v1/novedades/{guia}`, `POST /portal/v1/novedades/{guia}/gestiones` (token Cognito del usuario) |
| Cierre de gestiones sin respuesta | Reconciliador (`ApiLambdaGuiasWorker`, cada 5 min) |

Las dos puertas solo traducen HTTP y deciden **quién** llama y **qué tiendas** puede tocar. La regla vive una vez. No hay lambda en `Lambdas_NET_LogiGho`.

```mermaid
flowchart LR
  I[Integrador] -->|OAuth + novedades:gestionar| A[ApiLambdaGuias /v1]
  P[Plataforma: vista Novedades] -->|Token Cognito| B[ApiLambdaPortal /portal/v1]
  A --> C[GestionarNovedad]
  B --> C
  C --> D[(PedidosInter)]
  C --> E[(ApiGestionesNovedad)]
  C --> F[Adaptador por transportadora]
  F -->|POST GestionaNovedadenGuias| G[Envía]
```

## Quién puede gestionar

- **Integrador:** las guías cuya `PedidosInter.Idtienda` esté en `ApiClientes.Tiendas`.
- **Plataforma:** quien tenga un rol del módulo `/app/logistica/novedades` (colección `Modulo`) y la tienda asignada en `Users.tiendas`. Con `Todas` o un rol de administración del portal, todas las tiendas. Un nombre de tienda ambiguo no da acceso (fail-closed).
- Una guía ajena responde igual que una inexistente (`404`).

## Encender una transportadora

1. Su adaptador implementa `IConsultorNovedadTransportadora` y `IGestorNovedadTransportadora`, y se registra en su `*Registro.cs`.
2. En `ApiReglasTransportadora`, su documento lleva `GestionNovedadExterna: true` y, si aplica, `CodigosNovedadExigenDestino`.

Sin el flag, solo se acepta `comentario` y queda `Registrada` en LogiGho, sin llamar a nadie.

## Envía

- Consulta: `GET {URL_SERVICIO_CONSULTA_ENVIA}/ConsultaGuia/{12 dígitos}`. La novedad vigente es la última de `novedad[]` con `fecha_solucion` vacía.
- Gestión: `POST {URL_SERVICIO_CONSULTA_ENVIA}/GestionaNovedadenGuias/`, Basic con `HEADER_AUTH_ENVIA`. Solo existe en **producción**.
- Ronda 3 (2026-12-17): el GET devuelve `destinoPedido` (de `PedidosInter.NombreCompleto`, `Direccion`, `Ciudad`, `Telefono`; la ciudad se resuelve a DANE 8 por `CiudadesInter.NombreCorto` si hay una sola coincidencia, porque así la escribe la plataforma para Inter, Envía y D2E). `ValidadorGestionNovedad.MensajeSiExigeDestino` ya no exige destino a la `devolucion` (hipótesis por confirmar con Envía). El front muestra 3 opciones y traduce «Reintentar · otra dirección» a `redireccion`.
- Mapeo: `comentario` → `essolucion 0` con `tipocategoria "0"` (Envía lo exige aunque el ejemplo del PDF lo omite: sin él responde 400 «TipoCategoria debe ser 0…», visto en PreProd 2026-12-17); `reintento` / `devolucion` / `redireccion` → `essolucion 1` con `tipocategoria` `"0"` / `"1"` / `"2"`; solución sin comentario → texto por defecto del dominio (`ValidadorGestionNovedad.ComentarioPorDefecto*`); `fecha_cita` `dd/MM/yyyy`; `nueva_ciudad` DANE de 5 si el de 8 termina en `000`.
- Respuesta: `AUTHORIZED` = aceptada; `FAILED` = rechazada con `status_message`; error de red, 5xx o timeout = rechazada por «no respondió». Sin reintento automático.

## Datos

- `ApiGestionesNovedad`: una por gestión, con estado `Enviando`, `Aceptada`, `Rechazada` o `Registrada`. Índices: `ClaveUnica` («origen|actor|clave», único y disperso, solo con clave: DocumentDB no tiene índices parciales), `{Guia, CreadaEn}` y `{Estado, CreadaEn}`.
- `PedidosInter`: al aceptar o registrar, `$set` de `Estado Novedad = "Gestionada"` y `Gestion Novedad` (los mismos campos del modal antiguo de la plataforma).
- Comentario, contacto y nuevo destino nunca van a los logs.

## Variables

| Variable | Dónde | Para qué |
|---|---|---|
| `URL_SERVICIO_CONSULTA_ENVIA` | API y portal | Base de consulta y gestión de Envía |
| `HEADER_AUTH_ENVIA` (AES) | API y portal | Credencial Basic de Envía |
| `MINUTOS_CIERRE_GESTION_NOVEDAD` | Worker (reconciliador) | Minutos para cerrar una gestión `Enviando` (por defecto 10) |

## Despliegue

1. Terraform `modules/guias-api`: scope `novedades:gestionar` y las dos rutas. En prod, `create-deployment` en el REST público.
2. Índices de `ApiGestionesNovedad` en prod.
3. Claves de Envía también en `ApiLambdaPortal`: grupo `OPC_NOVEDADES_PORTAL` de `pipelines/plataforma-publica/plantillas/claves.yml` (mismo variable group de la API). El portal no guarda trazas en S3 (no tiene permiso); la API sí.
4. CD de la API con el portal, y CD del front.
5. `ApiReglasTransportadora` de Envía: `GestionNovedadExterna: true`.
6. Primera prueba real: un `comentario` sobre una guía elegida.
