# 10.1 Actividades voluntarias: texto, enlaces e imágenes

Estas actividades no se califican, pero sirven para afianzar los contenidos antes de la actividad evaluable. Inténtalas **sin mirar la solución**: crea un archivo `.html`, ábrelo en el navegador y valida el resultado en el [validador del W3C](https://validator.w3.org/). Después compara con la solución propuesta (hay muchas formas válidas de resolver cada ejercicio).

!!! tip "Cómo trabajar"

    Parte siempre del esqueleto HTML5 completo (`!` + ++tab++ en VS Code) y guarda cada ejercicio en su propio archivo: `ejercicio-1.html`, `ejercicio-2.html`...

---

## Ejercicio 1. Caza los errores

El siguiente documento contiene **al menos siete errores** (de sintaxis, de buenas prácticas o de accesibilidad). Localízalos y corrígelos.

```html title="ejercicio-1.html"
<html>
<head>
  <title>Página</title>
</head>
<body>
  <h1>Mi mascota</h1>
  <h4>Presentación</h4>
  <p>Mi perro se llama <b>Toby</b> y es muy <i>importante</i> para mí.
  <img src="C:\fotos\toby.jpg">
  <p>Más información <a href=info.html>haz clic aquí</a></br>
  <ul>
    <p>Le gusta correr</p>
    <li>Le gusta comer</li>
  </ul>
</body>
</html>
```

??? success "Solución"

    Errores encontrados:

    1. Falta `<!DOCTYPE html>`.
    2. Falta `lang` en `<html>`.
    3. Falta `<meta charset="UTF-8">` (y el `viewport`); el `<title>` no es descriptivo.
    4. Se salta de `<h1>` a `<h4>`: debería ser `<h2>`.
    5. `<i>` se usa para dar énfasis a «importante»: debe ser `<em>` (el `<b>` en el nombre de la mascota sí es aceptable, porque es solo estilístico).
    6. La imagen usa una ruta absoluta de Windows (no funcionará al publicar), no tiene `alt` ni dimensiones.
    7. El primer `<p>` no está cerrado; el enlace tiene el valor sin comillas, el texto "haz clic aquí" no es descriptivo y `</br>` no es válido (debe ser `<br>`, aunque aquí ni siquiera es necesario).
    8. Dentro del `<ul>` hay un `<p>`, y solo se permiten `<li>`.

    Versión corregida:

    ```html
    <!DOCTYPE html>
    <html lang="es">
    <head>
      <meta charset="UTF-8">
      <meta name="viewport" content="width=device-width, initial-scale=1.0">
      <title>Toby, mi mascota</title>
    </head>
    <body>
      <h1>Mi mascota</h1>
      <h2>Presentación</h2>
      <p>Mi perro se llama <b>Toby</b> y es muy <em>importante</em> para mí.</p>
      <img src="imagenes/toby.jpg" alt="Toby, un perro marrón, corriendo por el campo." width="600" height="400">
      <p>Más información en la <a href="info.html">página de datos de Toby</a>.</p>
      <ul>
        <li>Le gusta correr</li>
        <li>Le gusta comer</li>
      </ul>
    </body>
    </html>
    ```

---

## Ejercicio 2. Proceso de maquetado

Crea una página que muestre exactamente este contenido:

> El proceso de **maquetado** de una página Web™ consta de:
>
> 1. Reunión con el cliente
> 2. Boceto HTML
> 3. Posicionado de elementos
> 4. Alojamiento y pago
>
> El pseudocódigo podría ser:
>
>     while not fin:
>         revisar
>         comprobar con el cliente
>     end while

**Requisitos:** usa la entidad para el símbolo ™, una lista ordenada y `<pre>` con `<code>` para el pseudocódigo.

??? success "Solución"

    ```html
    <!DOCTYPE html>
    <html lang="es">
    <head>
      <meta charset="UTF-8">
      <meta name="viewport" content="width=device-width, initial-scale=1.0">
      <title>Proceso de maquetado</title>
    </head>
    <body>
      <p>El proceso de <strong>maquetado</strong> de una página Web&trade; consta de:</p>

      <ol>
        <li>Reunión con el cliente</li>
        <li>Boceto HTML</li>
        <li>Posicionado de elementos</li>
        <li>Alojamiento y pago</li>
      </ol>

      <p>El pseudocódigo podría ser:</p>
      <pre><code>while not fin:
        revisar
        comprobar con el cliente
    end while</code></pre>
    </body>
    </html>
    ```

    Observa que dentro de `<pre>` **no se debe indentar** el contenido para que quede alineado con el resto del código: los espacios se muestran tal cual.

---

## Ejercicio 3. Glosario de términos web

Crea un glosario con una **lista de definiciones** que incluya al menos cuatro términos: *HTML*, *CSS*, *navegador* y *servidor*. Requisitos:

- La primera vez que aparezca la sigla *HTML* o *CSS*, usa `<abbr>` con su significado completo en `title`.
- Incluye una cita larga con `<blockquote>` (con `cite`) y una cita corta con `<q>`.
- Termina con una nota en `<small>` indicando la fecha con `<time>`.

??? success "Solución"

    ```html
    <h1>Glosario de términos web</h1>

    <dl>
      <dt><abbr title="HyperText Markup Language">HTML</abbr></dt>
      <dd>Lenguaje de marcas con el que se estructura el contenido de las páginas web.</dd>

      <dt><abbr title="Cascading Style Sheets">CSS</abbr></dt>
      <dd>Lenguaje que define el aspecto visual de un documento HTML.</dd>

      <dt>Navegador</dt>
      <dd>Programa que solicita, interpreta y muestra las páginas web.</dd>

      <dt>Servidor</dt>
      <dd>Ordenador que almacena sitios web y responde a las peticiones de los navegadores.</dd>
    </dl>

    <blockquote cite="https://www.w3.org/standards/webdesign/">
      <p>La web es una plataforma abierta cuyo contenido debe poder ser accedido por todas las personas.</p>
    </blockquote>

    <p>Como se suele decir: <q>HTML es el esqueleto de la web</q>.</p>

    <p><small>Última revisión: <time datetime="2026-12-03">3 de diciembre de 2026</time>.</small></p>
    ```

---

## Ejercicio 4. Rutas relativas

Dada esta estructura de carpetas:

```text
sitio/
├── index.html
├── contacto.html
├── css/
│   └── estilos.css
├── imagenes/
│   ├── logo.svg
│   └── fotos/
│       └── equipo.jpg
└── blog/
    ├── indice.html
    └── 2026/
        └── articulo.html
```

Escribe la ruta que habría que poner en cada caso:

1. En `index.html`, el `href` que enlaza a `blog/indice.html`.
2. En `index.html`, el `src` de la imagen `equipo.jpg`.
3. En `blog/2026/articulo.html`, el `href` para volver a `index.html`.
4. En `blog/2026/articulo.html`, el `href` de la hoja de estilos `estilos.css`.
5. En `blog/indice.html`, el `src` del logotipo.
6. En `blog/indice.html`, el enlace a `articulo.html`.
7. En `contacto.html`, el enlace a `articulo.html`.

??? success "Solución"

    1. `blog/indice.html`
    2. `imagenes/fotos/equipo.jpg`
    3. `../../index.html` (hay que subir dos niveles: `2026` y `blog`)
    4. `../../css/estilos.css`
    5. `../imagenes/logo.svg`
    6. `2026/articulo.html`
    7. `blog/2026/articulo.html`

---

## Ejercicio 5. Mejora los textos `alt`

Reescribe estos atributos `alt` para que sean adecuados. Justifica cada cambio.

```html
<img src="grafico.png" alt="gráfico">
<img src="foto1.jpg" alt="IMG_0023.jpg">
<img src="adorno.svg" alt="línea decorativa azul">
<a href="inicio.html"><img src="logo.png" alt="logo"></a>
<img src="mapa.png" alt="mapa de la imagen del mapa donde se ve cómo llegar">
```

(Contexto: el gráfico muestra que las adopciones subieron un 20 % en 2026; la foto es de una voluntaria paseando perros; el adorno es una línea separadora; el logo es el del refugio «Huellas de Esperanza»; el mapa indica el camino desde la estación hasta el refugio.)

??? success "Solución"

    ```html
    <img src="grafico.png" alt="Gráfico de barras: las adopciones aumentaron un 20 % en 2026.">
    <img src="foto1.jpg" alt="Una voluntaria pasea a tres perros por un camino de tierra.">
    <img src="adorno.svg" alt="">
    <a href="inicio.html"><img src="logo.png" alt="Huellas de Esperanza, ir a la página de inicio"></a>
    <img src="mapa.png" alt="Mapa del recorrido a pie desde la estación de tren hasta el refugio, de unos diez minutos.">
    ```

    - **Gráfico:** debe transmitir la información que contiene, no solo decir que es un gráfico.
    - **Foto:** se describe el contenido; un nombre de archivo no informa a nadie.
    - **Adorno:** es decorativo, así que `alt=""` hace que el lector de pantalla lo ignore.
    - **Logo enlazado:** el `alt` describe el **destino** del enlace.
    - **Mapa:** nunca se empieza con "imagen de" o "mapa de la imagen" (el lector ya anuncia que es una imagen); se explica qué comunica.

---

## Ejercicio 6. Artículo largo con índice

Crea un artículo sobre la historia de internet con:

- Un `<h1>` y **tres secciones** con `<h2>`: *Los inicios*, *La web*, *La era móvil*.
- Un **índice** al principio con enlaces de ancla a cada sección.
- Al final de cada sección, un enlace "Volver al índice".
- Un enlace externo a la web del W3C que se abra en pestaña nueva de forma segura.
- Una imagen con `<figure>` y `<figcaption>`.

??? success "Solución"

    ```html
    <body>
      <h1 id="inicio">Historia de internet</h1>

      <nav aria-label="Índice del artículo">
        <ol>
          <li><a href="#inicios">Los inicios</a></li>
          <li><a href="#web">La web</a></li>
          <li><a href="#movil">La era móvil</a></li>
        </ol>
      </nav>

      <section>
        <h2 id="inicios">Los inicios</h2>
        <p>En los años sesenta nació ARPANET, la red de la que descendería internet...</p>
        <p><a href="#inicio">Volver al índice</a></p>
      </section>

      <section>
        <h2 id="web">La web</h2>
        <p>En 1991, Tim Berners-Lee publicó la primera página web. Hoy los estándares los mantiene el
          <a href="https://www.w3.org/" target="_blank" rel="noopener noreferrer">W3C</a>.</p>
        <figure>
          <img src="imagenes/primer-servidor.jpg"
               alt="Ordenador NeXT usado como primer servidor web, con una nota que dice «Esta máquina es un servidor»."
               width="600" height="450">
          <figcaption>Fig. 1 – El ordenador que alojó el primer sitio web, en el CERN.</figcaption>
        </figure>
        <p><a href="#inicio">Volver al índice</a></p>
      </section>

      <section>
        <h2 id="movil">La era móvil</h2>
        <p>Con los teléfonos inteligentes, el acceso a la web dejó de depender del ordenador de sobremesa...</p>
        <p><a href="#inicio">Volver al índice</a></p>
      </section>
    </body>
    ```
