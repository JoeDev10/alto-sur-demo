# Demo web de inmobiliaria con recorrido 3D · MJR Digital

Inmobiliaria ficticia "Alto Sur Propiedades" (zona sur). Sitio estático, sin build.

## Archivos
```
index.html                       la web entera (HTML, CSS y JS)
img/                             fotos comprimidas (grandes y -sm para tarjetas)
vendor/three.module.min.js       Three.js 0.160.0 (copia local, sin CDN)
vendor/addons/controls/OrbitControls.js
HANDOFF.md                       guía completa para seguir el proyecto
```

## Qué tiene
- Portada con foto a pantalla completa (zoom lento y parallax) y buscador que filtra el listado.
- Recorrido 3D de una casa modelada en código: maqueta sin techo, caminar en primera persona (teclado, joystick en celular, tocar el piso), 8 puntos de interés, día / tarde / noche y **visita guiada automática** (6 paradas, se corta al tocar la pantalla).
- Ficha de la propiedad con galería de fotos + 3 vistas sacadas del 3D, y visor a pantalla completa (flechas, Esc, deslizar en celular).
- Listado de 8 propiedades con fotos y buscador.
- Chat de WhatsApp de prueba que agenda visitas, formulario de tasación de prueba.
- Si el navegador no tiene WebGL, el bloque 3D muestra la foto de la casa y un aviso.

## Fotos (Pexels, licencia libre de uso comercial, sin atribución obligatoria)
fachada 8134750 · pileta 8134745 · living 7214166 · cocina 7534537 · suite 38071642 ·
casa-bernal 28652349 · casa-quilmes 17568046 · depto-quilmes 8089172 · depto-bernal 8135496 ·
ph-berazategui 6908357 · monoambiente 18470969 · lote-hudson 33356449
(https://www.pexels.com/photo/<id>/). Las fotos de la casa destacada no son de la misma casa que el modelo 3D.

## Probado
Chromium sin pantalla con WebGL por software, en compu (1366x820) y celular (390x780): sin errores de JS; portada, buscador, 3D, visita guiada, galería, visor, chat y filtros andan.

## Publicar en GitHub Pages
Subir todo (index.html, img/, vendor/) a la raíz de la rama que publica Pages.
