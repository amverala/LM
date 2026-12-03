# 6. Estructura semántica

## ¿Qué significa "semántico"?

HTML5 introdujo etiquetas cuyo propósito **no es cambiar cómo se ven las cosas, sino darles un significado estructural**. Antes se construía todo con `<div>` y la estructura solo se intuía por el nombre de las clases. Compara:

=== "Antes (sin semántica)"

    ```html
    <div id="cabecera">
      <div id="menu">...</div>
    </div>
    <div id="contenido">
      <div class="entrada">...</div>
    </div>
    <div id="pie">...</div>
    ```

=== "Ahora (semántico)"

    ```html
    <header>
      <nav>...</nav>
    </header>
    <main>
      <article>...</article>
    </main>
    <footer>...</footer>
    ```

Las dos versiones se ven igual, pero la segunda **dice qué es cada parte**, y eso beneficia a:

- Los **lectores de pantalla**, que permiten saltar directamente al menú, al contenido principal o al pie.
- Los **buscadores**, que entienden qué es contenido principal y qué es accesorio.
- Los **desarrolladores**, que leen y mantienen el código con más facilidad.

## Las etiquetas de estructura

Imagina una página típica de blog:

``` mermaid
graph TD
    B[body] --> H[header]
    B --> M[main]
    B --> A[aside]
    B --> F[footer]
    H --> N[nav]
    M --> AR[article]
    M --> S[section]
```

| Etiqueta | Significado | Notas |
|---|---|---|
| `<header>` | Cabecera de la página **o de una sección**. | Suele incluir logotipo, título y navegación. |
| `<nav>` | Bloque de enlaces de **navegación principal**. | No hace falta para cualquier grupo de enlaces, solo para los importantes. |
| `<main>` | Contenido **principal y único** de la página. | **Solo uno por página**. No incluye lo que se repite en otras páginas (menú, pie, barra lateral). |
| `<article>` | Contenido **independiente y autocontenido**. | Una noticia, una entrada de blog, un comentario, una ficha de producto. Debería tener sentido por sí solo. |
| `<section>` | Agrupación **temática** de contenido. | Normalmente lleva un encabezado. Es parte de un conjunto mayor. |
| `<aside>` | Contenido **secundario** o tangencial. | Barra lateral, publicidad, biografía del autor, notas. |
| `<footer>` | Pie de página **o de una sección**. | Copyright, contacto, enlaces legales. |
| `<address>` | Información de **contacto** del autor o de la organización. | Dentro de `<footer>` suele usarse bien. |

### Ejemplo completo

```html title="pagina-tipo.html"
<body>
  <header>
    <h1>Logo de la empresa</h1>
    <nav>
      <ul>
        <li><a href="/">Inicio</a></li>
        <li><a href="/servicios">Servicios</a></li>
        <li><a href="/contacto">Contacto</a></li>
      </ul>
    </nav>
  </header>

  <main>
    <article>
      <h2>Título de un artículo del blog</h2>
      <p>Primer párrafo del artículo...</p>
      <p>Otro párrafo con más detalles...</p>
    </article>

    <section>
      <h2>Comentarios</h2>
      <p>Aquí irían los comentarios de los usuarios.</p>
    </section>
  </main>

  <aside>
    <h2>Archivo del blog</h2>
    <ul>
      <li><a href="#">Enero 2026</a></li>
      <li><a href="#">Febrero 2026</a></li>
    </ul>
  </aside>

  <footer>
    <p>&copy; 2026 Mi empresa. Todos los derechos reservados.</p>
  </footer>
</body>
```

## `article` o `section`: ¿cuál uso?

Es la duda más frecuente. Una regla práctica:

!!! question "Pregúntate"

    - ¿Podría **publicarse por separado** (en un RSS, en otra web) y seguir teniendo sentido? → `<article>`.
    - ¿Es **un capítulo o apartado** de algo más grande y necesita su propio título? → `<section>`.
    - ¿Solo necesito un contenedor para aplicar estilos? → `<div>`.

## Anidamiento: cabeceras y pies dentro de artículos

Las etiquetas semánticas son **reutilizables y anidables**. Un `<article>` es una pieza independiente, así que puede (y a menudo debe) tener su propio `<header>` y `<footer>`, distintos de los principales de la página.

```text
<body>
├── <header>   Cabecera principal de la página
├── <main>
│   ├── <article>   Entrada 1
│   │   ├── <header>   Título, autor, fecha
│   │   ├── (contenido)
│   │   └── <footer>   Categorías, compartir
│   └── <article>   Entrada 2
├── <aside>    Barra lateral
└── <footer>   Pie principal de la página
```

```html title="blog.html"
<main>
  <article>
    <header>
      <h2>Aventura en los Alpes suizos</h2>
      <p>Publicado por Juan Pérez el <time datetime="2026-03-15">15 de marzo de 2026</time></p>
    </header>

    <p>El viaje comenzó con un tren panorámico que serpenteaba entre valles verdes...</p>
    <img src="imagenes/alpes.jpg" alt="Montañas nevadas en los Alpes suizos." width="800" height="533">
    <p>...el aire era fresco y puro, una sensación inolvidable.</p>

    <footer>
      <p>Categorías: <a href="#">Viajes</a>, <a href="#">Europa</a></p>
    </footer>
  </article>
</main>
```

## Encabezados dentro de la estructura

Cada `<article>` y `<section>` debería tener un encabezado. El nivel debe seguir la jerarquía del documento:

- `<h1>`: título de la página (uno solo).
- `<h2>`: título de cada gran sección o artículo.
- `<h3>`: subsecciones, y así sucesivamente.

!!! tip "Comprueba la estructura"

    Una forma rápida de verificar que tu jerarquía es lógica: lee **solo los encabezados** de la página, uno tras otro. Deberían formar un índice coherente. Existen extensiones de navegador (*HeadingsMap*, *WAVE*) que lo muestran como un esquema.

## Otras etiquetas útiles

### Contenido desplegable: `<details>` y `<summary>`

Permiten crear controles de "ampliar información" **sin JavaScript**:

```html
<details>
  <summary>¿Puedo adoptar si vivo en un piso?</summary>
  <p>Sí. Valoramos cada caso: lo importante es que el animal reciba atención, paseos y cariño.</p>
</details>
```

El atributo `open` hace que aparezca desplegado inicialmente. Es ideal para preguntas frecuentes.

### Diálogos: `<dialog>`

Representa una ventana emergente o modal. Se abre y cierra con JavaScript (`showModal()` y `close()`), así que lo verás con más detalle cuando estudies programación web.

### Barras de progreso y medidores

```html
<progress value="70" max="100">70 %</progress>
<meter value="6" min="0" max="10">6 de 10</meter>
```

`<progress>` indica el avance de una tarea; `<meter>` muestra un valor dentro de un rango conocido.

### Agrupar con `div` y `span`

Siguen siendo útiles cuando **no existe** una etiqueta con el significado adecuado, pero se usan como último recurso.

## Esquema de decisión

| Si lo que tienes es... | Usa |
|---|---|
| El logotipo y el menú principal | `<header>` + `<nav>` |
| El contenido principal | `<main>` |
| Una noticia o entrada de blog | `<article>` |
| Un apartado temático de una página | `<section>` |
| Una barra lateral | `<aside>` |
| Copyright y enlaces legales | `<footer>` |
| Una imagen con leyenda | `<figure>` + `<figcaption>` |
| Una fecha | `<time>` |
| Un contenedor sin significado | `<div>` / `<span>` |

## Práctica guiada

!!! question "Estructura un blog"

    Crea `blog.html` con una estructura semántica completa:

    1. `<header>` con el nombre del blog y un `<nav>` de tres enlaces.
    2. `<main>` con **dos** `<article>`, cada uno con su propio `<header>` (título y fecha con `<time>`), dos párrafos y un `<footer>` con la categoría.
    3. Un `<aside>` con "Sobre el autor".
    4. Un `<footer>` principal con copyright y `<address>` de contacto.
    5. Revisa que solo hay un `<h1>` y que los encabezados no se saltan niveles.

## Resumen

- Las etiquetas semánticas describen la **función** de cada parte de la página.
- `<main>` es único; `<header>` y `<footer>` pueden aparecer también dentro de `<article>` y `<section>`.
- `<article>` es contenido autónomo; `<section>` es una parte temática de algo mayor.
- Usa `<div>` y `<span>` solo cuando ninguna etiqueta semántica encaje.
- `<details>` y `<summary>` ofrecen desplegables sin JavaScript.
