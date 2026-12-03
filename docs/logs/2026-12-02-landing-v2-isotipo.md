# 2026-12-02 — Landing v2 e isotipo publicados en doblefalta.dev

Issues: DF-255 (landing v2) y DF-256 (isotipo). Los dos quedaron en Testing.

## Qué se hizo

### DF-255: landing v2 (PR #1, commit c2a397f)
- `index.html` (español) y `en/index.html` (inglés), convertidos de los tableros de `docs/landing-v2/diseno/`, con el copy sin cambios.
- `assets/site.css` compartido, con los valores exactos de los tableros, `container-type: inline-size` y unidades `cqi`, y `:focus-visible` de 2 px.
- Sofia Sans 400, 500 y 600 autohospedada (woff2 latin y latin-ext de @fontsource, con OFL). Preload de la 500. Cero pedidos a terceros.
- Íconos de las apps en `assets/apps/` (YPA reducido a 256 px).
- `<head>` completo: description, canonical, hreflang es/en/x-default, Open Graph, Twitter y theme-color.
- `assets/og-es.png` y `assets/og-en.png`; favicon «df» provisorio, convertido a trazos, y `apple-touch-icon.png`.
- Borrados `style.css`, `script.js` y `logo.js`. Reescrito `memory/project_doble_falta.md`.

### DF-256: isotipo «Por poco» (PR #2, commit 1f9f3fb)
- `favicon.svg` y `apple-touch-icon.png` copiados de `docs/marca/`, con `?v=2` en los `<link>`.
- `assets/marca/lockup.svg` en el header y el pie de las dos páginas, a `0.695em` de alto (15,3 px y 9,7 px), sobre la misma línea base que el texto anterior.
- Imágenes OG regeneradas con el lockup en vez del texto «doble falta».

### Cierre
- `_config.yml` que saca `PROJECT.md`, `CONTEXT.md`, `docs/` y `memory/` del sitio publicado.
- Este log, `PROJECT.md` y `docs/deudas.md`, creados por primera vez en este repo.

## Decisiones
- El logo del header lleva a `/` o a `/en/`, no a `#`.
- **Pie:** el lockup va dentro de `<span class="footer-name">` y no como ítem flex suelto, para que conserve la línea base.
- **Corrimiento del pie aceptado:** a 1440 px, «© 2026 Doble Falta SpA…» se corre 7,2 px a la derecha, porque el pie usa `space-between` y el lockup es 14 px más ancho que el texto. Un margen negativo podía romper el ajuste de línea en anchos intermedios.
- **Commits en español:** los dos encargos los pidieron así; la regla global es en inglés.
- **Repo en Linear:** el proyecto es Fábrica, y la línea `> **Linear:**` quedó en `PROJECT.md`.

## Hallazgos
- GitHub Pages está en modo legacy (Jekyll) y publicaba todo lo que estaba en main. Por ejemplo, `doblefalta.dev/memory/project_doble_falta.html` respondía 200. Se arregló con `_config.yml`.
- opentype.js no soporta el GSUB de Sofia Sans en `stringToGlyphs`: hay que usar `charToGlyph` letra por letra.
- **Fuentes en Playwright:** una página cargada con `setContent` (`about:blank`) no carga `@font-face` desde `file://`. Hay que escribir el HTML a un archivo y abrirlo con `goto`.

## Verificación
- **DF-255:** capturas de / y /en/ a 320, 390 y 1440 px comparadas píxel a píxel con los tableros renderizados: 0 diferencias. Sin scroll horizontal a 320 px.
- **DF-256:** la línea base del header y del pie es idéntica contra main a 390 y 1440 px. Fuera del pie a 1440 px, no se mueve nada.
- **Sitio publicado:** `/`, `/en/`, las páginas de `trackingcompras/`, `favicon.svg`, `apple-touch-icon.png` y `assets/marca/lockup.svg` responden 200.

## Estado al cerrar
- main limpio. Sin ramas abiertas (`landing-v2` y `df-256-isotipo` se borraron al mergear).
- **Pendiente de Daniel:** probar los dos issues en el iPhone y pasarlos a Done. El avatar de Slack de DF-256 se sube a mano desde `docs/marca/slack-avatar-*.png`.
