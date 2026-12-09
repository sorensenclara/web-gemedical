# GEMEDICAL · sitio comercial

Landing comercial completa de **GEMEDICAL** (gestión de centros de salud), producto de la Cooperativa GENEOS.
Dominio previsto: **a definir**. Todavía **no está publicada**.

Es un sitio estático e independiente: no depende de archivos ni rutas del sitio de GENEOS.
Las rutas son relativas, así que funciona en la raíz de un dominio, en una subcarpeta
o con un servidor local.

## Estructura

- `index.html`: la landing completa (hero, cómo funciona, módulos, web del centro, panel del paciente, beneficios, planes y precios, para quién es, preguntas frecuentes, brochure y formulario «Probá 1 mes gratis»).
- `assets/css/`: `styles.css` (base visual de GENEOS), `product.css` (componentes de producto), `site.css` (header y footer propios) y `gemedical.css` (tema violeta/dorado de GEMEDICAL, hero y planes de tres columnas).
- `assets/js/`: `main.js` (menú móvil, marquesina de logos), `product.js` (formulario de demo por WhatsApp y preguntas frecuentes) y `site.js` (cierra el menú móvil al elegir una opción).
- `assets/img/gemedical/`: capturas reales del producto (agenda, web del centro, panel del paciente), foto del CTA y portada del brochure.
- `assets/descargas/brochure-gemedical.pdf`: el brochure que se descarga desde la página.
- `404.html`, `robots.txt`.
- `.github/workflows/pages.yml`: publicación en GitHub Pages (se ejecuta a mano).

## Cómo se generó

Esta primera versión se armó a partir del sitio exportado de GEMEDICAL, con el mismo HTML, CSS y JS compartidos. Todavía **no** está cargada en `GENEOS WEB/tools/sitios-comerciales/`: si se suma ahí (`data/gemedical.json` + tema), la próxima exportación reemplaza este `index.html`.

## Ver localmente

```bash
python3 -m http.server 8000
```

y abrir http://localhost:8000/

## Editar

- Textos, precios, módulos y contacto: en `tools/sitios-comerciales/data/` (ver «Cómo se genera»).
- Colores del header y del producto: `assets/css/gemedical.css`, bloque `.pp-theme-gemedical`.
- Precios: sección `#planes`, la pregunta «¿Cuánto cuesta…?» y el bloque JSON-LD `SoftwareApplication` del `<head>` (tres lugares).
- Formulario de demo: arma un mensaje de WhatsApp al +54 9 249 452-1418 (`assets/js/product.js`). Cuando exista un backend, cambiar el `action` del formulario.

## Publicar (cuando se decida)

1. Crear un repositorio nuevo (por ejemplo `web-gemedical`) y subir esta carpeta.
2. En el repositorio: Settings → Pages → Source: **GitHub Actions**, y ejecutar el workflow "Publicar en GitHub Pages" desde la pestaña Actions.
3. Revisar el sitio en la dirección de prueba de GitHub Pages. Mientras sea de prueba, cambiar en `index.html` el meta `robots` a `noindex, nofollow`.
4. Para usar a definir: crear un archivo `CNAME` con el dominio, cargar el dominio en Settings → Pages → Custom domain y apuntar el DNS a GitHub Pages (registros A a 185.199.108.153, 185.199.109.153, 185.199.110.153 y 185.199.111.153, o un CNAME de `www` a `<usuario>.github.io`). **Esto reemplaza la web que hoy esté publicada en ese dominio: hacerlo solo al lanzar.**
5. Volver `robots` a `index, follow` y dar de alta el dominio en Google Search Console con `sitemap.xml`.

## Dominio pendiente

Al definir el dominio de GEMEDICAL: agregar en `index.html` el `<link rel="canonical">` y el `og:url`,
completar la línea `Sitemap:` de `robots.txt` y crear `sitemap.xml`.
