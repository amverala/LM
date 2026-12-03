# 4. Enlaces e imágenes

## Enlaces

El enlace (*hipervínculo*) es lo que convierte un documento en **hipertexto** y da nombre a la web. Se crea con la etiqueta `<a>` (*anchor*) y su atributo más importante, `href` (*hypertext reference*), que contiene el destino.

```html
<p>Visita nuestro buscador favorito en este <a href="https://www.google.com">enlace a Google</a>.</p>
```

### Rutas: absolutas y relativas

El valor de `href` (y también el de `src` en imágenes, vídeos, scripts...) es una **ruta**. Hay dos tipos:

| Tipo | Qué es | Ejemplo |
|---|---|---|
| **Absoluta** | URL completa, con protocolo y dominio. Se usa para recursos de **otros sitios**. | `https://www.w3.org/standards/` |
| **Relativa** | Se calcula **desde la ubicación del archivo actual**. Se usa para recursos de **tu propio sitio**. | `contacto.html`, `imagenes/rocky.jpg` |

Supón esta estructura de carpetas y que estás escribiendo en `animales/rocky.html`:

```text
mi-sitio/
├── index.html
├── contacto.html
├── animales/
│   └── rocky.html        <-- estamos aquí
└── imagenes/
    └── rocky.jpg
```

| Para llegar a... | Ruta relativa desde `animales/rocky.html` |
|---|---|
| `animales/luna.html` (misma carpeta) | `luna.html` |
| `contacto.html` (carpeta superior) | `../contacto.html` |
| `imagenes/rocky.jpg` (subir y bajar) | `../imagenes/rocky.jpg` |
| `index.html` desde la raíz del sitio | `/index.html` (ruta relativa a la raíz) |

!!! tip "Resumen de símbolos"

    - `nombre.html`: mismo directorio.
    - `carpeta/nombre.html`: entrar en una subcarpeta.
    - `../nombre.html`: **subir** un nivel (`../../` sube dos).
    - `/nombre.html`: partir de la raíz del sitio.

!!! warning "Error clásico"

    Rutas como `C:\Users\ana\imagenes\rocky.jpg` funcionan en tu ordenador y **dejan de funcionar** al publicar la página. Usa siempre rutas relativas con barras `/` normales y respeta mayúsculas y minúsculas: muchos servidores distinguen `Rocky.jpg` de `rocky.jpg`.

### Abrir enlaces en una pestaña nueva

Por defecto el enlace se abre en la misma pestaña. Con `target="_blank"` se abre en una nueva. Es buena práctica hacerlo con **enlaces externos**, para no sacar al usuario de tu sitio.

```html
<p>
  Más información en el sitio del
  <a href="https://www.w3.org/" target="_blank" rel="noopener noreferrer">World Wide Web Consortium (W3C)</a>.
</p>
```

- `noopener` impide que la nueva pestaña controle la ventana original (`window.opener`), evitando ataques de *tabnabbing*.
- `noreferrer` evita enviar al destino la URL de origen.

!!! note "Los navegadores actuales ya aplican `noopener` por defecto"

    Aun así, escribir `rel="noopener noreferrer"` junto a `target="_blank"` sigue siendo una buena práctica reconocida y no hace daño.

### Enlaces de ancla (internos)

Permiten saltar a una **sección concreta de la misma página** (índices, preguntas frecuentes, botones "volver arriba"...). Se hace en dos pasos:

1. **Marcar el destino** con un `id` único.
2. **Crear el enlace** con `href="#id"`.

```html
<nav>
  <ul>
    <li><a href="#inicios">1. Los inicios</a></li>
    <li><a href="#guerra-navegadores">2. La guerra de navegadores</a></li>
  </ul>
</nav>

<h2 id="inicios">1. Los inicios</h2>
<p>Texto sobre los inicios de la web...</p>

<h2 id="guerra-navegadores">2. La guerra de navegadores</h2>
<p>Texto sobre la competencia entre navegadores...</p>
```

También puedes enlazar a una sección de **otra página**: `href="adoptar.html#formulario"`.

!!! tip "Reglas para los `id`"

    Deben ser **únicos** en el documento, sin espacios y se aconseja minúsculas con guiones. Empezar con una letra evita problemas con CSS.

### Otros tipos de enlace

```html
<!-- Correo electrónico: abre el cliente de correo -->
<a href="mailto:info@huellas.org?subject=Quiero%20adoptar">Escríbenos</a>

<!-- Teléfono: útil en móviles -->
<a href="tel:+34964000000">Llámanos al 964 00 00 00</a>

<!-- Descarga de un archivo -->
<a href="documentos/normas.pdf" download>Descargar normas (PDF, 2 MB)</a>
```

### Enlaces con significado

El texto del enlace debe **entenderse por sí solo**. Los usuarios de lector de pantalla suelen recorrer la lista de enlaces de una página sin leer el texto que los rodea.

=== "Mal"

    ```html
    <p>Para descargar el informe, <a href="informe.pdf">haz clic aquí</a>.</p>
    ```

=== "Bien"

    ```html
    <p><a href="informe.pdf">Descargar el informe anual (PDF, 2 MB)</a></p>
    ```

## Imágenes

Las imágenes dan vida a las páginas, pero usarlas de forma profesional exige algo más que mostrar un archivo. `<img>` es un elemento **vacío** con dos atributos esenciales: `src` (ruta del archivo) y `alt` (texto alternativo).

```html
<img src="imagenes/rocky.jpg" alt="Rocky, un cachorro de golden retriever, sentado sobre la hierba.">
```

### Formatos de imagen

| Formato | Mejor para | Observaciones |
|---|---|---|
| **JPEG** (`.jpg`) | Fotografías | Compresión con pérdida; no admite transparencia. |
| **PNG** | Capturas, logotipos, transparencia | Sin pérdida; archivos más pesados. |
| **WebP** / **AVIF** | Casi todo | Muy buena compresión; ya compatibles con los navegadores actuales. |
| **SVG** | Iconos, logotipos, ilustraciones | Gráficos **vectoriales** (en realidad es XML), se escalan sin perder calidad. |
| **GIF** | Animaciones simples | Limitado a 256 colores; hoy suele sustituirse por vídeo o WebP. |

!!! note "SVG es XML"

    Un archivo SVG es un documento XML. Todo lo que aprendiste sobre XML —elementos, atributos, buena formación— se aplica directamente. Incluso podrías generarlo con XSLT.

### El atributo `alt`

El texto alternativo es **la herramienta de accesibilidad más importante** de las imágenes:

- Los **lectores de pantalla** lo leen en voz alta.
- Si la imagen **no carga**, el navegador muestra el texto.
- Los **buscadores** lo usan para entender la imagen.

Cómo escribir un buen `alt`:

| Situación | Qué escribir |
|---|---|
| Imagen informativa | Describe lo que se ve, de forma concisa y en el contexto. |
| Imagen que es un enlace | Describe **el destino** del enlace, no la imagen. |
| Imagen **decorativa** | `alt=""` (presente pero **vacío**). El lector de pantalla la ignora. |
| Gráfico con datos | Resume la conclusión principal; los datos completos, en el texto o en una tabla. |

```html
<!-- Mal -->
<img src="perro.jpg" alt="perro">
<img src="perro.jpg" alt="imagen">

<!-- Bien -->
<img src="perro.jpg" alt="Cachorro de golden retriever jugando con una pelota roja en el césped.">

<!-- Decorativa -->
<img src="separador.svg" alt="">

<!-- Imagen dentro de un enlace: el alt describe el destino -->
<a href="index.html"><img src="logo.svg" alt="Ir a la página de inicio de Huellas de Esperanza"></a>
```

!!! warning "Nunca omitas `alt`"

    Es obligatorio. Si no pones el atributo, el lector de pantalla puede leer el nombre del archivo (`IMG_20260312_001.jpg`). Si no hay nada que decir, usa `alt=""`.

### `width` y `height`: evitar saltos de contenido

Si no indicas el tamaño, el navegador no sabe cuánto espacio reservar hasta descargar la imagen, y el contenido "salta" al cargarse (*Cumulative Layout Shift*, CLS). Indica siempre las dimensiones **reales** de la imagen:

```html
<img src="imagenes/rocky.jpg" alt="Rocky sentado en el jardín." width="800" height="600">
```

Estos atributos no son para dar estilo (para adaptar el tamaño se usa CSS), sino para que el navegador conozca la **proporción** y reserve el hueco.

### Carga diferida: `loading="lazy"`

Las imágenes que no se ven al abrir la página (más abajo) pueden cargarse solo cuando el usuario se acerca a ellas, ahorrando datos y tiempo:

```html
<img src="imagenes/galeria-05.jpg" alt="Perros jugando en el patio." width="600" height="400" loading="lazy">
```

!!! tip "Cuándo NO usarla"

    No uses `loading="lazy"` en la imagen principal que aparece nada más cargar la página: retrasaría lo que el usuario ve primero.

### Imágenes adaptables: `srcset` y `<picture>`

Un móvil no necesita una foto de 3000 píxeles. HTML permite ofrecer **varias versiones** y que el navegador elija.

```html
<!-- Distintos tamaños de la misma imagen -->
<img
  src="imagenes/rocky-800.jpg"
  srcset="imagenes/rocky-400.jpg 400w,
          imagenes/rocky-800.jpg 800w,
          imagenes/rocky-1600.jpg 1600w"
  sizes="(max-width: 600px) 100vw, 800px"
  alt="Rocky sentado en el jardín."
  width="800" height="600">
```

Con `<picture>` se pueden ofrecer **formatos distintos** (o imágenes recortadas de otra forma) según el navegador o la pantalla:

```html
<picture>
  <source srcset="imagenes/rocky.avif" type="image/avif">
  <source srcset="imagenes/rocky.webp" type="image/webp">
  <img src="imagenes/rocky.jpg" alt="Rocky sentado en el jardín." width="800" height="600">
</picture>
```

El navegador usa la primera `<source>` que entiende; si no soporta ninguna, usa la `<img>` final (que siempre es obligatoria).

### Figuras con leyenda: `<figure>` y `<figcaption>`

Cuando una imagen necesita **pie de foto**, la forma semánticamente correcta de unirlos es:

```html
<figure>
  <img src="imagenes/coliseo-roma.jpg"
       alt="El Coliseo de Roma bajo un cielo azul brillante."
       width="800" height="533">
  <figcaption>Fig. 1 – El Coliseo de Roma, anfiteatro del Imperio romano construido en el siglo I.</figcaption>
</figure>
```

- `<figure>` indica que imagen y leyenda funcionan como **una unidad** (también sirve para código, citas, diagramas o tablas).
- `<figcaption>` es la leyenda, y debe ser el **primer o último** hijo de `<figure>`.

!!! note "`alt` y `figcaption` no son lo mismo"

    El `alt` describe **lo que se ve** para quien no puede verlo. El `figcaption` aporta información **complementaria** para todos. No copies uno en el otro.

## Práctica guiada

!!! question "Mini sitio con tres archivos"

    1. Crea una carpeta `mi-sitio/` con `index.html`, `sobre-mi.html` y una carpeta `imagenes/` con al menos dos imágenes libres de derechos (por ejemplo, de [Unsplash](https://unsplash.com/) o [Pexels](https://www.pexels.com/)).
    2. En `index.html`, crea un menú con enlaces a ambas páginas y a una web externa que se abra en pestaña nueva.
    3. Inserta una imagen con `<figure>`, `<figcaption>`, `alt`, `width` y `height`.
    4. En `sobre-mi.html`, añade un enlace de ancla que baje a una sección situada al final, y otro que vuelva a `index.html`.
    5. Añade un enlace `mailto:` y una imagen **decorativa** con `alt=""`.

## Resumen

- `<a href="...">` crea enlaces; las rutas pueden ser **absolutas** (otros sitios) o **relativas** (tu sitio).
- `target="_blank"` abre una pestaña nueva; úsalo con `rel="noopener noreferrer"`.
- Los **anclas** (`#id`) llevan a una sección de la misma página o de otra.
- El texto de un enlace debe tener sentido por sí solo; evita "haz clic aquí".
- Toda `<img>` necesita `src` y `alt` (vacío si es decorativa), además de `width` y `height`.
- `loading="lazy"`, `srcset` y `<picture>` mejoran el rendimiento; `<figure>` y `<figcaption>` unen imagen y leyenda.
