# 11. Actividades evaluables

## Proyecto: sitio web del refugio «Huellas de Esperanza»

!!! info "Datos de la actividad"

    - **Duración estimada:** 2,5 horas.
    - **Modalidad:** individual.
    - **Entrega:** carpeta comprimida (`.zip`) con el sitio completo.
    - **Puntuación:** 10 puntos (más hasta 1 punto extra por los retos opcionales).

### Planteamiento

Vas a construir el sitio web de un refugio de animales ficticio, **«Huellas de Esperanza»**. No se trata de practicar etiquetas aisladas, sino de combinar **todo lo aprendido** en un conjunto coherente: estructura semántica, texto, listas, imágenes, tablas, formularios, multimedia y accesibilidad.

El sitio tiene **tres páginas** enlazadas entre sí:

| Página | Archivo | Contenido principal |
|---|---|---|
| **Inicio** | `index.html` | Presentación del refugio, listado de animales en adopción y horario de visitas. |
| **Adoptar a Rocky** | `adoptar.html` | Ficha completa de un perro con foto, características, ficha técnica y formulario de adopción. |
| **Contacto** | `contacto.html` | Datos de contacto, mapa, vídeo, preguntas frecuentes y formulario de voluntariado. |

### Estructura de carpetas obligatoria

```text
huellas-de-esperanza/
├── index.html
├── adoptar.html
├── contacto.html
├── css/
│   └── estilos.css
├── imagenes/
│   ├── logo.svg (o .png)
│   ├── rocky.jpg
│   └── ...
└── videos/ (opcional)
```

!!! warning "Rutas y nombres"

    Todas las rutas deben ser **relativas**. Los nombres de archivos, en minúsculas y sin espacios ni tildes. Si abres el sitio desde otra carpeta o ordenador, debe verse exactamente igual.

---

## Requisitos comunes a las tres páginas

Todas las páginas deben cumplir:

1. **Esqueleto HTML5 correcto**: `<!DOCTYPE html>`, `lang="es"`, `charset`, `viewport`.
2. **`<title>` único y descriptivo** en cada página y una `meta description` distinta en cada una.
3. **Favicon** enlazado.
4. **Estructura semántica**: `<header>` con el nombre del refugio y un `<nav>` con una lista de enlaces a las tres páginas; un único `<main>`; y un `<footer>` con copyright (`&copy;`), un enlace a «Política de privacidad» y una `<address>` de contacto.
5. **Menú de navegación** idéntico en las tres páginas, con `aria-current="page"` en el enlace de la página actual.
6. **Enlace «Saltar al contenido principal»** al principio del `<body>` (`href="#contenido"`).
7. **Un solo `<h1>`** por página y encabezados sin saltar niveles.
8. **Hoja de estilos externa** `css/estilos.css` enlazada desde las tres páginas (puedes partir de la de [Buenas prácticas](buenas-practicas.md#5-un-primer-paso-con-css) y personalizarla).
9. Todas las imágenes con `alt` adecuado, `width` y `height`.
10. Código **indentado**, en minúsculas y **sin errores en el validador del W3C**.

---

## Página 1: `index.html` (Inicio)

### Boceto

```text
+------------------------------------------------------------+
| [Saltar al contenido principal]                            |
+------------------------------------------------------------+
| HEADER: [logo] REFUGIO "HUELLAS DE ESPERANZA"              |
| NAV:    Inicio | Adoptar a Rocky | Contacto                |
+------------------------------------------------------------+
| MAIN                                                       |
|  H1: Bienvenido a Huellas de Esperanza                     |
|  Párrafo de presentación (con <strong> y <em>)             |
|                                                            |
|  SECTION  H2: Animales en adopción                         |
|   +-----------------+ +-----------------+ +--------------+ |
|   | ARTICLE         | | ARTICLE         | | ARTICLE      | |
|   | H3 Rocky        | | H3 Luna         | | H3 Kiwi      | |
|   | FIGURE (foto)   | | FIGURE (foto)   | | FIGURE       | |
|   | descripción     | | descripción     | | descripción  | |
|   | [Conocer a ...] | | (enlace)        | | (enlace)     | |
|   +-----------------+ +-----------------+ +--------------+ |
|                                                            |
|  SECTION  H2: Horario de visitas                           |
|   TABLE con CAPTION, THEAD, TBODY y colspan/rowspan        |
+------------------------------------------------------------+
| ASIDE: H2 Cómo ayudar  (lista no ordenada de 3 formas)     |
+------------------------------------------------------------+
| FOOTER: © 2026 Refugio ...  | Política de privacidad       |
|         ADDRESS: calle, teléfono (tel:), correo (mailto:)  |
+------------------------------------------------------------+
```

### Requisitos específicos

- Un **párrafo de presentación** con al menos un `<strong>` y un `<em>` usados con su significado correcto.
- **Tres `<article>`** (uno por animal), cada uno con su `<h3>`, un `<figure>` con `<figcaption>`, una breve descripción y un enlace descriptivo. El de Rocky enlaza a `adoptar.html`; los otros dos pueden enlazar a `#` por ahora.
- Una **tabla de horarios** con `<caption>`, `<thead>` con `scope="col"`, `<tbody>` con `<th scope="row">`, y al menos **una celda con `colspan`** y **otra con `rowspan`** (por ejemplo, un día «Cerrado» o una franja «Con cita previa»).
- Un `<aside>` con una **lista no ordenada** de formas de ayudar (voluntariado, donaciones, apadrinamiento), en la que al menos un elemento enlace a `contacto.html#voluntariado`.
- En el pie, un enlace `mailto:` y un enlace `tel:`.

---

## Página 2: `adoptar.html` (Adoptar a Rocky)

Esta página recoge el ejercicio clásico de la ficha de adopción.

### Boceto

```text
+------------------------------------------------------------+
| HEADER + NAV (igual que en el resto de páginas)            |
+------------------------------------------------------------+
| MAIN                                                       |
|  H1: ¡Conoce a Rocky!                                      |
|  FIGURE: foto de Rocky + FIGCAPTION "Fig. 1. ..."          |
|  Párrafos con la descripción                               |
|                                                            |
|  H2: Características     -> UL (4 elementos)               |
|  H2: Ficha técnica       -> TABLE (th scope="row" + td)    |
|  H2: Datos de salud      -> DL (lista de definiciones)     |
|                                                            |
|  H2: ¿Quieres darle un hogar a Rocky?  (id="formulario")   |
|  FORM > FIELDSET > LEGEND "Tus datos de contacto"          |
|     Nombre completo      [ ______________ ] *              |
|     Correo electrónico   [ ______________ ] *              |
|     Teléfono             [ ______________ ]                |
|     ¿Dónde vives?  (o) Piso (o) Casa con jardín (o) Finca  |
|     ¿Tienes otros animales? [Selector desplegable]         |
|     Fecha preferida de visita [ dd/mm/aaaa ]               |
|     Cuéntanos por qué quieres adoptarlo [textarea]         |
|     [ ] Acepto la política de privacidad *                 |
|     [ ENVIAR SOLICITUD ]                                   |
+------------------------------------------------------------+
| FOOTER                                                     |
+------------------------------------------------------------+
```

!!! tip "Texto de apoyo"

    Puedes usar y ampliar este texto: «Rocky es un mestizo de golden retriever de 2 años lleno de energía y amor. Es un compañero ideal para familias activas que disfrutan de la naturaleza. Fue rescatado de una situación difícil, pero su increíble capacidad de recuperación y su carácter noble lo han convertido en el favorito de todos los voluntarios.»

### Requisitos específicos

- `<h1>` con el título, `<figure>` con la foto (busca una imagen libre de derechos y **cita la fuente** en el `<figcaption>`), y dos o más párrafos.
- **Lista de características** (`<h2>` + `<ul>`) con cuatro elementos.
- **Ficha técnica** (`<h2>` + `<table>`) con `<caption>`, y filas para raza, edad, peso, vacunado y esterilizado, usando `<th scope="row">` y `<td>`.
- **Lista de definiciones** (`<dl>`) con al menos tres términos de salud o cuidados (por ejemplo, *Alimentación*, *Ejercicio diario*, *Veterinario habitual*).
- **Formulario de adopción** con `id="formulario"`, un `<fieldset>` con `<legend>` y los campos:
    - Nombre (`type="text"`, obligatorio), correo (`type="email"`, obligatorio) y teléfono (`type="tel"`), todos con `<label for>` y `placeholder`.
    - Tipo de vivienda: **grupo de radios** (con su propio `<fieldset>` anidado o `role="radiogroup"`).
    - Otros animales en casa: `<select>` con una opción inicial vacía y al menos tres opciones.
    - Fecha de visita: `type="date"` con un valor `min`.
    - Motivo: `<textarea>` con `maxlength`.
    - Casilla de privacidad **obligatoria**.
    - Botón `<button type="submit">`.

---

## Página 3: `contacto.html` (Contacto)

### Boceto

```text
+------------------------------------------------------------+
| HEADER + NAV                                               |
+------------------------------------------------------------+
| MAIN                                                       |
|  H1: Contacto                                              |
|                                                            |
|  SECTION  H2: Cómo llegar                                  |
|    Datos de contacto en ADDRESS                            |
|    IFRAME con el mapa (title, loading="lazy")              |
|                                                            |
|  SECTION  H2: Conoce el refugio                            |
|    FIGURE > VIDEO (controls, poster, track) o AUDIO        |
|    + transcripción en un DETAILS                           |
|                                                            |
|  SECTION  H2: Preguntas frecuentes                         |
|    3 x DETAILS/SUMMARY                                     |
|                                                            |
|  SECTION  H2 id="voluntariado": Hazte voluntario/a         |
|    FORM con FIELDSET/LEGEND                                |
+------------------------------------------------------------+
| FOOTER                                                     |
+------------------------------------------------------------+
```

### Requisitos específicos

- **Mapa** incrustado con `<iframe>` (por ejemplo, de OpenStreetMap) con `title` descriptivo y `loading="lazy"`.
- **Multimedia**: un `<video>` (con `controls`, `poster`, `width`/`height` y al menos un `<source>`) **o** un `<audio>` con `controls`. Si usas vídeo con voz, añade un `<track>` de subtítulos; en cualquier caso, ofrece una **transcripción** o descripción textual dentro de un `<details>`.
    - Si no dispones de un archivo propio, usa un recurso libre de derechos y cita la fuente.
- **Preguntas frecuentes**: tres bloques `<details>`/`<summary>` (por ejemplo, *¿Puedo adoptar si vivo en un piso?*, *¿Qué cuesta adoptar?*, *¿Puedo visitar el refugio sin cita?*).
- **Formulario de voluntariado** (en una sección con `id="voluntariado"`):
    - Nombre y correo obligatorios; teléfono opcional.
    - Edad con `type="number"` (`min="18"`, `max="99"`, obligatoria).
    - Disponibilidad: casillas con `<fieldset>`/`<legend>` (*Mañanas*, *Tardes*, *Fines de semana*), todas con el mismo `name`.
    - Tareas de interés: `<select multiple>` o `<datalist>`.
    - Nivel de compromiso: `<input type="range">` de horas semanales (1-20) con una etiqueta que lo explique.
    - Un campo `type="file"` para adjuntar un currículum (`accept=".pdf"`).
    - Casilla de privacidad obligatoria y botón de envío.

---

## Fases de trabajo recomendadas

!!! example "Plan de trabajo sugerido (2,5 horas)"

    | Fase | Tarea | Tiempo |
    |---|---|:---:|
    | 1 | Crear la estructura de carpetas, el esqueleto común (cabecera, menú, pie) y la hoja de estilos base. | 20 min |
    | 2 | Escribir `adoptar.html` con la ficha completa. | 35 min |
    | 3 | Escribir `index.html` con artículos, tabla y aside. | 30 min |
    | 4 | Escribir `contacto.html` con mapa, multimedia, FAQ y formulario. | 35 min |
    | 5 | Pasar el validador del W3C, revisar accesibilidad y corregir. | 20 min |
    | 6 | Preparar la entrega (comprobar rutas, comprimir). | 10 min |

!!! tip "Trabaja de forma ordenada"

    Crea primero el esqueleto común en una página y **cópialo** a las otras dos. Después ve rellenando el `<main>` de cada una. Prueba con Live Server cada pocos minutos para detectar errores pronto.

---

## Retos opcionales (hasta 1 punto extra)

!!! success "Reto 1 · Anclas en el menú (0,25 puntos)"

    Haz que, en `adoptar.html`, el menú tenga un enlace «Solicitar adopción» que lleve **directamente al formulario** de la misma página (`#formulario`), y que en `index.html` aparezca un enlace a `contacto.html#voluntariado`.

!!! success "Reto 2 · Imágenes adaptables (0,25 puntos)"

    Usa `<picture>` con al menos dos formatos (por ejemplo, WebP y JPEG) y `srcset`/`sizes` en la imagen principal de Rocky.

!!! success "Reto 3 · Diseño propio (0,25 puntos)"

    Personaliza `estilos.css` con una **paleta de colores propia**, mantén un contraste suficiente (comprueba que cumple AA) y consigue que el menú y la cuadrícula de tres animales se adapten correctamente a un móvil.

!!! success "Reto 4 · Conexión con XSLT (0,25 puntos)"

    Crea un documento `animales.xml` con los datos de al menos cuatro animales (nombre, especie, edad, descripción, foto) y una hoja `animales.xsl` que, aplicando lo aprendido en la unidad anterior, **genere el HTML** de la lista de animales de `index.html` (una `<article>` por cada animal). Entrega el XML, el XSL y el HTML resultante.

---

## Entrega

1. Comprueba que el sitio funciona al abrirlo desde otra carpeta (rutas relativas).
2. Valida las **tres páginas** en <https://validator.w3.org/> y haz una **captura** de cada resultado sin errores.
3. Crea un archivo `LEEME.txt` con tu nombre, la fuente de las imágenes y vídeos que no sean tuyos y los retos que has realizado.
4. Comprime la carpeta con el nombre `apellido-nombre-unidad6.zip` y súbela a la tarea del aula virtual.

!!! warning "Antes de entregar"

    - Todas las imágenes del proyecto deben ser **de uso libre** (Unsplash, Pexels, Pixabay, Wikimedia Commons...) o propias, y la fuente debe indicarse.
    - No se evaluarán sitios con rutas absolutas del tipo `C:\...`.
    - Una entrega **idéntica o muy similar** a la de otro compañero o compañera se calificará con 0 a ambas.

---

## Rúbrica de evaluación

| Criterio | Descripción | Puntos |
|---|---|:---:|
| **Estructura y metadatos** | Esqueleto HTML5 correcto en las tres páginas; `lang`, `charset`, `viewport`, `title` y `description` únicos; favicon; hoja de estilos enlazada. | 1,5 |
| **Semántica y jerarquía** | Uso correcto de `header`, `nav`, `main`, `article`, `section`, `aside`, `footer`; un solo `<h1>`; encabezados sin saltos; menú consistente con `aria-current`. | 1,5 |
| **Texto, listas, enlaces e imágenes** | Etiquetas de texto con su significado (`strong`, `em`...), listas adecuadas, enlaces internos/externos/ancla/`mailto`/`tel` correctos, imágenes con `alt`, `width`, `height` y `figure`. | 2 |
| **Tablas** | Horario y ficha técnica con `caption`, `thead`/`tbody`, `scope`, `colspan` y `rowspan` bien utilizados. | 1 |
| **Formularios** | Tipos de campo adecuados, `label` asociados, `fieldset`/`legend`, validación nativa (`required`, `pattern`, `min`/`max`...), agrupación de radios y casillas. | 2 |
| **Multimedia y contenido incrustado** | `iframe`, `video` o `audio` bien configurados y con alternativa textual; `details`/`summary`. | 0,5 |
| **Accesibilidad y buenas prácticas** | Enlace «saltar al contenido», contraste, teclado, código limpio, sin etiquetas obsoletas. | 1 |
| **Validación y organización** | Cero errores en el validador del W3C; estructura de carpetas, rutas relativas y entrega correctas. | 0,5 |
| **Total** | | **10** |

### Niveles de logro por criterio

| Nivel | Descripción |
|---|---|
| **Excelente (100 %)** | Cumple todos los requisitos sin errores y con detalles de calidad adicionales. |
| **Bien (75 %)** | Cumple casi todo; errores menores (algún `alt` pobre, un `label` sin `for`...). |
| **Suficiente (50 %)** | Cumple lo esencial, con varios errores o requisitos que faltan. |
| **Insuficiente (25 % o menos)** | Faltan elementos básicos o hay errores graves de estructura. |

!!! failure "Errores que penalizan especialmente"

    - Usar tablas para maquetar.
    - Imágenes sin `alt`.
    - Campos de formulario sin `label`.
    - Elegir encabezados por su tamaño y no por su jerarquía.
    - Usar `<div>` en lugar de las etiquetas semánticas que correspondan.
    - Etiquetas o atributos obsoletos (`<center>`, `<font>`, `border`, `align`...).
    - Rutas absolutas del sistema de archivos.
