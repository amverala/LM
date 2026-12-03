# 8. Multimedia y contenido incrustado

Antes de HTML5, reproducir audio o vídeo exigía *plugins* externos como Adobe Flash. Hoy los navegadores lo hacen de forma **nativa** con `<audio>` y `<video>`, y además permiten incrustar contenido de otros sitios y dibujar gráficos con `<canvas>`.

## Vídeo: `<video>`

```html title="video.html"
<video controls width="640" height="360" poster="imagenes/portada.jpg" preload="metadata">
  <source src="videos/refugio.webm" type="video/webm">
  <source src="videos/refugio.mp4" type="video/mp4">
  <track kind="captions" src="subtitulos/refugio-es.vtt" srclang="es" label="Español" default>
  <p>Tu navegador no soporta vídeo. <a href="videos/refugio.mp4">Descarga el vídeo</a>.</p>
</video>
```

### Atributos principales

| Atributo | Función |
|---|---|
| `controls` | Muestra los controles de reproducción. **Sin él, el usuario no puede interactuar** con el vídeo. |
| `width` / `height` | Dimensiones; permiten reservar el espacio y evitar saltos de contenido. |
| `poster` | Imagen que se muestra antes de reproducir. |
| `preload` | `auto`, `metadata` (recomendado) o `none`: cuánto cargar de antemano. |
| `loop` | Reproducción en bucle. |
| `muted` | Silenciado por defecto. |
| `autoplay` | Intenta reproducir al cargar la página. |
| `playsinline` | En iOS, reproduce dentro de la página en lugar de pantalla completa. |

!!! warning "Autoplay con cuidado"

    Los navegadores bloquean el `autoplay` con sonido para no molestar. Solo funciona de forma fiable combinado con `muted`. Además, un contenido que se mueve o suena solo es un problema de accesibilidad: evítalo salvo que aporte algo claro.

### Varios formatos con `<source>`

El navegador usa **la primera** fuente que sea capaz de reproducir. Lo habitual es ofrecer **MP4** (H.264), compatible con casi todo, y opcionalmente **WebM**.

### Accesibilidad: subtítulos con `<track>`

Un sitio profesional debe ser accesible para quien no puede oír el audio (o no puede ver la imagen). `<track>` enlaza un archivo de texto sincronizado, normalmente en formato **WebVTT** (`.vtt`).

| Atributo | Descripción |
|---|---|
| `src` | Ruta del archivo `.vtt`. |
| `kind` | `subtitles` (traducción), `captions` (diálogo **y** sonidos relevantes), `descriptions` (descripción de lo visual). |
| `srclang` | Idioma de la pista (`es`, `en`...). |
| `label` | Nombre visible en el menú de subtítulos. |
| `default` | Pista activada por defecto. |

Un archivo `.vtt` es texto plano con marcas de tiempo:

```text title="refugio-es.vtt"
WEBVTT

00:00:01.000 --> 00:00:04.000
Bienvenidos al refugio Huellas de Esperanza.

00:00:04.500 --> 00:00:08.000
[Ladridos de fondo]
Aquí cuidamos de más de cien animales.
```

## Audio: `<audio>`

Funciona igual que `<video>`, pero solo para sonido. Comparte los atributos `controls`, `autoplay`, `loop`, `muted` y `preload`.

```html
<audio controls>
  <source src="audio/entrevista.mp3" type="audio/mpeg">
  <source src="audio/entrevista.ogg" type="audio/ogg">
  <p>Tu navegador no soporta audio. <a href="audio/entrevista.mp3">Descárgalo</a>.</p>
</audio>
```

!!! tip "Ofrece una transcripción"

    Un audio sin transcripción no es accesible para personas sordas, y los buscadores no pueden indexarlo. Añade el texto, o un enlace a él, junto al reproductor.

## Contenido de otros sitios: `<iframe>`

El elemento `<iframe>` incrusta **otra página web** dentro de la tuya. Se usa para mapas, vídeos de plataformas, formularios externos, etc.

```html title="mapa.html"
<iframe
  src="https://www.openstreetmap.org/export/embed.html?bbox=-0.06%2C39.97%2C-0.02%2C39.99&layer=mapnik"
  title="Mapa con la ubicación del refugio"
  width="600" height="400"
  loading="lazy"
  referrerpolicy="no-referrer">
</iframe>
```

| Atributo | Función |
|---|---|
| `src` | URL de la página que se incrusta. |
| `title` | **Obligatorio por accesibilidad**: describe el contenido del marco. |
| `loading="lazy"` | Carga diferida. |
| `sandbox` | Restringe lo que puede hacer el contenido incrustado (seguridad). |
| `allowfullscreen` | Permite pantalla completa. |

!!! warning "Un iframe es código de terceros"

    Incrustar contenido ajeno implica confiar en él. Revisa su procedencia, usa `sandbox` cuando sea posible y ten en cuenta que puede recopilar datos de tus visitantes (lo que te afecta, por ejemplo, con la normativa de protección de datos).

## Otros elementos de contenido incrustado

| Elemento | Uso |
|---|---|
| `<picture>` | Imágenes alternativas según formato o tamaño de pantalla (se vio en *Enlaces e imágenes*). |
| `<svg>` | Gráficos vectoriales escritos **directamente en el HTML**. |
| `<canvas>` | Lienzo de dibujo controlado con JavaScript. |
| `<embed>` / `<object>` | Contenido externo (como un PDF); de uso cada vez más raro. |

### SVG en línea

Como SVG es XML, puede escribirse dentro del propio documento HTML:

```html
<svg width="120" height="120" viewBox="0 0 120 120" role="img" aria-label="Círculo rojo con borde negro">
  <circle cx="60" cy="60" r="50" fill="tomato" stroke="black" stroke-width="4"/>
</svg>
```

## Dibujar con `<canvas>`

`<canvas>` crea por sí solo un **lienzo vacío**. Su potencia se desata con JavaScript, que dibuja formas, gráficos y animaciones (incluso videojuegos). Aunque aún no conozcas JavaScript, prueba este ejemplo completo:

```html title="canvas.html"
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>Ejemplo de canvas</title>
</head>
<body>
  <h1>Dibujando en un canvas</h1>
  <p>El recuadro siguiente es un elemento canvas; su contenido se ha dibujado con código.</p>

  <canvas id="miLienzo" width="400" height="200" style="border: 2px solid black;">
    Tu navegador no soporta canvas.
  </canvas>

  <script>
    // 1. Obtener el elemento canvas
    const canvas = document.getElementById('miLienzo');
    // 2. Obtener el contexto de dibujo 2D
    const ctx = canvas.getContext('2d');

    // 3. Dibujar un rectángulo azul
    ctx.fillStyle = 'blue';
    ctx.fillRect(20, 20, 100, 100);

    // 4. Dibujar un círculo rojo
    ctx.fillStyle = 'red';
    ctx.beginPath();
    ctx.arc(250, 70, 50, 0, 2 * Math.PI);
    ctx.fill();
  </script>
</body>
</html>
```

!!! note "¿`canvas` o `svg`?"

    - **SVG** son formas con identidad (cada elemento está en el DOM): ideal para logotipos, iconos y gráficos que se escalan o se enlazan.
    - **`canvas`** es un conjunto de píxeles: ideal para animaciones complejas, juegos o muchísimos elementos.

    El contenido de un `canvas` **no es accesible** por defecto: ofrece siempre una alternativa en texto.

## Práctica guiada

!!! question "Galería multimedia"

    Crea `multimedia.html` que incluya:

    1. Un `<video>` con `controls`, `poster`, `width` y `height` (usa un vídeo libre de derechos o uno propio corto).
    2. Un `<audio>` con `controls` y su transcripción justo debajo.
    3. Un `<iframe>` con un mapa de OpenStreetMap, con `title` y `loading="lazy"`.
    4. Un SVG en línea sencillo con `role="img"` y `aria-label`.
    5. Todo dentro de una estructura semántica, con un `<figure>` y `<figcaption>` para el vídeo.

## Resumen

- `<video>` y `<audio>` reproducen multimedia de forma nativa; `controls` es imprescindible.
- `<source>` ofrece varios formatos y `<track>` aporta subtítulos y accesibilidad.
- `<iframe>` incrusta contenido externo: requiere `title` y precaución con la seguridad.
- `<svg>` es XML vectorial; `<canvas>` es un lienzo de píxeles dibujado con JavaScript.
- Todo contenido multimedia debe tener una **alternativa** para quien no pueda verlo u oírlo.
