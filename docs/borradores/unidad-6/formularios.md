# 7. Formularios

Los formularios son la forma en que una página web **recoge información del usuario**: registros, búsquedas, contacto, compras, encuestas... HTML5 los mejoró mucho con nuevos tipos de campo y validación nativa, sin necesidad de JavaScript para los casos básicos.

## El elemento `<form>`

Un `<form>` es el contenedor de todos los controles. Sus atributos más importantes:

| Atributo | Descripción |
|---|---|
| `action` | URL del programa en el servidor que **procesará** los datos al enviarlos. |
| `method` | Método HTTP de envío: `get` o `post`. |
| `enctype` | Codificación de los datos. Con subida de archivos es `multipart/form-data`. |
| `autocomplete` | `on` / `off`: permite o no que el navegador rellene automáticamente. |
| `novalidate` | Desactiva la validación nativa del navegador. |

```html
<form action="/registrar" method="post">
  <!-- Aquí van los controles -->
</form>
```

!!! note "`GET` frente a `POST`"

    - **GET:** los datos viajan **en la URL** (`?nombre=Ana&edad=20`). Se usa para búsquedas y consultas: la URL se puede guardar y compartir. No debe usarse con datos sensibles.
    - **POST:** los datos viajan **en el cuerpo** de la petición. Se usa para registros, contacto, contraseñas o cualquier acción que modifique algo en el servidor.

    En esta unidad los formularios **no procesan datos** (eso requiere un servidor y un lenguaje de programación), pero es importante que sepas escribirlos correctamente.

## Etiquetas y campos

Cada campo de un formulario debe tener tres cosas fundamentales:

1. Un **`<label>`** que lo describa.
2. Un **`id`** único, que enlaza el campo con su etiqueta.
3. Un **`name`**, que es el nombre con el que viajará el dato al servidor.

```html
<label for="nombre">Nombre completo:</label>
<input type="text" id="nombre" name="nombre">
```

El atributo `for` del `<label>` debe coincidir con el `id` del campo. Ventajas:

- Al hacer clic en el texto, el cursor va al campo (o se marca la casilla): **zona de clic mayor**.
- Los lectores de pantalla anuncian la etiqueta al llegar al campo.

!!! warning "Un `placeholder` NO sustituye a un `label`"

    El texto de ejemplo desaparece al escribir y suele tener poco contraste. Si no hay `<label>`, el usuario olvida qué debía escribir. El `placeholder` es una **ayuda adicional**, nunca la única descripción.

También puedes envolver el campo con el `label` (sin `for`/`id`), aunque la forma explícita es la más habitual y robusta:

```html
<label>
  Nombre completo:
  <input type="text" name="nombre">
</label>
```

## Tipos de `<input>`

El elemento `<input>` es el más versátil. Su comportamiento cambia según el atributo `type`.

### Texto

| Tipo | Uso |
|---|---|
| `text` | Texto de una línea (valor por defecto). |
| `password` | Texto oculto con puntos. |
| `email` | Correo electrónico. El navegador valida el formato y muestra un teclado adecuado en el móvil. |
| `tel` | Teléfono. No valida formato, pero muestra teclado numérico en móviles. |
| `url` | Dirección web. Valida que tenga formato de URL. |
| `search` | Campo de búsqueda; algunos navegadores añaden un botón para borrar. |

```html
<label for="correo">Correo electrónico:</label>
<input type="email" id="correo" name="correo" placeholder="nombre@ejemplo.com">

<label for="telefono">Teléfono:</label>
<input type="tel" id="telefono" name="telefono" placeholder="600 123 456">

<label for="web">Sitio web:</label>
<input type="url" id="web" name="web" placeholder="https://www.ejemplo.com">
```

### Texto largo: `<textarea>`

No es un `<input>`, tiene su propia etiqueta de apertura y cierre. El texto que contiene es el valor inicial.

```html
<label for="mensaje">Mensaje:</label>
<textarea id="mensaje" name="mensaje" rows="5" cols="40" maxlength="500"></textarea>
```

### Opciones de selección

**Botones de radio** (`radio`): permiten elegir **una sola opción** de un grupo. Todos los de un mismo grupo comparten el mismo `name`.

```html
<fieldset>
  <legend>¿Dónde vives?</legend>
  <input type="radio" id="piso" name="vivienda" value="piso">
  <label for="piso">Piso</label>

  <input type="radio" id="casa" name="vivienda" value="casa" checked>
  <label for="casa">Casa con jardín</label>
</fieldset>
```

**Casillas de verificación** (`checkbox`): permiten marcar **cero, una o varias** opciones, o una única opción de sí/no.

```html
<fieldset>
  <legend>Me interesa adoptar...</legend>
  <input type="checkbox" id="perro" name="interes" value="perro">
  <label for="perro">Un perro</label>

  <input type="checkbox" id="gato" name="interes" value="gato">
  <label for="gato">Un gato</label>
</fieldset>
```

**Listas desplegables** (`<select>`): una lista de opciones.

```html
<label for="provincia">Provincia:</label>
<select id="provincia" name="provincia">
  <option value="">-- Elige una --</option>
  <optgroup label="Comunitat Valenciana">
    <option value="CS">Castellón</option>
    <option value="V">Valencia</option>
    <option value="A">Alicante</option>
  </optgroup>
  <option value="M">Madrid</option>
</select>
```

- `<optgroup>` agrupa opciones.
- `selected` marca la opción inicial; `multiple` permite elegir varias.
- El `value` es lo que se envía; el texto de `<option>` es lo que ve el usuario.

**Lista con sugerencias** (`<datalist>`): el usuario escribe libremente, pero se le proponen valores.

```html
<label for="raza">Raza:</label>
<input type="text" id="raza" name="raza" list="razas">
<datalist id="razas">
  <option value="Labrador">
  <option value="Pastor alemán">
  <option value="Mestizo">
</datalist>
```

### Números, rangos, fechas y horas

| Tipo | Uso | Atributos útiles |
|---|---|---|
| `number` | Valor numérico | `min`, `max`, `step` |
| `range` | Control deslizante | `min`, `max`, `step` |
| `date` | Fecha | `min`, `max` |
| `time` | Hora | `min`, `max` |
| `datetime-local` | Fecha y hora (sin zona horaria) | `min`, `max` |
| `month` / `week` | Mes y año / semana y año | |

```html
<label for="cantidad">Cantidad (1-10):</label>
<input type="number" id="cantidad" name="cantidad" min="1" max="10" value="1">

<label for="nivel">Nivel de satisfacción:</label>
<input type="range" id="nivel" name="nivel" min="0" max="100" step="10">

<label for="cita">Fecha de la visita:</label>
<input type="date" id="cita" name="cita" min="2026-12-04">
```

### Tipos especiales

| Tipo | Uso |
|---|---|
| `file` | Selección de archivos (con `accept` se filtran los tipos; con `multiple`, varios). |
| `color` | Selector de color. |
| `hidden` | Campo **no visible**; su valor se envía igualmente. |

```html
<label for="foto">Sube una foto:</label>
<input type="file" id="foto" name="foto" accept="image/png, image/jpeg">

<input type="hidden" name="origen" value="web-adopciones">
```

!!! warning "`hidden` no es seguro"

    Cualquiera puede ver y modificar un campo oculto desde las herramientas de desarrollo. Nunca guardes en él datos que deban ser de confianza (precios, permisos...). **Todo dato que llega al servidor debe volver a validarse allí.**

## Botones

| Opción | Descripción |
|---|---|
| `<button type="submit">` | Envía el formulario. |
| `<button type="reset">` | Restablece los campos a su valor inicial (se usa poco: es fácil pulsarlo sin querer). |
| `<button type="button">` | Botón genérico sin comportamiento propio (se programa con JavaScript). |

También existen `<input type="submit">` o `<input type="reset">`, pero se prefiere `<button>`:

```html
<!-- input: solo admite texto plano, mediante value -->
<input type="submit" value="Enviar solicitud">

<!-- button: admite contenido HTML (texto, iconos, énfasis...) -->
<button type="submit">Enviar solicitud</button>
<button type="submit"><strong>Adoptar</strong> ahora</button>
```

!!! tip "Pon siempre `type` en los botones"

    Un `<button>` sin `type` dentro de un formulario se comporta como `type="submit"`. Si quieres un botón que no envíe nada, escribe `type="button"` de forma explícita.

## Agrupar controles: `<fieldset>` y `<legend>`

Cuando el formulario crece, conviene organizar los campos relacionados:

- `<fieldset>`: agrupa controles. Los navegadores dibujan un borde alrededor.
- `<legend>`: título del grupo. Debe ser el **primer hijo** del `<fieldset>`.

Es también una cuestión de **accesibilidad**: al entrar en el primer campo del grupo, el lector de pantalla anuncia la leyenda. Es **imprescindible** en grupos de radios y de casillas, porque da contexto a cada opción.

```html
<form action="/registrar" method="post">
  <fieldset>
    <legend>Datos de acceso</legend>
    <label for="usuario">Usuario:</label>
    <input type="text" id="usuario" name="usuario">

    <label for="pass">Contraseña:</label>
    <input type="password" id="pass" name="password">
  </fieldset>

  <fieldset>
    <legend>Información personal</legend>
    <label for="nombre">Nombre completo:</label>
    <input type="text" id="nombre" name="nombre">

    <label for="mail">Correo electrónico:</label>
    <input type="email" id="mail" name="mail">
  </fieldset>

  <button type="submit">Crear cuenta</button>
</form>
```

## Validación nativa

HTML5 permite validar los datos **en el navegador**, antes de enviarlos, con atributos:

| Atributo | Función |
|---|---|
| `required` | El campo es **obligatorio**. |
| `placeholder` | Texto de ayuda que desaparece al escribir. |
| `pattern` | **Expresión regular** que debe cumplir el valor. |
| `min` / `max` | Valores mínimo y máximo (números, fechas, rangos). |
| `minlength` / `maxlength` | Longitud mínima y máxima del texto. |
| `step` | Incremento permitido en campos numéricos. |
| `readonly` | El campo se ve y se envía, pero no se puede modificar. |
| `disabled` | El campo está desactivado y **no se envía**. |
| `autofocus` | El cursor se sitúa en el campo al cargar la página. |
| `autocomplete` | Pistas para el autocompletado (`name`, `email`, `tel`...). |

```html
<form action="/registrar" method="post">
  <label for="dni">DNI:</label>
  <input type="text" id="dni" name="dni"
         required
         pattern="[0-9]{8}[A-Za-z]"
         title="8 números seguidos de una letra"
         placeholder="12345678Z">

  <label for="edad">Edad:</label>
  <input type="number" id="edad" name="edad" min="18" max="99" required>

  <label for="clave">Contraseña (mínimo 8 caracteres):</label>
  <input type="password" id="clave" name="clave" minlength="8" required autocomplete="new-password">

  <input type="checkbox" id="terminos" name="terminos" required>
  <label for="terminos">Acepto los términos y condiciones</label>

  <button type="submit">Registrarse</button>
</form>
```

!!! note "Con `pattern`, añade siempre `title`"

    El navegador muestra el `title` como parte del mensaje de error, de modo que el usuario sepa **qué formato** se espera.

!!! warning "La validación del navegador no basta"

    Se puede saltar con las herramientas de desarrollo, con otro programa o desactivando JavaScript. Mejora la experiencia, **pero no es una medida de seguridad**: el servidor debe validar siempre los datos.

## Formularios accesibles y usables

Un buen formulario es fácil de entender y de rellenar. Algunas reglas:

- **Un `<label>` visible para cada campo**, con `for` e `id` coincidentes.
- **Agrupa** radios y casillas con `<fieldset>` y `<legend>`.
- Marca los campos obligatorios de forma clara (y explícalo al principio: "los campos marcados con * son obligatorios").
- Usa el **tipo correcto** (`email`, `tel`, `date`...): mejora la validación y el teclado móvil.
- Usa `autocomplete` para que el navegador rellene datos habituales.
- Explica el formato esperado **antes** del campo, no solo cuando falla.
- Ordena los campos de forma lógica; usa un solo botón principal de envío.
- Mensajes de error **claros** y que no dependan solo del color rojo.

## Ejemplo completo

```html title="contacto.html"
<form action="/contacto" method="post">
  <p>Los campos marcados con <span aria-hidden="true">*</span><span class="visually-hidden">asterisco</span> son obligatorios.</p>

  <fieldset>
    <legend>Tus datos</legend>

    <p>
      <label for="c-nombre">Nombre completo *</label><br>
      <input type="text" id="c-nombre" name="nombre" required autocomplete="name">
    </p>

    <p>
      <label for="c-email">Correo electrónico *</label><br>
      <input type="email" id="c-email" name="email" required autocomplete="email">
    </p>

    <p>
      <label for="c-tel">Teléfono (opcional)</label><br>
      <input type="tel" id="c-tel" name="telefono" autocomplete="tel">
    </p>
  </fieldset>

  <fieldset>
    <legend>Tu consulta</legend>

    <p>
      <label for="c-motivo">Motivo</label><br>
      <select id="c-motivo" name="motivo">
        <option value="adopcion">Quiero adoptar</option>
        <option value="voluntariado">Quiero ser voluntario/a</option>
        <option value="otro">Otro</option>
      </select>
    </p>

    <p>
      <label for="c-mensaje">Mensaje</label><br>
      <textarea id="c-mensaje" name="mensaje" rows="5" cols="40"></textarea>
    </p>
  </fieldset>

  <p>
    <input type="checkbox" id="c-priv" name="privacidad" required>
    <label for="c-priv">He leído y acepto la <a href="privacidad.html">política de privacidad</a> *</label>
  </p>

  <button type="submit">Enviar mensaje</button>
</form>
```

## Práctica guiada

!!! question "Encuesta de satisfacción"

    Crea `encuesta.html` con un formulario que incluya:

    1. Un grupo con **radios** para elegir cómo conociste el refugio (con `<fieldset>` y `<legend>`).
    2. Un `<input type="range">` para valorar la atención recibida de 0 a 10.
    3. Un grupo de **casillas** con los servicios usados.
    4. Un `<select>` con `<optgroup>`.
    5. Un campo de fecha de la visita con `max` igual a hoy.
    6. Un `<textarea>` para comentarios con `maxlength`.
    7. Nombre y correo **obligatorios**, con `placeholder`.
    8. Un botón de envío `<button type="submit">`.

    Comprueba la validación intentando enviarlo vacío.

## Resumen

- `<form>` agrupa los controles; `method` y `action` definen cómo y dónde se envían los datos.
- Cada campo necesita `<label for>` + `id` + `name`.
- HTML5 ofrece tipos de campo específicos (`email`, `tel`, `date`, `range`, `number`...) y atributos de validación (`required`, `pattern`, `min`, `max`...).
- `<fieldset>` y `<legend>` organizan y dan contexto, sobre todo a radios y casillas.
- Se prefiere `<button>` frente a `<input type="submit">`.
- La validación del navegador mejora la experiencia, pero **no sustituye** a la del servidor.
