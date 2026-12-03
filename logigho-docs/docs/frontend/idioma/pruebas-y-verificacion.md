# Pruebas y verificación

Rutas relativas a `SitioLogiGho/`.

## `npm run test:i18n`

Corre `scripts/verificar-i18n.mjs`. Solo usa Node, sin dependencias. Sale con código 1 y lista cada problema.

| Regla | Qué revisa |
|---|---|
| P1 | `es`, `pt` y `en` de cada diccionario (raíz y cada scope) tienen el mismo árbol de claves y JSON válido |
| P2 | Ningún valor vacío ni que no sea texto |
| P3 | Mismos parámetros `{{x}}` y mismas variables ICU en los tres idiomas |
| P4 | Las palabras clave ICU (`plural`, `select`, `other`...) no se traducen |
| P5 | Cada scope está en `core/idioma/diccionarios.ts` y su `es` en `src/i18n/es-pruebas.ts` |
| P6 | Glosario prohibido (`src/i18n/glosario-prohibido.json`) |
| P7 | Nombres de scope en minúsculas y sin guiones |
| P8 | En un scope por partes, ninguna clave de primer nivel se repite entre partes |

Salida correcta (formato del script):

```text
i18n: sin problemas (P1-P8). N scope(s), M clave(s) por idioma.
```

Salida con error (ejemplo del formato):

```text
i18n: 1 problema(s)
  P1 tienda/a/pt: falta la clave tienda.nueva.titulo
```

Córrelo siempre que toques `src/i18n/` o `diccionarios.ts`.

## Pruebas unitarias

- `src/test.ts` precarga todos los diccionarios `es` de forma síncrona con `TranslocoTestingModule` (`DICCIONARIOS_ES_PRUEBAS` de `src/i18n/es-pruebas.ts`), idioma `es`, `fallbackLang: 'es'`.
- También registra `provideTranslocoMessageformat()` y `TranspiladorIdioma`, igual que la app. Los plurales ICU se ven igual en las pruebas.
- Por eso las specs existentes ven el mismo texto de siempre y **no hubo que cambiarlas**.
- Specs propias del idioma en `src/app/core/idioma/`: `idioma.service.spec.ts`, `formato.service.spec.ts`, `etiqueta.pipe.spec.ts`, `transpilador-idioma.spec.ts`, `datepicker-idioma.spec.ts`; y la del selector en `shared/components/selector-idioma/selector-idioma.component.spec.ts`.
- Un scope nuevo **debe** sumarse a `es-pruebas.ts`. Si no, las specs de ese componente ven claves.

Comandos del `package.json`:

| Comando | Para qué |
|---|---|
| `npm run test:i18n` | Revisar diccionarios |
| `npm test` (`ng test`) | Todas las specs |
| `npm run test:criticos` | Subconjunto crítico (dominio, Logi Connect, cobro de servicios, desembolso, novedades, etc.). Corre `ChromeHeadlessCI` sin watch |

!!! note
    `test:criticos` incluye `src/app/**/logi-connect/**/*.spec.ts`, así que cubre los textos de Logi Connect.

## Probar en local

`environment.ts` es el de producción **y** el de `ng serve` por defecto. Hoy tiene la bandera encendida (ver [Bandera y despliegue](bandera-y-despliegue.md)). Para probar con la configuración de PreProd:

```powershell
cd "Angular SitioLogiGho\SitioLogiGho"
ng serve --configuration preprod
```

Verifica:

1. El selector aparece en login y en la cabecera.
2. Al elegir `pt` o `en`, cambian los textos sin recargar.
3. En `es` todo se ve como antes.
4. Un aviso Swal en `en` sale traducido (no una clave).
5. Abre una segunda pestaña, cambia el idioma en una y comprueba que la otra la sigue.
6. Recarga: el idioma elegido se mantiene (`lg-idioma` en `localStorage`).
7. Una pantalla de otra área carga su scope sin mostrar claves.

Para ver claves faltantes, usa modo desarrollo: `logMissingKey` escribe en consola.

## Antes de abrir el PR

- [ ] `npm run test:i18n` en verde.
- [ ] `ng test` / `npm run test:criticos` en verde.
- [ ] Revisión manual en `es`, `pt` y `en`.
- [ ] Ningún valor de contrato traducido (revisa comparaciones y `[value]`).
