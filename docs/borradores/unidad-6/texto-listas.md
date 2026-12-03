# 3. Texto, listas y entidades

## Títulos y párrafos

Para jerarquizar la información, HTML ofrece seis niveles de encabezado, de `<h1>` (el más importante) a `<h6>` (el menos importante).

```html
<h1>Título principal de la página</h1>
<h2>Apartado</h2>
<h3>Subapartado</h3>
<h4>Subsubapartado</h4>

<p>Un párrafo de texto. Cada nuevo párrafo se escribe con otra etiqueta p.</p>
<p>Este es un segundo párrafo.</p>
```

!!! tip "Los encabezados son el índice de tu página"

    Piensa en los encabezados como el índice de un libro. Los lectores de pantalla permiten **saltar de encabezado en encabezado**, así que su orden importa:

    - Usa **un solo `<h1>`** por página (el título principal).
    - No saltes niveles: tras un `<h2>` va un `<h3>`, nunca un `<h4>`.
    - **No elijas el nivel por su tamaño**. Si quieres un texto más pequeño o más grande, eso es trabajo de CSS.

## Formato de texto

### Énfasis e importancia: significado frente a estilo

Aquí está una de las confusiones más habituales. Etiquetas que se ven igual pueden **significar** cosas distintas:

| Etiqueta | Significado | Aspecto habitual | Cuándo usarla |
|---|---|---|---|
| `<strong>` | **Importancia** seria o urgencia | Negrita | Avisos, advertencias, palabras clave críticas. |
| `<b>` | Llamar la atención **sin** más importancia | Negrita | Nombres de producto, palabras clave en un tutorial. |
| `<em>` | **Énfasis** que cambia el sentido de la frase | Cursiva | "Yo *no* he dicho que robaras el dinero". |
| `<i>` | Texto con **tono o voz distinta** | Cursiva | Términos técnicos, palabras en otro idioma, títulos de obras. |

```html
<p><strong>Aviso:</strong> el incumplimiento de esta norma implicará la expulsión.</p>
<p>El framework más popular para esta tarea es <b>React</b>.</p>
<p>Yo <em>no</em> he dicho que hayas robado el dinero.</p>
<p>La expresión latina <i lang="la">de facto</i> significa "de hecho".</p>
```

!!! question "¿Cómo decidir?"

    Pregúntate: *"¿Quiero que esto suene más importante o enfatizado si lo lee una voz sintética?"*. Si la respuesta es sí, usa `<strong>` o `<em>`. Si solo es un cambio visual, usa `<b>` o `<i>` (o, mejor aún, CSS).

### Otras etiquetas de formato

| Etiqueta | Uso | Ejemplo |
|---|---|---|
| `<mark>` | Resaltar texto relevante en un contexto (como un subrayador) | `<mark>acidez</mark>` |
| `<del>` / `<ins>` | Texto eliminado / insertado | `<del>20 €</del> <ins>15 €</ins>` |
| `<sup>` / `<sub>` | Superíndice / subíndice | `m<sup>2</sup>`, `H<sub>2</sub>O` |
| `<small>` | Letra pequeña: avisos legales, copyright | `<small>© 2026</small>` |
| `<abbr>` | Abreviatura con su significado | `<abbr title="World Wide Web Consortium">W3C</abbr>` |
| `<time>` | Fecha u hora legible por máquinas | `<time datetime="2026-12-03">3 de diciembre</time>` |
| `<u>` | Texto con anotación no textual (nombres propios en chino, errores ortográficos...) | Su uso es muy poco frecuente |
| `<br>` | Salto de línea | `Calle Mayor, 1<br>Castelló` |
| `<hr>` | Cambio temático entre párrafos (línea horizontal) | `<hr>` |

!!! warning "Cuidado con `<br>`"

    `<br>` es un elemento vacío: se escribe `<br>` o `<br />`, **nunca** `</br>`. Además, no debe usarse para separar párrafos ni para crear espacio vertical: para eso están `<p>` y CSS. Está pensado para saltos de línea que forman parte del contenido, como una dirección postal o los versos de un poema.

```html
<p>Visita <abbr title="World Wide Web Consortium">W3C</abbr>.
Precio: <del>20 €</del> <ins>15 €</ins>. Superficie: 80 m<sup>2</sup>.
Fórmula del agua: H<sub>2</sub>O. Esto es <mark>importante</mark>.</p>
```

## Texto preformateado y código

Los navegadores **colapsan los espacios en blanco**: varios espacios seguidos o saltos de línea se muestran como uno solo. Para conservar el formato:

- `<pre>`: texto preformateado. Respeta espacios y saltos de línea y usa una fuente monoespaciada.
- `<code>`: fragmento de código dentro de un texto.
- `<kbd>`: tecla o combinación de teclas que debe pulsar el usuario.
- `<samp>`: salida de un programa.
- `<var>`: nombre de variable.

```html
<p>Para guardar, pulsa <kbd>Ctrl</kbd> + <kbd>S</kbd>. La etiqueta <code>&lt;p&gt;</code> crea un párrafo.</p>

<pre><code>while not fin:
    revisar
    comprobar con el cliente
end while</code></pre>
```

Para forzar un espacio horizontal que no se colapse se usa la entidad `&nbsp;` (espacio de no separación), pero **no** debe usarse para maquetar.

## Citas

| Etiqueta | Tipo de cita | Notas |
|---|---|---|
| `<blockquote>` | Cita **larga** en bloque | Admite el atributo `cite` con la URL de la fuente. |
| `<q>` | Cita **corta** en línea | El navegador añade las comillas automáticamente. |
| `<cite>` | **Título de una obra** o nombre de la fuente | No es la cita en sí, sino su referencia. |

```html
<blockquote cite="https://www.ejemplo.org/discurso">
  <p>Las palabras pueden ser como rayos X si se usan bien: lo atraviesan todo.</p>
  <footer>— <cite>Un mundo feliz</cite>, Aldous Huxley</footer>
</blockquote>

<p>Como dijo Julio César: <q>La suerte está echada</q>.</p>
```

## Entidades

Las **entidades** permiten escribir caracteres que el navegador podría confundir con código o que no están en el teclado. Empiezan por `&` y terminan en `;`.

| Entidad | Resultado | Descripción |
|---|:---:|---|
| `&lt;` | `<` | Menor que |
| `&gt;` | `>` | Mayor que |
| `&amp;` | `&` | *Ampersand* |
| `&quot;` | `"` | Comillas dobles |
| `&nbsp;` | (espacio) | Espacio de no separación |
| `&copy;` | © | Copyright |
| `&reg;` | ® | Marca registrada |
| `&trade;` | ™ | *Trade mark* |
| `&euro;` | € | Euro |
| `&hellip;` | … | Puntos suspensivos |

!!! note "Con UTF-8 muchos símbolos se pueden escribir directamente"

    Si el archivo está guardado en UTF-8 puedes escribir `©`, `€`, `ñ` o `á` directamente. Las entidades son **imprescindibles** solo para `<`, `>` y `&`, que tienen significado especial en HTML. Si no las escapas, el navegador interpretará `<` como el comienzo de una etiqueta.

## Listas

Las listas son perfectas para enumerar elementos. Cada ítem va dentro de un `<li>`.

### Lista no ordenada

Cuando el **orden no importa**. Se muestran con viñetas.

```html
<h4>Lista de la compra</h4>
<ul>
  <li>Leche</li>
  <li>Pan</li>
  <li>Huevos</li>
</ul>
```

### Lista ordenada

Cuando el **orden es importante**. Se numeran automáticamente.

```html
<h4>Pasos para hacer un pastel</h4>
<ol>
  <li>Mezclar los ingredientes</li>
  <li>Hornear durante 30 minutos</li>
  <li>Dejar enfriar y decorar</li>
</ol>
```

Los atributos de `<ol>` permiten personalizar la numeración:

| Atributo | Efecto | Ejemplo |
|---|---|---|
| `start` | Número inicial | `<ol start="5">` |
| `reversed` | Cuenta atrás | `<ol reversed>` |
| `type` | Tipo de numeración (`1`, `a`, `A`, `i`, `I`) | `<ol type="a">` |

### Listas anidadas

Una lista puede contener otra. La sublista va **dentro** de un `<li>`, nunca directamente dentro del `<ul>`:

```html
<ul>
  <li>Frutas
    <ul>
      <li>Manzana</li>
      <li>Naranja</li>
    </ul>
  </li>
  <li>Verduras</li>
</ul>
```

### Lista de definiciones

Asocia **términos** con sus **descripciones**. Es útil para glosarios, metadatos o fichas de datos.

- `<dl>`: contiene la lista.
- `<dt>`: el término.
- `<dd>`: su definición o descripción.

```html
<dl>
  <dt>Etiqueta</dt>
  <dd>Marca de apertura o cierre de un elemento, como <code>&lt;p&gt;</code>.</dd>
  <dt>Elemento</dt>
  <dd>Conjunto formado por la etiqueta de apertura, su contenido y la de cierre.</dd>
</dl>
```

!!! tip "Los menús de navegación son listas"

    Un menú de navegación es, semánticamente, una **lista de enlaces**. Por eso se escribe con `<ul>` dentro de un `<nav>`, como verás en el apartado de estructura semántica.

## Agrupar sin significado: `div` y `span`

Cuando no existe una etiqueta con el significado adecuado, se usan dos contenedores **neutros**:

- `<div>`: contenedor de **bloque**.
- `<span>`: contenedor **en línea**.

Se utilizan sobre todo para aplicar estilos con CSS (mediante `class`) o para scripts.

```html
<div class="aviso">
  <p>Es importante consultar con un profesional si sufres <span class="destacado">acidez estomacal</span>.</p>
</div>
```

!!! warning "No abuses de `div`"

    Antes de escribir un `<div>` pregúntate si existe una etiqueta más específica (`header`, `nav`, `article`, `section`, `footer`, `ul`...). Un documento lleno de `div` funciona, pero no comunica su estructura.

## Práctica guiada

!!! question "Receta de cocina"

    Crea el archivo `receta.html` con una receta. Debe incluir:

    1. Un `<h1>` con el nombre del plato y una `<time>` con el tiempo de preparación.
    2. Un párrafo de introducción con alguna palabra en `<em>` y otra en `<strong>`.
    3. Un `<h2>` *Ingredientes* con una lista **no ordenada** (anida una sublista en algún ingrediente).
    4. Un `<h2>` *Preparación* con una lista **ordenada**.
    5. Una cita (`<blockquote>`) con un consejo de un cocinero famoso, citando la fuente con `<cite>`.
    6. El tamaño del molde con un superíndice (por ejemplo, `20 cm<sup>2</sup>`) y el coste aproximado de la receta usando la entidad `&euro;`.

## Resumen

- Los encabezados `<h1>`–`<h6>` forman el **índice** del documento: un solo `<h1>` y sin saltar niveles.
- `<strong>` y `<em>` tienen **significado**; `<b>` e `<i>` son solo estilísticas.
- `<br>` es un elemento vacío; `</br>` no es válido.
- `<pre>` y `<code>` conservan el formato; `<blockquote>`, `<q>` y `<cite>` marcan citas.
- Las **entidades** (`&lt;`, `&gt;`, `&amp;`...) permiten escribir caracteres especiales.
- Usa `<ul>`, `<ol>` y `<dl>` según el tipo de contenido; `<div>` y `<span>` solo cuando nada más encaje.
