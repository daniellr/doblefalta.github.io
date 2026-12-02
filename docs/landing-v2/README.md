# Landing v2 de doblefalta.dev

Diseñada en Claude Chat el 01 y 02 DIC 2026. Issue: DF-255.
Lienzo original: «Doble Falta: landing v2», https://claude.ai/artifact/8aZ8MjpwCiGj9mZpBkM4Uj

Esta carpeta es la fuente para construir el sitio. Los tableros están en el formato del lienzo (`.dc.html`), no son la página final.

## Qué hay

- `diseno/Main.dc.html`: la página en español, que va en `/`. Es fluida: el mismo archivo es la versión de escritorio y la del teléfono.
- `diseno/English.dc.html`: la página en inglés, que va en `/en/`.
- `diseno/Marca.dc.html`: la marca liviana, con colores, letra y reglas.
- `iconos/`: los íconos reales de las tres apps.
  - `icon-buendia.svg`: armado con las capas de `doble-falta/buendia`, `docs/marca/icono/`.
  - `icon-fitanga.svg`: sale de `doble-falta/fitanga`, `landing/public/assets/touch-icon-180.svg`, a 1024.
  - `icon-ypa.png`: sale del `icon_1024.png` de `doble-falta/yendo-pa-afuera`, a 512.

## Las imágenes de los tableros

En los tableros, las imágenes apuntan a `/_blob/…`, que solo existe en el lienzo. Cada una corresponde a un archivo de `iconos/`:

| En el tablero | Archivo |
|---|---|
| `/_blob/50459d5b525026055b6ab97e706141de` | `iconos/icon-buendia.svg` |
| `/_blob/8e86054f2793eda73ba08dae9e689a24` | `iconos/icon-ypa.png` |
| `/_blob/1d67415417bc6f5ed8d3b1b56fae1155` | `iconos/icon-fitanga.svg` |

## Decisiones

- **Voz:** primera persona del singular. El estudio es una persona.
- **Orden:** inicio, «Qué hago», «Las que hice», contacto y pie.
- **Sin juegos de palabras con el tenis.** Salieron «Sacamos apps», la cancha y «Las que no».
- **Marca liviana:**
  - **Colores:** papel `#F3F2EE`, hoja `#FBFAF7`, tinta `#1C1C1A`, gris `#63625D` y filete `#DCDAD3`. No hay color de acento: el color lo ponen los íconos de las apps.
  - **Letra:** Sofia Sans 400, 500 y 600.
  - **Nombre:** «doble falta» va escrito con la letra. No es un logo dibujado, y el isotipo queda para después.
- **Anti-slop:**
  - Sin rótulos en mayúsculas ni monoespaciada.
  - Sin degradados, sin sombras y sin tarjetas iguales.
  - Un solo botón lleno por página.
- **Lo que no se toca:**
  - `CNAME`.
  - `trackingcompras/privacidad.html` y `trackingcompras/terminos.html`.
  - El hosting en GitHub Pages. El paso a Cloudflare es DF-116.
