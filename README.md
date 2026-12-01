# Impoluto · landing

La web pública de Impoluto, para servir en **impoluto.app**. La app está en
[catunlock/impoluto](https://github.com/catunlock/impoluto).

- Inglés en `/` y español en `/es/` (con `hreflang`, sitemap y una barra discreta que ofrece el
  otro idioma según el navegador; nunca redirige sola).
- HTML y CSS estáticos, sin frameworks ni dependencias. Sin cookies ni analítica. La fuente
  (Inter) va servida desde aquí, no desde Google Fonts.
- Las capturas son de la app de verdad con una casa de ejemplo («Casa del Parque», con Lucía,
  Marc y Sara), generada con el plano tipo de 3 dormitorios y 2 baños y «Amueblar
  automáticamente».

## Estructura

| Archivo | Qué es |
| --- | --- |
| `src/i18n/en.js`, `src/i18n/es.js` | Todos los textos. Mismas claves en los dos. Para otro idioma, copia uno y cambia `lang`, `locale` y `path`. |
| `build.mjs` | Genera `dist/`: una página por idioma, `sitemap.xml` y `robots.txt`. |
| `site.config.js` | La URL de la web (`siteUrl`) y la de la app (`appUrl`, adonde van los botones). |
| `src/styles.css`, `src/main.js` | Estilos y el poco JavaScript que hay (barra de idioma y la línea bajo la cabecera). |
| `public/` | Imágenes, iconos, fuentes y `og.png` (la imagen al compartir el enlace). |
| `scripts/og.html` | Plantilla de `og.png`: se abre a 1200×630 y se hace una captura. |

## Probarla

```bash
npm run dev      # construye y sirve dist/ en http://localhost:3000
npm run build    # solo construye
```

Necesita Node 20 o más.

## Publicación (Cloudflare Pages)

Desde diciembre de 2026 la landing se sirve en **impoluto.app** desde Cloudflare Pages, en la
misma cuenta que tiene el dominio y su DNS.

1. **Workers & Pages → Create → Pages → Connect to Git**, repo `catunlock/impoluto-landing`,
   rama `main`. Build command `node build.mjs`, output directory `dist`, sin framework.
   Cada push a `main` publica y cada PR tiene su vista previa.
2. **Custom domains**: `impoluto.app` y `www.impoluto.app`. Cloudflare crea los registros DNS
   y el certificado solo. `www` redirige a la raíz con una regla de **Redirect Rules** de la
   zona (`www.impoluto.app/*` → `https://impoluto.app/${1}`, 301).
3. Las cabeceras (seguridad y caché) están en `public/_headers`.

## La app en casa.impoluto.app

Los botones «Create your home» / «Crear mi casa» llevan a la app publicada,
`https://casa.impoluto.app` (`appUrl` en `site.config.js`, el mismo dominio que `brand.json`
en el repo de la app), también en Cloudflare Pages. Si la app va en otra dirección, cambia
`appUrl` y vuelve a publicar.
