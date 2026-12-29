# Dulces de Fin de Año — Landing Argentina (Mercado Pago)

Landing de venta para Argentina de la colección **Dulces de Fin de Año** (3 recetarios + 2 bonos), con pago único por **Mercado Pago** a **$8.000 ARS**.

- URL (GitHub Pages): https://leote2001.github.io/postres-navidad-argentina/
- Link de pago: https://mpago.li/1bW3yqP — los 3 botones de compra apuntan acá.
- Página de descarga posterior al pago: https://leote2001.github.io/postres-navidad-descargas/ (repo `postres-navidad-descargas`)

## Estructura

- `index.html` — página completa y autocontenida (CSS `.lsd` en línea).
- `images/` — 6 portadas webp locales (antes alojadas en el CDN de impultienda).
- `.nojekyll` — evita el procesamiento de Jekyll en GitHub Pages.

## Cómo editar

- **Precio**: buscar `$8.000` (aparece 5 veces: hero, tarjeta de precio, oferta, cierre y FAQ) y `ARS` en `index.html`.
- **Link de pago**: reemplazar `https://mpago.li/1bW3yqP` (3 apariciones).
- **Contacto**: `tifloleo@gmail.com` en el FAQ de reembolsos.

## Publicación

GitHub Pages sirve la rama `main` desde la raíz del repo; el deploy tarda ~30 s.

```bash
git add -A && git commit -m "..." && git push
```
