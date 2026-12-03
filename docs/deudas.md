# Deudas vivas de doblefalta.dev

Las pagadas van a `docs/deudas-cerradas.md`, con la evidencia del pago.

## La plantilla de las imágenes OG no está en el repo

- **Desde:** 2026-12-02 (DF-255, DF-256).
- **Qué:** `assets/og-es.png` y `assets/og-en.png` se generan con una plantilla HTML y Chrome sin interfaz, pero el encargo pidió no commitearla. Para regenerarlas (cambio de copy o de marca) hay que rehacerla.
- **Cómo rehacerla:** 1200×630, fondo `#F3F2EE`, padding 72 px 80 px, columna flex con `space-between`. Arriba, el lockup en línea a `height: 0.695em` dentro de un bloque de 36 px con `line-height: 1`. Abajo, el h1 de la página en Sofia Sans 500 a 96 px, `line-height: 1.03`, `letter-spacing: -0.035em`, `max-width: 17ch`. Tinta `#1C1C1A`. Hay que abrirla con `file://` (no `setContent`) para que cargue la fuente.
