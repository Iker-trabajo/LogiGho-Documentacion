# Cómo extender Logi Connect

Reglas del equipo: front en rama `feature/*` con push; **el PR a `preprod` lo abre Iker cuando valida en localhost**. A `main` solo desde `preprod` o `hotfix/*`. Merge no-FF. Para diseño, animación y móvil, cargar las skills de frontend. Backend primero: se despliega antes que el front.

## Agregar una pantalla

1. Crea el componente standalone en `views/logi-connect/pantallas/<nombre>/` (`OnPush`).
2. Registra la ruta en `views/logi-connect/routes.ts` con `loadComponent` y `data: { title }`.
3. Agrega el ítem en `navegacion.ts` (grupo, etiqueta, ruta, icono). Si depende del backend, usa `capacidad`.
4. Obtén los datos **solo por puertos** y `LogiConnectStore`. Nunca llames a `PortalHttp` desde la pantalla.
5. Todo lo que lista, pagina.
6. Textos para una persona, sin términos técnicos. Si es un error nuevo, agrégalo a `contenido/errores-humanos.ts`.

## Agregar una operación al backend

1. **Dominio.** Define el modelo en `dominio/modelos.ts`.
2. **Puerto.** Agrega el método a la interfaz en `puertos/puertos.ts`.
3. **Adaptador HTTP.** Impleméntalo en `adaptadores/http/adaptadores-http.ts` con `this.portal.get/post/put/patch`. Rutas relativas a `/portal/v1`.
4. **Adaptador simulado.** Implementa lo mismo en `adaptadores/simulado/adaptadores-simulados.ts`, o `AdminSolicitudesReales` fallará al compilar.
5. **Mapeo.** Si el backend devuelve algo distinto del modelo, crea una función de mapeo (como `mapeo-cupo-tienda.ts`).
6. **Spec.** Cubre el contrato HTTP, las reglas y el store.

## Rutas nuevas del backend

Si el backend aún no publica la ruta, el adaptador HTTP usa `pendiente('POST', '/portal/v1/...')` y una bandera en `capacidades-portal.ts` oculta el botón. Cuando el backend la publique, se cambia el adaptador y la bandera a `true`.

## Agregar un puerto nuevo

1. `InjectionToken` y la interfaz en `puertos.ts`.
2. Clave en `ClaveParteLogiConnect` (`dominio/partes.ts`).
3. Adaptadores HTTP y simulado.
4. Registro en `provideLogiConnect()` con `elegir(...)`.

## Roles

Las constantes están en `core/domain/roles.ts`. Cambiar quién ve algo en la UI **no** cambia la autorización: hay que cambiar también el backend (`Logigho.Portal.Dominio/Roles.cs`). Mantén ambos lados espejados.

## Contenido para humanos e IA

`core/logi-connect/contenido/` alimenta la pantalla Documentación y la página pública `/developers`: guía, OpenAPI, Postman, prompts y archivos `llms`. Si cambia el contrato del API (por ejemplo `GET /v1/cupo`), actualiza `openapi.ts`, `postman.ts`, `documentacion-ia.ts` y `prompts-ia.ts`. Así el cliente no copia un contrato viejo.

## Probar

```powershell
cd "C:\Users\Iker\Desktop\Logigho-repos\Angular SitioLogiGho\SitioLogiGho"
npx ng test --include "src/app/core/logi-connect/**/*.spec.ts" --watch=false
```

**Observado (`SitioLogiGho/package.json`):** `npm run test:criticos` corre las specs de `**/logi-connect/**` junto con dominio, cobro y billetera; bloquea el PR.

Con `environment.logiConnect.simulado = true` puedes trabajar sin backend. No lo publiques así. Para ver estados (cliente nuevo, tope lleno, cupo bajo) usa los perfiles de demostración de `adaptadores/simulado/perfiles-demo.ts`. En local, con backend real, usa el stack Docker del API ([Pruebas](../../backend/api-publica/pruebas.md#stack-local-con-docker)).

## Lo que no se hace

- No guardar secretos ni llaves del cliente. El secreto se ve una vez y no se guarda.
- No escribir datos personales en logs ni en reportes de soporte.
- No cambiar el contrato HTTP sin actualizar el backend y su documentación.
- No tocar `core/domain/**` ni dinero heredado (cobro de servicios, saldo de billetera) sin pruebas: son críticos según el mapa de testing.

## Discrepancias

- El número de specs (40) y la propuesta de pipeline bloqueante vienen del mapa de testing del 2026-12-01; no se verificó el pipeline del front.
