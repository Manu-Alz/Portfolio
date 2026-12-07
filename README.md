# Manu — Portfolio

Mi portfolio: atleta (judo y surf), marcas, webs, edición de video y contenido.

🔗 https://manu-alz.github.io/Portfolio/

## Cómo está hecho
HTML, CSS y JS a mano, sin build. Para animar usa GSAP + ScrollTrigger y Lenis (scroll suave) desde CDN.
Si esas librerías no cargan o el sistema pide "reducir movimiento", la página se ve completa sin animaciones.

- `index.html`: todo el contenido (proyectos, servicios, atleta, contacto).
- `css/styles.css`: estilos. Colores en `:root` (papel `#ECE9E2`, tinta `#0E0E0E`, azul judogi `#2742FF`).
- `js/main.js`: precarga, tipografía cinética (las letras se estiran hacia el cursor), galería horizontal de proyectos, foto que se expande, olas en canvas, cursor y botón magnético.
- `assets/`: mi foto, la del gimnasio y capturas de cada proyecto (`assets/work/`).

## Cambios comunes
- **Email de contacto:** arriba de `js/main.js`, en `CONTACTO.email`. Si está vacío, el botón "Escribime" lleva a GitHub.
- **Sumar un proyecto:** ver la lista de abajo.
- **Tipografías:** Archivo (variable, con eje de ancho), Instrument Serif y JetBrains Mono, de Google Fonts.

## Checklist: proyecto nuevo

Un proyecto aparece en varios lugares. Al sumar uno, revisar todos:

1. **Captura** en `assets/work/` (JPG, ~1600 px de ancho, recortada arriba).
   - **Video de intro (opcional):** `assets/work/<nombre>-reel.mp4`, 720p, idealmente menos de 5 MB (unos 1200 kbps; por debajo de ~800 kbps se nota la pérdida de calidad). Con "faststart" para que arranque sin bajarse entero. En la tarjeta va como `<span class="reel">` dentro de `.card__media--reel` (copiar uno existente). Cada reel tiene su estilo para no repetirse: Eventos (visor REC + miniatura de la web), Judo Uruguay (`reel--duo`: duotono azul y sello 柔), Nexo (`reel--chapters`: barra por capítulos), Pulso (`reel--audio`: onda de audio), Cadence (`reel--window`: ventana de navegador). Sus textos en inglés van en `js/i18n.js` (buscar `.reel`).
2. **Trabajo** (`index.html`, `#trabajo`): copiar un `<article class="card">` dentro de `.work__track` (la galería horizontal) y cambiar número (`card__num`), título, año, link, captura, texto, `card__results`, `card__facts` (Rol / Desafío) y `tags`. El orden en el HTML es el orden de la galería. El recorrido lateral se calcula solo, igual que el total del contador (`01 / 06`).
3. **Índice y contador**: sumar el proyecto al índice `.work__index` (con un `id` en su `<article>`, por ejemplo `id="p-nuevo"`) y subir el contador del título "Trabajo" (`<sup class="mono">05</sup>` en `index.html` y en la línea `kh("Work")` de `js/i18n.js`) → nueva cantidad.
4. **Trayectoria**: si es un hito, sumarlo o mencionarlo en el `article.step` del año.
5. **Servicios / capacidades**: si suma un servicio nuevo (por ejemplo, apps o CRM), agregarlo a la lista de capacidades.
6. **Inglés** (`js/i18n.js`): sumar el proyecto al objeto `CARDS`, con la parte de su link como clave (por ejemplo `"/Pulso/"`). Las traducciones se ubican por ese link, no por la posición, así que el orden de las tarjetas no importa.
7. **CV** (`cv.html`): sumarlo si corresponde, también en su traducción.
8. **Build**: correr `tools/build.ps1` (ver abajo). Actualiza la versión de caché sola y regenera `/en/`.

## Publicar
GitHub → Settings → Pages → Source: "Deploy from a branch", rama `main`, carpeta `/ (root)`.

## Build (antes de cada commit)

```powershell
powershell -ExecutionPolicy Bypass -File tools/build.ps1
```

1. Pone `?v=<hash>` en los CSS/JS de `index.html` según su contenido: no hay que subir la versión a mano.
2. Genera `en/index.html`, la versión en inglés como página real (indexable por Google), a partir de `index.html` + las traducciones de `js/i18n.js`. Usa Microsoft Edge en modo headless.

`en/index.html` es un archivo generado: no se edita a mano.

## Idiomas (ES / EN)

- **Español:** `index.html` (la página base, en `/`).
- **Inglés:** `en/index.html` (en `/en/`), generado con el build. Las traducciones viven en `js/i18n.js`: cada línea dice qué elemento cambiar y con qué texto. Si editás un texto en español, actualizá su versión ahí y corré el build.
- Las dos páginas se enlazan con `hreflang` y tienen su propio `canonical`, título y metadatos.
- El botón **ES / EN** lleva a la otra página y guarda la elección en el navegador. Los links viejos con `?lang=en` siguen funcionando (redirigen a `/en/`).
- El CV (`cv.html`) tiene su propia traducción al final del archivo y respeta el mismo idioma elegido.

## SEO

- Metadatos: `canonical`, `hreflang`, Open Graph y Twitter Card en el `<head>`. Imagen para compartir: `assets/og.jpg` y `assets/og-en.jpg` (1200×630).
- Datos estructurados JSON-LD (`Person` y `WebSite`) en el `<head>`.
- `sitemap.xml` y `robots.txt` en la raíz. Ojo: en un sitio de proyecto de GitHub Pages (`/Portfolio/`) los buscadores solo leen el `robots.txt` del dominio (`manu-alz.github.io/robots.txt`). El sitemap hay que enviarlo a mano en Google Search Console.

## Detalles escondidos

- **Barra de progreso:** es un cinturón de judo que pasa de blanco a negro según cuánto recorriste la página (`.progress` en `main.js`).
- **Clima y olas:** la barra de arriba muestra temperatura y altura de ola en Punta del Este (Open-Meteo, sin clave). Solo en pantallas de más de 1440 px.
- **Sonido:** interruptor en la barra (y en el menú móvil), apagado por defecto. Clics suaves y ambiente de olas generados con Web Audio, sin archivos.
- **Easter egg:** código Konami (↑ ↑ ↓ ↓ ← → ← → B A) o clic largo en el logo → marcador de judo con IPPON.
- **Stack:** marquesina de herramientas antes de Trayectoria (`.stack` en `index.html`, y su versión en inglés en `js/i18n.js`).

## Sumar un video a la galería

1. El archivo va en `assets/video/` (MP4 H.264, corto y liviano: idealmente menos de 5 MB).
2. En `index.html`, sección `#video` (panel "Video"), copiar un `<li class="vtile">` y cambiar `data-reel` y el `src` del `<video>`, el timecode (`00:00 / 00:12`), el nombre y la descripción.
3. Si el video es de baja resolución, dejar el atributo `data-small`: se abre en una ventana mediana en vez de grande.
4. Completar su ficha (`.vtile__note`, con un `id` propio que coincida con el `aria-describedby` del `<li>`): para quién fue y por qué. La animación (entrada y texto que se enciende con el video) sale sola.
5. En `js/i18n.js`, sumar sus textos en inglés (`.vtile__what`, `.vtile__for`, `.vtile__why` con su posición, y otro par en la lista de `.vtile__k`) y su `aria-label`.
6. Subir el número del botón "Video" (`<sup>04</sup>` en `.mtabs`).
7. Correr `tools/build.ps1`.

## Sumar un afiche a la serie

1. Exportar el afiche en 3:4 en dos tamaños, JPG calidad ~80: `assets/posters/<nombre>-600.jpg` (grilla) y `assets/posters/<nombre>-1400.jpg` (visor).
2. En `index.html`, panel `#afiches` (dentro de la sección `#video`), copiar un `<li class="afi">` y cambiar `data-full`, el `src` y el `alt` de la imagen, el número, el nombre y la línea de abajo (`.vtile__what`). En escritorio entran cinco por fila: con un sexto, revisar la grilla en `css/styles.css` (bloque "Afiches").
3. En `js/i18n.js`, sumar su `.vtile__what` en inglés (`.afi .vtile__what` con su posición) y su `aria-label` y `alt` (`.afi[data-full*="<nombre>"]`).
4. Subir el número del botón "Afiches" (`<sup>05</sup>` en `.mtabs`).
5. Correr `tools/build.ps1`.
