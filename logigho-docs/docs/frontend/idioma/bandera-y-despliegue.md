# Bandera y despliegue

## La bandera `selectorIdiomaActivo`

Vive en los archivos de entorno (`SitioLogiGho/src/environments/`) y se pasa a `provideIdioma(environment.selectorIdiomaActivo)` en `app.config.ts`.

| Entorno | Archivo | Valor hoy |
|---|---|---|
| Producción (y `ng serve` por defecto) | `environment.ts` | `true` (desde PR 846, 2026-12-02) |
| PreProd | `environment.preprod.ts` | `true` |

Con la bandera **apagada** (`false`):

- El idioma queda fijo en `es`.
- No se lee `localStorage['lg-idioma']` ni el idioma del navegador.
- El selector no se pinta (`app-selector-idioma` no muestra nada).
- `IdiomaService.cambiar()` no hace nada y no se escucha el evento `storage`.
- `pt` y `en` no se cargan.
- Transloco sigue activo con el chunk `es`.

## Cómo apagar en emergencia

1. Crea una rama `fix/*` desde `main`.
2. En `SitioLogiGho/src/environments/environment.ts` cambia `selectorIdiomaActivo: true` a `false`.
3. Actualiza `environment.spec.ts` (ver abajo) para que la prueba coincida.
4. Abre PR. El merge y el despliegue los hace Iker.

Resultado: producción vuelve a español fijo, sin selector, sin pedir `pt` ni `en`. No hay cambios de API ni de BD, así que no hace falta nada más.

!!! tip "Reversión total"
    Si el problema fuera la infraestructura de idioma y no solo el selector, la spec 040 prevé revertir el PR completo.

## Historial de despliegue

| PR | Fecha | Qué |
|---|---|---|
| 838 | 2026-12-01/02 | Infraestructura, selector y migración de textos, en `preprod` |
| 841 | 2026-12-02 | Release a producción con la bandera apagada |
| 846 | 2026-12-02 | Bandera encendida en producción; selector separado del botón de Experiencia en cabecera |

Detalle en el [changelog](../../changelog/idioma-2026-12.md).

## Separación de la cabecera

PR 846 agregó `margin-inline-end` al selector en:

- `default-header.component.scss` (cabecera clásica),
- `cabecera-aurora.component.scss` (cabecera Aurora).

## Alerta: `environment.spec.ts` desactualizado

!!! warning "Discrepancia observada (origin/preprod)"
    `SitioLogiGho/src/environments/environment.spec.ts` todavía contiene:

    ```ts
    it('selector de idioma (spec 040): apagado en producción, encendido en preprod', () => {
      expect(produccion.selectorIdiomaActivo).toBeFalse();
      expect(preprod.selectorIdiomaActivo).toBeTrue();
    });
    ```

    Con `selectorIdiomaActivo: true` en `environment.ts`, esa prueba falla. El commit `484e0d99` (PR 846) no tocó la spec. Hay que actualizarla (esperar `true` en producción) o decidir si la regla "producción apagada" sigue vigente.

    Se anota aquí como discrepancia de evidencia. No se verificó la corrida de CI.
    **Corrección en curso (2026-12-02):** la spec pasa a esperar `toBeTrue()` en producción y preprod, en la rama `feature/2026-12-02-logi-connect-idioma`.

## Antes de encender o apagar

- Confirma que `npm run test:i18n` está en verde.
- Confirma en `logigho.com/app/login` que el selector aparece (o desaparece) y que los textos cambian.
- No toques la bandera de otros entornos sin instrucción de Iker.
