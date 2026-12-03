# 2. Estructura de un documento

## El esqueleto mínimo de HTML5

HTML5 simplificó mucho la estructura mínima de un documento válido. Este es el esqueleto que usarás como punto de partida en todas las páginas:

```html title="esqueleto.html"
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Título de la página</title>
</head>
<body>
  <!-- Todo el contenido visible de la página va aquí -->
</body>
</html>
```

### Análisis de cada parte

`<!DOCTYPE html>`
:   Es la **primera línea** del documento. Indica al navegador que debe interpretar la página como HTML5 y no en "modo de compatibilidad" con versiones antiguas. No es una etiqueta HTML, es una declaración. Compara su sencillez con la de XHTML 1.0:

    ```html
    <!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
      "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
    ```

`<html lang="es">`
:   Es el **elemento raíz**, como el elemento raíz de un documento XML. El atributo `lang` indica el idioma principal; lo usan los lectores de pantalla (para elegir la pronunciación correcta), los traductores automáticos y los buscadores.

`<head>`
:   Contiene los **metadatos**: información *sobre* la página que no se muestra directamente en ella.

`<body>`
:   Contiene **todo el contenido visible**: textos, imágenes, vídeos, formularios...

!!! note "Un solo head y un solo body"

    Un documento tiene exactamente un `<head>` y un `<body>`, en ese orden, dentro de `<html>`. Es el mismo principio que un documento XML bien formado: un único elemento raíz con una estructura jerárquica clara.

## El contenido de `<head>`

Los elementos imprescindibles son tres:

| Elemento | Función |
|---|---|
| `<meta charset="UTF-8">` | Codificación de caracteres. UTF-8 admite acentos, `ñ`, símbolos y prácticamente cualquier alfabeto. Debe aparecer **en los primeros 1024 bytes** del documento. |
| `<meta name="viewport" ...>` | Indica al navegador móvil cómo ajustar el ancho y la escala. Es imprescindible para el diseño adaptable (*responsive*). |
| `<title>` | Título que aparece en la pestaña del navegador, en los marcadores y como enlace en los resultados de Google. |

!!! warning "Guarda siempre el archivo en UTF-8"

    Declarar `charset="UTF-8"` no basta: el archivo también debe estar **guardado** con esa codificación. VS Code lo hace por defecto. Si ves caracteres raros como `Ã±` en lugar de `ñ`, la codificación declarada y la real no coinciden.

### Buenos títulos

El `<title>` es uno de los elementos más importantes para el SEO. Debe ser **único en cada página**, descriptivo y breve (en torno a 60 caracteres):

- :material-close: `Página 1`
- :material-close: `Inicio`
- :material-check: `Adopta a Rocky - Refugio Huellas de Esperanza`

## Metadatos para buscadores y redes sociales

El `<head>` es el "centro de control" de la página. Con unas pocas etiquetas más puedes mejorar cómo la ven los buscadores y las redes sociales.

### Descripción para buscadores (SEO)

Cuando buscas algo en Google, cada resultado muestra un título (normalmente tu `<title>`) y un texto descriptivo debajo. Puedes sugerir ese texto con `meta name="description"`:

```html
<meta name="description" content="La receta definitiva de tarta de queso al horno: cremosa, jugosa y con base de galleta.">
```

Una buena descripción tiene entre 120 y 160 caracteres, resume el contenido y anima a hacer clic.

### Icono de la página (favicon)

Es el pequeño icono que aparece junto al título en la pestaña, en los marcadores y en el historial. Aporta identidad visual y profesionalidad.

```html
<!-- Método más común: PNG o SVG -->
<link rel="icon" href="imagenes/logo.png" type="image/png">
<link rel="icon" href="imagenes/logo.svg" type="image/svg+xml">

<!-- Método tradicional -->
<link rel="icon" href="favicon.ico" type="image/x-icon">
```

### Metaetiquetas para redes sociales (Open Graph)

Cuando alguien comparte un enlace en WhatsApp, LinkedIn, Facebook o X, la plataforma genera una vista previa. El protocolo **Open Graph** te permite controlar qué título, descripción e imagen aparecen.

| Etiqueta | Propósito |
|---|---|
| `og:title` | Título de la vista previa (suele coincidir con `<title>`). |
| `og:description` | Descripción (suele coincidir con la *meta description*). |
| `og:image` | URL **completa** de la imagen que se mostrará. |
| `og:url` | URL canónica de la página. |

### Un `<head>` completo

```html title="head-completo.html"
<head>
  <!-- Metadatos esenciales -->
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <!-- Título y descripción (pestaña y buscadores) -->
  <title>Guía definitiva para el cultivo de tomates en casa</title>
  <meta name="description" content="Aprende a cultivar tus propios tomates, desde la siembra hasta la cosecha.">

  <!-- Favicon -->
  <link rel="icon" href="imagenes/favicon.png" type="image/png">

  <!-- Hoja de estilos (se verá al final de la unidad) -->
  <link rel="stylesheet" href="css/estilos.css">

  <!-- Open Graph para redes sociales -->
  <meta property="og:title" content="Guía definitiva para el cultivo de tomates en casa">
  <meta property="og:description" content="Aprende a cultivar tus propios tomates.">
  <meta property="og:image" content="https://www.ejemplo.com/imagenes/tomates-portada.jpg">
  <meta property="og:url" content="https://www.ejemplo.com/guias/cultivo-tomates">
</head>
```

## Otros elementos de `<head>`

| Elemento | Uso |
|---|---|
| `<link rel="stylesheet" href="...">` | Enlaza una hoja de estilos CSS externa. |
| `<style>` | Incluye CSS directamente en el documento. |
| `<script src="..." defer></script>` | Carga un script de JavaScript. `defer` hace que se ejecute cuando el HTML ya está cargado. |
| `<meta name="author" content="...">` | Autor de la página. |
| `<meta name="robots" content="noindex">` | Pide a los buscadores que **no** indexen la página. |
| `<base href="...">` | URL base para todas las rutas relativas (se usa poco). |

## Comentarios

Los comentarios se escriben igual que en XML y no se muestran en la página:

```html
<!-- Esto es un comentario: el navegador lo ignora -->
```

Úsalos para explicar el **porqué** de una decisión o para delimitar bloques grandes. No comentes lo obvio.

!!! warning "Los comentarios son públicos"

    Cualquiera puede ver el código fuente de tu página (++ctrl+u++). No escribas nunca contraseñas, datos personales ni notas internas en los comentarios.

## Atributos globales

Hay atributos que pueden usarse en **cualquier** elemento HTML. Los más importantes:

| Atributo | Descripción |
|---|---|
| `id` | Identificador **único** en el documento. Sirve para enlaces de ancla, `label for`, CSS y JavaScript. |
| `class` | Una o varias clases (separadas por espacios) para aplicar estilos o seleccionar elementos. |
| `lang` | Idioma del elemento (`<span lang="en">fair play</span>`). |
| `title` | Texto de ayuda que aparece al pasar el ratón. No debe contener información esencial. |
| `hidden` | Oculta el elemento. |
| `style` | CSS en línea. Se desaconseja salvo casos puntuales. |
| `data-*` | Datos personalizados (`data-precio="12"`) para usar desde JavaScript. |

```html
<p id="aviso" class="importante destacado" lang="es">Texto del aviso.</p>
```

## Práctica guiada

!!! question "Completa tu esqueleto"

    Partiendo del archivo `hola.html` de la práctica anterior:

    1. Cambia el `<title>` por uno descriptivo y único.
    2. Añade una `meta description` de unos 140 caracteres.
    3. Añade un favicon (puedes crear un PNG pequeño o descargar uno libre de derechos).
    4. Añade tres metaetiquetas Open Graph (`og:title`, `og:description`, `og:image`).
    5. Comprueba en las herramientas de desarrollo (pestaña *Elements*) que todo aparece dentro del `<head>`.

## Resumen

- Todo documento HTML5 empieza con `<!DOCTYPE html>`, tiene un único `<html lang="...">` y dos hijos: `<head>` y `<body>`.
- El `<head>` contiene **metadatos**: `charset`, `viewport` y `title` son imprescindibles.
- `meta description`, el favicon y Open Graph mejoran el SEO y la presencia en redes sociales.
- Los atributos globales (`id`, `class`, `lang`...) funcionan en cualquier elemento.
