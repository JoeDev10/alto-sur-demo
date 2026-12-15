# Alto Sur Propiedades · Web demo con recorrido 3D (MJR Digital)

Archivo para seguir este proyecto en Claude Code. Está escrito para que se lo pases tal cual.

---

## 1. Prompt para pegarle a Claude Code

Abrí Claude Code en la carpeta donde descomprimiste el zip y pegale esto:

```
Estoy continuando un proyecto. Leé HANDOFF.md completo antes de tocar nada:
ahí está qué es la web, cómo está armada y qué falta.

Contexto: soy Joe, de MJR Digital (agencia de automatización con IA en zona sur
de Buenos Aires). Esta es una web demo de inmobiliaria ficticia ("Alto Sur
Propiedades") con una casa en 3D que se recorre en el navegador. La usamos para
mostrarle a inmobiliarias lo que podemos hacer. No sé programar todo esto por mi
cuenta: explicame en español argentino, simple, qué vas a cambiar antes de
hacerlo y probalo en el navegador después de cada cambio.

Reglas:
- Todo sigue en un solo index.html, sin build (HTML + CSS + JS, Three.js por CDN).
- Se publica en GitHub Pages (no Vercel).
- Tiene que andar bien en celular.
- No borres funciones que ya andan (maqueta, caminar, puntos de interés,
  día/tarde/noche, galería, chat de WhatsApp, buscador).

Primera tarea: [escribí acá lo que quieras hacer, por ejemplo:
"publicala en GitHub Pages en el repo JoeDev10/alto-sur-demo" o
"cambiá el nombre de la inmobiliaria por X y el teléfono por Y"].
```

---

## 2. Qué es

- Web de una inmobiliaria **inventada**: "Alto Sur Propiedades", zona sur (Hudson, Berazategui, Quilmes, Bernal).
- La hizo MJR Digital como demo para que **Nat la presente el 16/12/2026** en una reunión con una inmobiliaria.
- Todo es de muestra: la inmobiliaria, la casa ("Casa con pileta en Barrio Los Álamos, Hudson, USD 245.000"), los precios, las expensas y "Mariana" (la corredora del chat). El pie de página lo aclara.
- Publicada hoy como página de claude.ai: https://claude.ai/artifact/RQehYvo4jthvAu66QzwS6b (privada: hay que compartirla desde Share para que otro la abra).

### Qué tiene la página (de arriba a abajo)

1. **Portada 3D**: la casa en maqueta (sin techo) girando sola, de tarde. Botones "Entrar a la casa" y "Ver la maqueta 3D".
2. **Recorrido 3D a pantalla completa**:
   - Modo **Maqueta**: girar, acercar, mover. Doble clic o doble toque en un ambiente entra caminando a ese punto.
   - Modo **Caminar**: primera persona. Compu: arrastrar para mirar, W A S D o flechas para moverse, Shift para correr, clic en el piso para ir ahí. Celular: arrastrar para mirar, joystick abajo a la izquierda, tocar el piso para ir ahí. Tiene colisiones (no atraviesa paredes ni muebles grandes).
   - 8 **puntos de interés** numerados (ventanal, isla, suite, bañera, galería, pileta, dormitorio 2, cochera). Al tocarlos aparece una tarjeta con "Ir ahí".
   - 8 **accesos rápidos** a ambientes abajo (Entrada, Living, Cocina, Suite, Dormitorio 2, Galería, Pileta, Jardín).
   - **Día / Tarde / Noche**: cambia cielo, sol, luces de adentro, luz de la pileta.
   - Esc o × para salir.
3. **Ficha de la propiedad**: galería con 5 imágenes que se **sacan del mismo modelo 3D al cargar la página** (no son fotos), precio, datos, características. Cada imagen tiene "Ver en 3D".
4. **Listado** con buscador (operación, zona, tipo, ambientes) y 8 propiedades de muestra con ilustraciones. La primera usa la vista aérea del 3D.
5. **Asistente de WhatsApp** (el gancho para vender el agente de MJR): un chat de prueba que arranca solo al llegar a la sección. Responde disponibilidad, crédito, expensas, manda el recorrido 3D y agenda una visita con fechas de los próximos días. Las respuestas están escritas a mano en el código (no hay IA conectada).
6. **Tasaciones**: formulario que solo muestra "recibimos tu pedido" (no manda nada a ningún lado).
7. Pie de página + botón flotante de WhatsApp (lleva al chat de prueba).

---

## 3. Archivos

```
index.html                     la web entera (HTML, CSS y JS)
img/                           fotos de Pexels comprimidas (grande y -sm para tarjetas)
vendor/three.module.min.js     Three.js 0.160.0 local
vendor/addons/controls/OrbitControls.js
README.md                      resumen y créditos de fotos
HANDOFF.md                     este archivo
```

Las texturas del 3D (madera, porcelanato, pasto, ladrillo, piedra, agua) se dibujan con código en el navegador.

### Librerías (todas por CDN, sin instalar nada)

- **Three.js 0.160.0** copiado en `vendor/` (ya no depende de un CDN), cargado con un `importmap` en el `<head>`.
- **OrbitControls** (de los ejemplos de Three.js 0.160.0), en `vendor/addons/`.
- Fuentes de Google Fonts: **Manrope** (títulos) e **Inter** (texto).
- Si el navegador no tiene WebGL o el CDN falla, se muestra una ilustración en vez del 3D.

---

## 4. Cómo verla en tu compu

Abrir el archivo con doble clic a veces falla por los módulos de JavaScript. Mejor con un servidor local, desde la carpeta:

```
npx serve .
```

o

```
python -m http.server 8000
```

y abrir la dirección que muestre (por ejemplo http://localhost:8000). Hace falta internet para que cargue Three.js.

---

## 5. Cómo está hecho el código (para Claude Code)

`index.html` tiene dos `<script>`:

**Script 1 (normal)**: todo lo que no es 3D.
- `PROPS`: las propiedades del listado (título, zona, tipo, operación, precio, ambientes, m², colores de la ilustración).
- `art(p)`: dibuja la ilustración SVG de cada tarjeta.
- `renderGrid()`: listado + filtros.
- Chat: objeto `A` con preguntas y respuestas, `SLOTS` con horarios de visita (se calculan desde la fecha de hoy), `startChat()`.
- Formulario de tasación y menú.

**Script 2 (`type="module"`)**: el 3D. Secciones marcadas con `/* ---------- ... ---------- */`:
- **renderer**: Three.js con sombras, ACES tone mapping. Las sombras se recalculan solo cuando cambia algo (`renderer.shadowMap.needsUpdate = true`), para que ande liviano en celular.
- **texturas procedurales**: funciones que dibujan en un canvas.
- **materiales**: objeto `mat` (pared, madera, mármol, telas, agua, etc.).
- **helpers**:
  - `box(ancho, alto, profundidad, material, x, yBase, z)` y `cyl(...)`: crean piezas. La `y` es la base, no el centro.
  - `wall(x1,z1,x2,z2,[aberturas])`: pared recta con huecos. `door(desde, ancho)` = puerta, `win(desde, hasta, antepecho, alto)` = ventana con vidrio y marco. Las paredes se suman solas a las colisiones.
  - `block(x1,x2,z1,z2)`: agrega un rectángulo que no se puede atravesar caminando.
  - `fl(...)`: piso de un ambiente (también sirve para "tocar el piso para ir").
  - `roof`: grupo con cielorraso y techo. Se oculta en maqueta y se muestra al caminar.
- **terreno**: cielo (degradé con shader), pasto, calle, vereda, cerco verde, árboles.
- **casa**: planta de 14 × 10 m. Coordenadas en metros: x de -7 a 7 (oeste a este), z de -5 (fondo, galería) a 5 (frente, calle). Altura de pared 2,7 m.
  - Social (cocina + comedor + living): x -7 a 2, z -5 a 1.
  - Dormitorio 2: x -7 a -3,5, z 1 a 5. Baño: x -3,5 a -1. Hall de entrada: x -1 a 2.
  - Suite: x 2 a 7, z -5 a 1,5. Vestidor: x 2 a 4,2, z 1,5 a 5. Baño en suite: x 4,2 a 7.
  - Afuera: galería con parrilla (z -5 a -8,7), pileta 7 × 3 m (x -1,5 a 5,5, z -14,3 a -11,3), cochera con auto al frente.
- **muebles**: funciones `sofa`, `chair`, `table`, `bed`, `plant`, `pendant`, `floorLamp`, `rug`, y después cada ambiente.
- **luces** y `TIMES`: los tres momentos del día (colores de cielo, sol, luces de adentro, exposición).
- **vistas y puntos de interés**:
  - `VIEWS`: cada acceso rápido = posición de la cámara + punto adonde mira.
  - `HOTS`: puntos de interés (número, título, texto, posición 3D y a qué vista lleva).
- **controles**: `goIntro()`, `goOrbit()`, `goWalk(vista)`. Animación de cámara con `flyTo`. Colisiones en `blocked(x,z)`.
- **capturas para la galería**: `snap()` saca 5 imágenes del modelo en 1280 × 800 y las pone en la ficha.
- **bucle**: movimiento, puntos de interés (se esconden si hay una pared en el medio) y render. Se pausa cuando la portada no está en pantalla.

Para pruebas desde la consola del navegador existe `window.__tour` (`goWalk('suite')`, `goOrbit()`, `setTime('noche')`).

---

## 6. Cambios típicos

- **Nombre, precio, datos de la casa**: buscar "Alto Sur", "245.000", "Los Álamos", "Mariana" en index.html.
- **Propiedades del listado**: array `PROPS`.
- **Respuestas del chat**: objeto `A` y `SLOTS`.
- **Puntos de interés**: array `HOTS` (posición en metros con las coordenadas de arriba).
- **Agregar un mueble**: un `box(...)` más en la sección de muebles y, si es grande, un `block(...)`.
- **Otra casa**: rehacer las llamadas a `wall`, `fl` y muebles con el plano nuevo. Pedirle a Claude Code que lo haga a partir de un plano con medidas.

### Para usar una propiedad real (lo que más vende)

El modelo actual está hecho a mano en código; no es una casa real. Opciones, de más barata a más completa:

1. **Fotos 360 por ambiente** (cámara 360 tipo Insta360 o Ricoh Theta, o la app de Google Street View con el celular). Se muestran con un visor 360 (Three.js con una esfera, o Pannellum / Photo Sphere Viewer por CDN) y flechas para pasar de ambiente. Es lo más rápido para cada cliente.
2. **Escaneo 3D** con Polycam o Luma (celular con LiDAR, iPhone Pro) o Matterport. Se exporta a `.glb` y se carga en este mismo visor con `GLTFLoader` de Three.js, reemplazando la casa hecha a mano.
3. **Plano + render**: con el plano del cliente se arma el modelo como este, con muebles y materiales parecidos.

---

## 6 bis. Versión del 15/12 (noche)

- Portada nueva con foto real, buscador y animación; el 3D pasó a la segunda pantalla.
- Visita guiada automática (`GUIDE` en el script 3D).
- Galería con fotos reales + visor (`GAL` en el primer script) y fotos en el listado (`img` en `PROPS`).
- Three.js local en `vendor/`.

## 7. Pendientes e ideas de mejora

- Publicarla en GitHub Pages (sección 8) para tener un link fijo que no dependa de claude.ai.
- Botón real de WhatsApp con el número de la inmobiliaria cuando sea para un cliente (hoy abre el chat de prueba).
- Conectar el chat a un agente de verdad (n8n + WhatsApp Business + Claude + Google Calendar, como el demo que Joe estaba armando).
- Fotos reales para el listado (hoy son ilustraciones).
- Versión para cliente: plantilla donde se cambian nombre, logo, colores, propiedades y teléfono en un solo bloque de configuración arriba del script.
- Mejoras visuales del 3D: más detalle en muebles, cortinas, cuadros, reflejos en el piso.

---

## 8. Publicar en GitHub Pages (repo nuevo)

1. En GitHub, con la cuenta **JoeDev10**, crear un repo **público** y vacío, por ejemplo **alto-sur-demo**.
2. Desde la carpeta del proyecto (o pedírselo a Claude Code):
   ```
   git init
   git add index.html README.md HANDOFF.md
   git commit -m "Web demo Alto Sur con recorrido 3D"
   git branch -M main
   git remote add origin https://github.com/JoeDev10/alto-sur-demo.git
   git push -u origin main
   ```
3. En el repo: **Settings > Pages > Build and deployment > Deploy from a branch > main / (root) > Save**.
4. En uno o dos minutos queda en **https://joedev10.github.io/alto-sur-demo/**. Abrirla en la compu y en el celular para confirmar que el 3D carga.

---

## 9. Cómo se probó

Con Chromium sin pantalla y WebGL por software, en tamaño compu (1366 × 820) y celular (390 × 780): carga sin errores, maqueta, caminar (con choque contra el sillón y paredes), puntos de interés, modo noche, galería de la ficha, listado y chat. No se probó en un iPhone ni en un Android de verdad: conviene abrirla en el celular de Nat antes de la reunión.
