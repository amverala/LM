# 9. Buenas prácticas y accesibilidad

Has aprendido las etiquetas y la estructura de una página. Ahora vamos un paso más allá para que lo que construyas no solo **funcione**, sino que sea robusto, profesional y utilizable por el mayor número de personas posible.

## 1. Usa la semántica correcta

HTML trata del **significado**. Usar una etiqueta semántica es como etiquetar bien una caja de mudanza: sabes qué contiene sin abrirla.

- **No uses `<div>` para todo.** Antes de escribirlo, pregúntate si existe una etiqueta más específica.
- **No elijas encabezados por su tamaño.** Un solo `<h1>`, y sin saltarse niveles.
- **No uses tablas para maquetar** ni `<br>` para crear espacios.
- **Usa `<button>` para acciones y `<a>` para navegar.** Un enlace lleva a un sitio; un botón hace algo.

```html
<!-- Mal: un div que finge ser botón -->
<div class="boton" onclick="enviar()">Enviar</div>

<!-- Bien -->
<button type="button">Enviar</button>
```

## 2. Accesibilidad web (a11y)

La **accesibilidad** (abreviada *a11y*, por las 11 letras entre la *a* y la *y*) es la práctica de hacer que los sitios web sean utilizables por todas las personas, con independencia de sus capacidades, de su contexto o del dispositivo que usen.

!!! info "¿A quién beneficia?"

    - Personas **ciegas o con baja visión** (lectores de pantalla, ampliación).
    - Personas **sordas o con pérdida auditiva** (subtítulos, transcripciones).
    - Personas con **movilidad reducida** que navegan solo con teclado.
    - Personas con **dificultades cognitivas** o de lectura (dislexia, TDAH).
    - Cualquiera en un **contexto difícil**: sol directo sobre la pantalla, un brazo escayolado, una conexión lenta.

    Además, en España la accesibilidad es un **requisito legal** para las webs de las administraciones públicas y para un número creciente de empresas, y se evalúa con las pautas **WCAG** del W3C.

### Reglas de oro en HTML

| Regla | Cómo |
|---|---|
| **Declara el idioma** | `<html lang="es">`, y `lang` en los fragmentos en otro idioma. |
| **Imágenes con `alt`** | Descriptivo si informa; `alt=""` si es decorativa. |
| **Encabezados jerárquicos** | `h1`…`h6` como índice, sin saltos. |
| **Formularios con `label`** | Cada campo asociado a su etiqueta con `for` e `id`. |
| **Enlaces descriptivos** | Evita "haz clic aquí" o "leer más" sin contexto. |
| **Estructura semántica** | `header`, `nav`, `main`, `footer`: los lectores permiten saltar entre ellas. |
| **Tablas con cabeceras** | `<th scope>` y `<caption>`. |
| **Multimedia con alternativas** | Subtítulos y transcripciones. |
| **Todo usable con teclado** | Se puede llegar a todo con ++tab++ y activarlo con ++enter++. |
| **Contraste suficiente** | Relación mínima de 4,5:1 entre texto y fondo (nivel AA). |
| **No transmitir información solo con el color** | Acompaña con texto o iconos. |

### Atributos ARIA: un recurso de último recurso

**WAI-ARIA** es un conjunto de atributos que añaden información de accesibilidad cuando HTML por sí solo no es suficiente. La regla más importante es:

!!! warning "Primera regla de ARIA"

    **Si existe una etiqueta HTML nativa con el significado que necesitas, úsala en lugar de ARIA.** Un `<button>` ya es accesible; un `<div role="button">` requiere trabajo extra y suele dar problemas.

Algunos atributos que sí conviene conocer:

```html
<!-- Nombre accesible cuando no hay texto visible -->
<button type="button" aria-label="Cerrar menú">✕</button>

<!-- Dos menús de navegación: se distinguen por su nombre -->
<nav aria-label="Principal"> ... </nav>
<nav aria-label="Pie de página"> ... </nav>

<!-- Ocultar un elemento decorativo a los lectores de pantalla -->
<span aria-hidden="true">★</span>

<!-- Indicar la página actual en un menú -->
<a href="adoptar.html" aria-current="page">Adoptar</a>

<!-- Anunciar un mensaje que aparece dinámicamente -->
<p role="status">Formulario enviado correctamente.</p>
```

### Enlace "saltar al contenido"

Quien navega con teclado tendría que pasar por todo el menú en cada página. Un enlace al inicio permite saltarlo:

```html
<body>
  <a class="saltar" href="#contenido">Saltar al contenido principal</a>
  <header> ... </header>
  <main id="contenido"> ... </main>
</body>
```

### Texto solo para lectores de pantalla

A veces hace falta texto que no se vea, pero que se lea. Se consigue con una clase de CSS muy conocida:

```css
.visually-hidden {
  position: absolute;
  width: 1px;
  height: 1px;
  overflow: hidden;
  clip: rect(0 0 0 0);
  white-space: nowrap;
}
```

## 3. Código limpio y mantenible

Un código profesional es fácil de leer, para ti en el futuro y para tus compañeros.

- **Indenta** el código para reflejar el anidamiento (dos espacios por nivel es lo habitual).
- Escribe etiquetas y atributos en **minúsculas**, y atributos **siempre entre comillas**.
- **Cierra** todas las etiquetas que lo requieran.
- **Comenta** el porqué de las decisiones no evidentes, no lo obvio.
- Usa **nombres significativos** en `id` y `class`: `menu-principal` mejor que `caja3`.
- **Separa** HTML, CSS y JavaScript en archivos distintos; evita `style` y `onclick` en línea.
- **No repitas `id`** en un mismo documento.
- Evita las etiquetas y atributos **obsoletos**.

### Etiquetas y atributos obsoletos

Todo lo siguiente aparece en tutoriales antiguos, pero **no debe usarse**: su función corresponde hoy a CSS.

| Obsoleto | Alternativa |
|---|---|
| `<font>`, `<center>`, `<big>`, `<strike>` | CSS |
| `<frame>`, `<frameset>` | `<iframe>` o diseño con CSS |
| `border`, `bgcolor`, `align`, `cellpadding` | CSS |
| `<table>` para maquetar | CSS (Flexbox / Grid) |
| `<b>` y `<i>` para dar importancia | `<strong>` y `<em>` |

## 4. Validar el código

Un código válido es más fiable en todos los navegadores. Puedes comprobarlo con:

- El **validador del W3C**: <https://validator.w3.org/> (por URL, subiendo el archivo o pegando el código).
- Las **herramientas de desarrollo** del navegador (consola y pestaña *Elements*).
- Extensiones de accesibilidad como **WAVE** o **axe DevTools**, y la auditoría de **Lighthouse** en Chrome.

!!! example "Errores típicos que detecta el validador"

    - Falta `alt` en una imagen.
    - Un `<li>` fuera de un `<ul>` u `<ol>`.
    - Dos elementos con el mismo `id`.
    - Un `<p>` dentro de otro `<p>`, o un bloque dentro de un elemento en línea.
    - Falta el `<title>` o el atributo `lang`.
    - Una etiqueta de cierre sin su apertura.

Revisa los avisos del validador de arriba abajo: **un error al principio suele provocar una cascada de errores posteriores**.

## 5. Un primer paso con CSS

Hasta ahora has escrito HTML sin ningún estilo. El aspecto de todos tus ejemplos es el que el navegador aplica por defecto. CSS se estudia a fondo en otra unidad, pero puedes dar un primer paso para que tus páginas sean más agradables.

**Paso 1.** Crea una carpeta `css/` y dentro un archivo `estilos.css`.

**Paso 2.** Enlázalo desde el `<head>` de tus páginas:

```html
<link rel="stylesheet" href="css/estilos.css">
```

**Paso 3.** Copia esta hoja de estilos básica y modifícala a tu gusto:

```css title="css/estilos.css"
/* Reglas generales */
body {
  font-family: system-ui, sans-serif;
  line-height: 1.6;
  max-width: 60rem;      /* ancho máximo de lectura cómodo */
  margin: 0 auto;        /* centra el contenido */
  padding: 1rem;
  color: #222;
}

img, video {
  max-width: 100%;       /* nunca desbordan su contenedor */
  height: auto;
}

a { color: #0b5ed7; }
a:focus-visible { outline: 3px solid #ffbf47; }  /* foco visible para teclado */

/* Cabecera y navegación */
header { border-bottom: 2px solid #ddd; margin-bottom: 1.5rem; }
nav ul { list-style: none; display: flex; gap: 1rem; padding: 0; }

/* Tablas */
table { border-collapse: collapse; width: 100%; }
th, td { border: 1px solid #999; padding: 0.5rem 0.75rem; text-align: left; }
thead th { background: #eee; }

/* Formularios */
fieldset { border: 1px solid #bbb; border-radius: 0.5rem; margin-bottom: 1rem; }
label { display: block; margin-top: 0.5rem; }
button { padding: 0.6rem 1.2rem; font-size: 1rem; cursor: pointer; }

/* Pie de página */
footer { border-top: 2px solid #ddd; margin-top: 2rem; padding-top: 1rem; font-size: 0.9rem; }

/* Utilidades de accesibilidad */
.visually-hidden {
  position: absolute; width: 1px; height: 1px;
  overflow: hidden; clip: rect(0 0 0 0); white-space: nowrap;
}
```

!!! tip "Fíjate en la separación"

    No has tocado el HTML para cambiar el aspecto: el mismo documento se ve distinto solo con cambiar la hoja de estilos. Es exactamente la filosofía de la que hablamos al principio de la unidad (y la misma que separa los datos XML de su transformación XSLT).

## Lista de comprobación final

Antes de dar una página por terminada, revisa:

- [ ] `<!DOCTYPE html>`, `lang`, `charset`, `viewport` y `title` único.
- [ ] Un solo `<h1>` y encabezados sin saltos de nivel.
- [ ] Estructura semántica: `header`, `nav`, `main`, `footer`.
- [ ] Todas las imágenes con `alt`, `width` y `height`.
- [ ] Enlaces con texto descriptivo; los externos con `rel="noopener noreferrer"`.
- [ ] Tablas con `caption`, `thead`, `th scope`.
- [ ] Formularios con `label`, `fieldset`/`legend` y atributos de validación.
- [ ] Código indentado, en minúsculas y sin etiquetas obsoletas.
- [ ] La página se puede recorrer solo con el teclado.
- [ ] El validador del W3C no muestra errores.

## Resumen

- Escribir HTML profesional es **semántico, accesible, limpio y válido**.
- La accesibilidad no es opcional: empieza por el idioma, los `alt`, los `label`, los encabezados y la estructura.
- ARIA solo cuando HTML nativo no basta.
- Valida siempre con el validador del W3C y con herramientas de accesibilidad.
- HTML define el contenido; el aspecto se resuelve con CSS en un archivo aparte.
