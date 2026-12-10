---

## Autor: Yadilton Torres

Fecha creacion: 2026-12-10  
Estado: activo  
Tipo: utilidad compartida

# Utilidad: Logos y tarjeta de cada banco

**Ubicación:** `src/app/shared/utils/logos-bancos.ts`  
**Pruebas:** `logos-bancos.spec.ts` (3)  
**Dónde se usa:** [Mi perfil](../views/tienda/perfil/perfil.md#cuentas-bancarias) y [Panel comercial](../views/comercial/panel-comercial/panel-comercial.md#cuentas-bancarias)

---

## ¿Qué hace?

Da el logo, el color y el estilo de tarjeta de cada banco a partir de su nombre. Encuentra el banco aunque venga escrito distinto (sin tildes, en minúscula y sin espacios de más).

---

## Funciones

| Función | Devuelve |
| --- | --- |
| `logoBanco(nombre)` | Ruta del logo, o `''` si no hay |
| `logoBlancoEnOscuro(nombre)` | `true` si el logo es oscuro de un solo color: en modo oscuro se pinta en blanco (clase `logo-blanco-en-oscuro`) |
| `colorBanco(nombre)` | Color del banco para el cuadro con iniciales; azul de la plataforma si no se conoce |
| `inicialesBanco(nombre)` | Hasta dos iniciales, sin contar la palabra «Banco» |
| `tarjetaBanco(nombre)` | Cómo se ve la tarjeta del banco en la ventana de detalle: `{ fondo, acento, patron }` |

---

## Tarjeta por banco

`patron` es el dibujo de fondo: `circulos`, `franjas` u `ondas`. Se pinta con `data-patron` en la tarjeta.

| Banco | Fondo | Acento | Dibujo |
| --- | --- | --- | --- |
| Bancolombia | `#1f1f1f` | `#fdda24` | franjas |
| Davivienda | `#b30d16` | `#ff5a5f` | círculos |
| Daviplata | `#b30d16` | `#ff5a5f` | ondas |
| BBVA | `#072146` | `#1973b8` | ondas |
| Banco de Bogotá | `#00336a` | `#e4002b` | franjas |
| Nequi | `#200020` | `#e5007e` | ondas |
| Nubank | `#5b0794` | `#c77dff` | círculos |
| Otro banco | Su color, o `#1e40af` | blanco | círculos |

El logo va sobre una **placa blanca** dentro de la tarjeta, así se ve en modo claro y oscuro.

---

## Historial de cambios

| Fecha | Autor | Cambio |
| --- | --- | --- |
| 2026-12-10 | Yadilton Torres | `tarjetaBanco` y estilos de tarjeta por banco; se conserva `blancoEnOscuro`, que vino de `main` |
