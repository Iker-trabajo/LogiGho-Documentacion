---

## Autor: Yadilton Torres

Fecha creacion: 2026-11-06
Estado: desarrollo
Tipo: componente

# Componente: Mapa "La Red" (escena WebGL)

**Selector:** — (clases TypeScript, sin Angular)  
**Ubicación:** `src/app/views/pages/registro/la-red/scene` y `la-red/host`  
**Acceso:** Público (lo usan el [registro](registro.md) y el [inicio de sesión](../../../components/login.md))

---

## ¿Qué hace?

Dibuja el mapa de Colombia en 3D con Three.js: los 1.103 municipios como puntos, las rutas entre ciudades, camiones, aviones y barcos en movimiento, la silueta del país, los ríos y los países vecinos. Reacciona a lo que la persona hace en el formulario y sirve de fondo vivo del login. Tiene dos paletas, noche y día, y cambia en vivo con el [interruptor de tema](../../../modo-claro-la-red.md). Si el equipo no aguanta WebGL, se cambia solo por un mapa SVG (`PosterMap`).

---

## Piezas

| Pieza | Archivo | Para qué |
|---|---|---|
| `MapaLaRed` | `host/MapaLaRed.ts` | Punto de entrada: decide WebGL o póster, carga la escena de forma diferida y maneja el mouse (ciudades, países vecinos, sello "Próximamente") |
| `NetworkScene` | `scene/NetworkScene.ts` | La escena: cámara, capas, la API `NetworkSceneApi` (`scene/types.ts`) y el cambio de paleta al cambiar el tema |
| `Choreographer` | `host/choreography.ts` | Traduce los eventos del formulario en llamadas a la escena y repite lo ya respondido si la escena carga tarde |
| `Points`, `Routes`, `Trucks`, `Borders`, `Labels`, `UserNode` | `scene/*.ts` + `shaders/*.glsl` | Municipios, rutas con pulso, vehículos, silueta/ríos, etiquetas y el punto de la persona |
| `Contexto` | `scene/Contexto.ts` | Países vecinos y mares; aperturas, puntos que laten, líneas al pasar el mouse y viaje del cometa (`DURACION_VIAJE = 0.4` s) |
| `QualityGovernor` | `scene/QualityGovernor.ts` | Mide los cuadros por segundo y baja la calidad por niveles (resolución, brillo, ondas) hasta pasar al póster |
| `PackageView` | `host/PackageView.ts` | La caja que se arma con las respuestas y vuela al punto al enviar |
| `PosterMap` | `fallback/PosterMap.ts` | Mapa SVG equivalente, sin WebGL |

Los datos salen de `assets/la-red/data` (`municipios.bin`, `borders.bin`, `vecinos.json`, `mar.json`) y se proyectan con `scene/projection.ts` (1 unidad = alto de la Colombia continental).

---

## API de la escena

| Método | Lo llama | Efecto |
|---|---|---|
| `spawnNode(label)` | Nombre | Aparece el punto de la persona |
| `moveNodeTo(code)` | Clic en un municipio del mapa | El punto viaja al municipio y la cámara se acerca |
| `verifyNode()` | Correo válido | Arco de verificación |
| `emitSignal()` | Teléfono | Onda desde el punto |
| `igniteRoutes(nivel)` | Cuándo empieza / éxito | Enciende las rutas (0 a 3) |
| `finalWave()` / `playLaunch()` | Envío, confirmación, login | Onda final y salida de camiones |
| `vecinoEn()`, `resaltarVecino()`, `viajarAVecino()` | Mouse sobre el mapa | Países vecinos |
| `setQuality(tier)` / `setReducedMotion(on)` | Regulador / preferencias | Calidad y movimiento |

---

## Modo claro («Papel cartográfico»)

De noche el mapa es **luz sobre azul marino**: las capas suman brillo (mezcla aditiva). De día es **el mismo mapa impreso**: tinta sobre papel. La escena trae su propia paleta de día; el lienzo no lleva filtros CSS.

| Pieza | Dónde | Qué hace |
|---|---|---|
| Paleta viva | `scene/constants.ts` → `COLORS` | Los materiales usan **los mismos** objetos `Color` (no copias). Cambiar el valor cambia todo el mapa en el siguiente cuadro, sin recrear nada |
| Paletas | `PALETA_NOCHE` (los valores de `COLORS` al cargar) y `PALETA_DIA` | `aplicarPaletaMapa(dia)` copia una u otra en `COLORS`. La de día se carga tal cual (`LinearSRGBColorSpace`) para que el mapa muestre el hex exacto |
| Interruptor de los shaders | `U_DIA` (uniform `uDia`, compartido) | 0 = noche, 1 = día. Cada shader tiene su rama de día; la de noche no cambia |
| Mezcla | `setModo(dia)` en `Points`, `Routes`, `Comet` y `UserNode` | De día pasan de aditiva a `NormalBlending` con alfa premultiplicado («pintar encima») |
| Tema de la página | `NetworkScene.aplicarModo()` | Lee `data-lg-modo` de `<html>` al montar y lo sigue con un `MutationObserver`; se desconecta en `destroy()` |

**Paleta de día:**

| Capa | Color | Cómo se ve |
|---|---|---|
| Mar (fondo CSS) | `#e6edf4` con retícula de tinta | Gris azulado de papel; las auroras de color se apagan |
| Tierra | `#fffdf8` | Colombia en blanco cálido casi opaco, con una sombra suave debajo (`drop-shadow`, solo con rendimiento completo) |
| Costa, fronteras y retícula | `#1d3557` | Línea navy nítida con sombra corta; el pulso lento la tiñe de naranja |
| Departamentos y carreteras | `#1d3557` a baja opacidad | Líneas finas y trazos grises muy tenues |
| Ríos | `#2b7bbf` | Azul tinta fino |
| Municipios | `#2c4a73`; centros y activos `#e8590c` | Puntos de tinta con borde limpio, sin núcleo blanco |
| Rutas | Rojo `#c8102e` → naranja `#e8590c` | Línea fina y firme; el paquete que viaja es un tramo rojo más grueso que marca la dirección |
| Vehículos | Caja `#ffffff`, cabina de la persona naranja | Contorno fino de tinta y sombra corta; sin luces ni destellos |
| Estelas | Tinta | Avión: línea discontinua fina; barco: dos líneas azules de espuma; camión de fondo: sin estela |
| Verificado | `#047857` | Verde con contraste AA sobre blanco |

El póster SVG (`PosterMap`) sigue siendo una imagen de noche: en claro se invierte con `filter: invert(1) hue-rotate(180deg)`.

---

## Rendimiento

- **Fuera de la zona de Angular:** la escena corre con `NgZone.runOutsideAngular`.
- **Regulador de calidad:** baja por niveles (`high` → `mid` → `low` → `poster`), y un nivel que falla no se vuelve a intentar en la visita. Con `?fps=1` se ve un medidor, y `?quality=` / `?nivel=` fijan el nivel para pruebas.
- **Clases para equipos lentos:** el fondo (`.lared-app[data-nivel]`) quita el vidrio, la luz del borde de la tarjeta y las animaciones de la caja.
- **En celular:** las luces del fondo (`.lared-map::before/::after`) dejan de animarse.
- **Vuelo de la caja:** usa solo `transform` y `opacity`, y pausa las sombras y las animaciones internas mientras vuela.

---

## Historial de cambios

| Fecha | Autor | Cambio |
| --- | --- | --- |
| 2026-11-03 | Yadilton Torres | Escena "La Red" con municipios, rutas, vehículos, vecinos y regulador de calidad. |
| 2026-11-06 | Yadilton Torres | Vecinos con "Síguenos en redes" (hace parpadear el enlace del pie), viaje del cometa de 0,4 s, vuelo de la caja en arco suave y luces fijas en celular. |
| 2026-12-15 | Yadilton Torres | Paleta de día propia («Papel cartográfico») con `aplicarPaletaMapa` y `U_DIA`; reemplaza la mezcla y los filtros CSS sobre el lienzo. El punto ya no viaja con la ciudad del registro: solo con el clic en un municipio. |

---

## Observaciones

- **Comentarios en los `.glsl`:** solo en ASCII. Algunos drivers fallan con tildes en los shaders.
- **Pruebas:** la escena no tiene pruebas de dibujo (es WebGL). Sí las tienen `Contexto` y `QualityGovernor`. Las dos paletas se revisaron a ojo en escritorio (1440 × 860) y celular (375 × 812).
- **Colores nuevos del mapa:** se agregan en `COLORS` **y** en `PALETA_DIA` (el tipo `Record` obliga a tener los dos). Un material no debe hacer `.clone()` del color: perdería el cambio de tema.
