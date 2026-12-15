# Alto Sur Propiedades — demo

Sitio de muestra para una inmobiliaria ficticia de zona sur (Hudson, Berazategui, Quilmes):

- Recorrido 3D de una casa (vista maqueta, modo caminar, puntos de interés, día/atardecer/noche) con three.js.
- Listado con buscador y ficha de propiedad con galería.
- Chat de WhatsApp de prueba que agenda visitas y formulario de tasación (simulados, no envían datos).

Es un único `index.html` estático, sin build. Dependencias externas por CDN: three.js (jsDelivr) y Google Fonts.

## Publicación en GitHub Pages

Settings → Pages → *Build and deployment* → Source: **Deploy from a branch** → elegir la rama y la carpeta `/ (root)`.
El archivo `.nojekyll` evita el procesamiento con Jekyll.
