# Guía de reverse-api-engineer

Guía práctica en español de [reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer), una herramienta de código abierto que observa el tráfico de una web y usa un modelo de IA para generar un cliente de programación.

**Página publicada:** https://lhamat123.github.io/myrea/

> Guía no oficial. No está afiliada al proyecto reverse-api-engineer. No es asesoría legal.

## Qué incluye

- Cómo funciona la herramienta y sus tres modos: `manual`, `agent` y `engineer`.
- Seis ejemplos publicados en el repositorio del proyecto: Ashby, Apple, Uber, AutoScout24.ch, IKEA y Mintlify.
- Instalación y primeros pasos.
- Un selector de objetivos de práctica.
- Límites y precauciones, preguntas frecuentes y referencias.
- Un carrusel de banners con otros proyectos, cargado desde [ads-stock](https://github.com/lhamat123/ads-stock).

Los ejemplos son demostraciones del proyecto. Esta guía no los ha ejecutado y no garantiza que sigan funcionando.

## Archivos del repositorio

```
/
├── index.html      la página completa (estilos y código dentro)
├── og-image.png    imagen de 1200×630 para compartir el enlace en redes
├── robots.txt      permite el rastreo e indica el sitemap
├── sitemap.xml     lista la página para los buscadores
└── README.md       este archivo
```

Los cuatro archivos de la página deben estar juntos en la raíz del repositorio.

## Publicarla con GitHub Pages

1. Crea un repositorio público llamado `myrea` en la cuenta `lhamat123`.
2. Sube a la raíz `index.html`, `og-image.png`, `robots.txt`, `sitemap.xml` y este `README.md`.
3. Ve a **Settings → Pages**. En **Source** elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`, y guarda.
4. Espera 1 o 2 minutos y abre la dirección de arriba. Si ves una versión antigua, recarga con Ctrl+Shift+R.

## Si cambias el nombre del repositorio

La dirección de la página aparece en tres archivos. Cámbiala en todos:

- `index.html`: la etiqueta `canonical`, las etiquetas `og:` y `twitter:`, y los datos estructurados.
- `robots.txt`: la línea `Sitemap:`.
- `sitemap.xml`: la etiqueta `<loc>`.

En Mac o Linux puedes hacerlo de una vez:

```bash
sed -i 's#https://lhamat123.github.io/myrea/#https://lhamat123.github.io/NUEVO-NOMBRE/#g' index.html robots.txt sitemap.xml
```

Una dirección canónica equivocada perjudica el posicionamiento.

## Carrusel de banners

La sección «Otros proyectos» lee `https://lhamat123.github.io/ads-stock/ads.json`.

- Muestra los banners de dos en dos. Si el número es impar, el último grupo repite el penúltimo banner.
- Cambia de grupo cada 3 segundos. Se pausa al pasar el ratón o al enfocar la sección, y no rota si el visitante tiene activada la reducción de movimiento.
- Solo enlaza direcciones `https`. Los dominios de ejemplo de la lista `PENDIENTES` del código, como `tuapk.com`, se muestran como «Próximamente» sin enlace.
- Si el catálogo no carga, la sección se oculta.
- El catálogo debe estar publicado: activa **Settings → Pages** en el repositorio `ads-stock`.
- Para añadir o quitar banners, edita `ads.json` en `ads-stock`. No hace falta tocar esta guía.

## Después de publicar

1. Da de alta la página en [Google Search Console](https://search.google.com/search-console) y envía `sitemap.xml`.
2. Comprueba los datos estructurados con la [prueba de resultados enriquecidos](https://search.google.com/test/rich-results).
3. Pega el enlace en un mensaje o red social para ver la vista previa con `og-image.png`.

Un buen posicionamiento no está garantizado: depende también de los enlaces desde otras webs y del tiempo.

## Créditos

- **reverse-api-engineer:** proyecto de [kalil0321](https://github.com/kalil0321), con licencia MIT. Esta guía resume su documentación.
- **Diseño:** inspirado en la página de presentación de BulevarPOS (`lhamat123/BLULEBARPOSS`).
- **Tipografías:** Syne, Instrument Sans y Azeret Mono, cargadas desde Google Fonts.
- **Referencias consultadas:** documentación de [uv](https://docs.astral.sh/uv/guides/tools/), de [Playwright para Python](https://playwright.dev/python/docs/browsers) y el [borrador histórico del formato HAR](https://w3c.github.io/web-performance/specs/HAR/Overview.html).

## Licencia

Añade aquí la licencia que prefieras para esta guía. Si no incluyes ninguna, por defecto todos los derechos están reservados.

Última actualización: 3 de diciembre de 2026.
