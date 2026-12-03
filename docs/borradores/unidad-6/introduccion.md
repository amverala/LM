# 1. Introducción a HTML

## ¿Qué es HTML?

**HTML** (*HyperText Markup Language*, Lenguaje de Marcas de Hipertexto) es el lenguaje estándar con el que se crea y estructura el contenido de las páginas web. Funciona mediante **etiquetas** que delimitan los distintos elementos de un documento: títulos, párrafos, imágenes, enlaces, tablas, formularios...

Un documento HTML es un **archivo de texto plano** (extensión `.html`) que el navegador interpreta para mostrarlo de forma visual e interactiva. Cuando escribes una dirección en el navegador ocurre, de forma simplificada, lo siguiente:

1. El navegador solicita la página a un **servidor web**.
2. El servidor responde con el código HTML (y los recursos asociados: imágenes, hojas de estilo, scripts...).
3. El navegador **interpreta** el HTML, construye una representación en forma de árbol y la dibuja en pantalla.

!!! note "Conexión con la unidad anterior"

    Ese árbol que construye el navegador se llama **DOM** (*Document Object Model*) y es muy parecido al árbol XML que recorrías con XPath. De hecho, XPath también puede aplicarse a documentos HTML. Y el HTML que generabas con XSLT es exactamente el mismo que vas a aprender a escribir ahora.

El estándar lo mantiene actualmente el **WHATWG** (*Web Hypertext Application Technology Working Group*) como *HTML Living Standard*, en colaboración con el **W3C** (*World Wide Web Consortium*). Ya no existen "versiones" numeradas nuevas: el estándar evoluciona de forma continua, aunque se sigue hablando de **HTML5** para referirse al HTML moderno.

## La filosofía de HTML: significado, no apariencia

La regla más importante de esta unidad es que **HTML sirve para dar estructura y significado al contenido, no para definir su aspecto visual**.

Una página web moderna combina tres lenguajes, cada uno con una responsabilidad clara. Una buena analogía es la construcción de una casa:

| Lenguaje | Papel en la casa | Responsabilidad |
|---|---|---|
| **HTML** | El esqueleto | Estructura y significado: "esto es un título", "esto es una lista", "esto es el menú". |
| **CSS** | La decoración | Aspecto: colores, tipografías, tamaños, disposición, adaptación a móvil. |
| **JavaScript** | La electricidad | Comportamiento: reaccionar a acciones del usuario, cargar datos, animar. |

Si escribes `<h1>` no es porque quieras un texto grande, sino porque estás marcando **el título más importante** de la página. Si usas `<ul>` es porque tienes una lista de elementos cuyo orden no importa.

Mantener los tres lenguajes separados hace que el código sea:

- **Más fácil de mantener:** para cambiar el diseño de todo el sitio basta con modificar el CSS.
- **Más accesible:** los lectores de pantalla y los buscadores no "ven" colores, pero entienden perfectamente la estructura semántica.
- **Más flexible:** el mismo HTML puede verse distinto en un ordenador, en un móvil o al imprimirse.

## Breve historia de HTML

| Periodo | Hito |
|---|---|
| **1991-1995** | Tim Berners-Lee, en el CERN, crea HTML para compartir documentos científicos. En 1995 aparece HTML 2.0, el primer estándar. |
| **1997-1999** | El W3C publica HTML 3.2 y HTML 4.01, que promueve separar contenido (HTML) y presentación (CSS). |
| **Años 2000** | Surge **XHTML**, una reformulación de HTML con las reglas estrictas de XML. Su rigidez dificultó su adopción. |
| **2004-2014** | Apple, Mozilla y Opera fundan el WHATWG y desarrollan **HTML5**, que el W3C publica como recomendación en 2014. |
| **Hoy** | HTML es un *Living Standard*: se actualiza de forma continua y los navegadores incorporan las novedades poco a poco. |

### Qué aportó HTML5

HTML5 no fue una simple actualización: eliminó la dependencia de *plugins* como Flash y simplificó la sintaxis. Sus principales novedades:

- **Sintaxis simplificada:** `<!DOCTYPE html>` y `<meta charset="UTF-8">`.
- **Etiquetas semánticas:** `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`...
- **Multimedia nativa:** `audio` y `video`.
- **Formularios modernos:** nuevos tipos de campo (`email`, `date`, `range`...) y validación nativa.
- **Gráficos:** `canvas` y soporte de SVG.
- **APIs de JavaScript:** geolocalización, almacenamiento local (*Web Storage*), *Web Workers*...

## HTML no es XML

Como ya conoces XML, conviene saber en qué se parecen y en qué se diferencian. HTML tiene una sintaxis de etiquetas muy similar, pero es **mucho más permisivo**.

| Aspecto | XML | HTML5 |
|---|---|---|
| Mayúsculas y minúsculas | Distingue (`<A>` ≠ `<a>`) | **No** distingue, pero se escribe siempre en minúscula |
| Etiquetas de cierre | Obligatorias | Algunas son opcionales (`</p>`, `</li>`) y otras no existen (`<br>`, `<img>`) |
| Elementos vacíos | `<br/>` | `<br>` (también se admite `<br />`) |
| Comillas en atributos | Obligatorias | Opcionales si no hay espacios, **pero se recomienda siempre ponerlas** |
| Errores de sintaxis | El procesador se detiene | El navegador **intenta corregirlos** y sigue |
| Etiquetas | Las inventa el autor | Son un conjunto **fijo** definido por el estándar |

!!! warning "Permisivo no significa correcto"

    Que el navegador "perdone" un error no quiere decir que tu código sea válido. Un HTML mal escrito puede verse bien en un navegador y fatal en otro, o resultar inaccesible. En esta unidad escribiremos siempre HTML **bien formado y válido**, con las reglas de XML como buena costumbre: todo en minúsculas, atributos entrecomillados y etiquetas correctamente anidadas.

## Anatomía de una etiqueta

Un **elemento** HTML suele estar formado por una etiqueta de apertura, un contenido y una etiqueta de cierre. La apertura puede llevar **atributos**.

```html
<a href="https://www.w3.org/" title="Sitio del W3C">Visita el W3C</a>
```

- `<a ...>` es la **etiqueta de apertura** y `</a>` la **etiqueta de cierre**.
- `href` y `title` son **atributos**; cada uno tiene un **valor** entre comillas.
- `Visita el W3C` es el **contenido** del elemento.
- Todo el conjunto es un **elemento**.

Algunos elementos son **vacíos** (*void elements*): no tienen contenido ni etiqueta de cierre. Son, por ejemplo, `<br>`, `<hr>`, `<img>` o `<input>`.

```html
<p>Primera línea<br>Segunda línea</p>
<img src="foto.jpg" alt="Una foto de ejemplo">
```

Los elementos se **anidan** formando una jerarquía, igual que en XML. Deben cerrarse en el orden inverso al que se abrieron:

=== "Correcto"

    ```html
    <p>Texto <strong>importante <em>y enfatizado</em></strong>.</p>
    ```

=== "Incorrecto"

    ```html
    <p>Texto <strong>importante <em>y enfatizado</strong></em>.</p>
    ```

### Elementos de bloque y en línea

Los elementos se comportan de dos formas básicas al mostrarse:

- **Elementos de bloque** (`p`, `h1`, `ul`, `table`, `div`...): ocupan todo el ancho disponible y empiezan en una línea nueva.
- **Elementos en línea** (`a`, `strong`, `em`, `img`, `span`...): ocupan solo lo necesario y fluyen dentro del texto.

Regla práctica: un elemento en línea puede ir dentro de uno de bloque (`<p>` con `<strong>`), pero no al revés (no se debe meter un `<p>` dentro de un `<a>` o de un `<strong>`).

## Preparando el entorno de trabajo

Para escribir HTML solo necesitas un editor de texto y un navegador. Sin embargo, un buen entorno te ahorrará mucho tiempo.

!!! example "Configuración recomendada"

    1. Instala **Visual Studio Code**.
    2. Instala la extensión **Live Server**: al guardar el archivo, el navegador se recarga solo.
    3. Instala (opcional) **Prettier** o la extensión *HTML CSS Support* para formatear y autocompletar.
    4. Crea una carpeta de trabajo para la unidad, por ejemplo `html-unidad6/`, y ábrela en VS Code con *Archivo → Abrir carpeta*.
    5. Crea dentro un archivo `index.html`.

En VS Code, escribe `!` en un archivo `.html` vacío y pulsa ++tab++: se generará automáticamente el esqueleto de un documento HTML5 (gracias a *Emmet*).

### Las herramientas de desarrollo del navegador

Todos los navegadores modernos incluyen unas **herramientas de desarrollo** que se abren con ++f12++ (o clic derecho → *Inspeccionar*). Te permiten:

- Ver el **árbol DOM** de la página y comprobar cómo ha interpretado el navegador tu código.
- Detectar **errores** en la consola.
- Probar cambios en vivo, ver cómo se adapta la página a distintos tamaños de pantalla y revisar la accesibilidad.

### Nombres de archivos y carpetas

Para evitar problemas al publicar una web, sigue estas reglas:

- Usa **minúsculas**, sin espacios ni tildes: `nuestros-animales.html`, no `Nuestros Animales.html`.
- Sustituye los espacios por guiones (`-`).
- La página principal de un sitio se llama `index.html`.
- Organiza los recursos en carpetas: `imagenes/`, `css/`, `js/`, `videos/`.

```text
mi-sitio/
├── index.html
├── adoptar.html
├── contacto.html
├── css/
│   └── estilos.css
└── imagenes/
    └── rocky.jpg
```

## Práctica guiada

!!! question "Tu primera página"

    1. Crea un archivo `hola.html` con el esqueleto generado por Emmet (`!` + ++tab++).
    2. Dentro del `<body>`, escribe un título `<h1>` con tu nombre y un párrafo que cuente qué esperas aprender en la unidad.
    3. Abre el archivo con Live Server.
    4. Abre las herramientas de desarrollo con ++f12++ y localiza en el árbol tu `<h1>` y tu `<p>`.
    5. Rompe el código a propósito (por ejemplo, borra una etiqueta de cierre) y observa cómo reacciona el navegador.

## Resumen

- HTML estructura y da **significado** al contenido; CSS le da aspecto y JavaScript comportamiento.
- Un documento HTML es **texto plano** formado por **elementos**, **etiquetas** y **atributos**.
- HTML es **permisivo** a diferencia de XML, pero nosotros escribiremos siempre código bien formado.
- El estándar actual es el *HTML Living Standard*, popularmente llamado **HTML5**.
- Un editor, un navegador y las herramientas de desarrollo (++f12++) son todo lo que necesitas.
