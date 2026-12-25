# orienteca.es

**Biblioteca de recursos y utilidades para la orientación y la inclusión educativa.**

👉 **https://orienteca.es/**

Índice general (una sola página `index.html`, castellano/valenciano) que enlaza las herramientas.

## Añadir una herramienta

En `index.html`, copiar un bloque del array `TOOLS` con su `url`, `cat` (categoría, definidas en `CATS`) y los textos `es`/`va`. Subir el archivo y listo.

Campos opcionales de cada ficha:

- `color` y `fondo`: color fuerte y color claro de la herramienta. Sin ellos se usan los verdes de orienteca.
- `icono`: SVG cuadrado en `iconos/`.
- `vista`: captura en castellano y en valenciano, en `vistas/` (1600 × 1125 px, WebP). Con `movil:true`, la captura es de un teléfono (624 × 1350 px).
- `alt`: enlace alternativo para la red de Conselleria (`https://<app>.pedro-lledo.workers.dev/`).
- `beta:true`: etiqueta de herramienta en pruebas.

Las capturas no deben contener datos reales de alumnado.

## Publicación

GitHub Pages (rama `main`, carpeta raíz) con el dominio propio `orienteca.es` (archivo `CNAME`). Se sirve desde GitHub y no a través del proxy de Cloudflare, porque este activa ECH y las redes con inspección de HTTPS (como la de la Conselleria) lo rechazan.

Licencia: EUPL-1.2.

Tipografía: [Atkinson Hyperlegible](https://www.brailleinstitute.org/freefont/) (Braille Institute) en el texto y [Overpass](https://github.com/RedHatOfficial/Overpass) en los títulos, incrustadas en `index.html` bajo licencia SIL OFL 1.1 (`OFL.txt`); no se carga nada de servidores externos.
