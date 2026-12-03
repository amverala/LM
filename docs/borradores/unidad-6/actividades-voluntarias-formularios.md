# 10.3 Actividades voluntarias: formularios

!!! info "Sobre las soluciones de versiones anteriores"

    Estos ejercicios actualizan los de cursos anteriores. En aquellas soluciones había errores que conviene no repetir: usar **casillas** (`checkbox`) donde el enunciado pedía **botones de radio** (una sola opción), cerrar un `<select>` antes de tiempo (`<select id="sueldo"></select>` seguido de las `<option>`), y dejar casi todos los campos sin `name`, con lo que no se enviaría ningún dato. Aquí se corrigen y se añade validación nativa.

Ninguno de los formularios necesita servidor: basta con que el navegador los muestre y los valide. Comprueba siempre que al hacer clic en una etiqueta se activa el campo correspondiente.

---

## Ejercicio 1. Datos fiscales

Crea un formulario con **dos grupos** (`fieldset` con `legend`):

**Datos fiscales**: situación laboral, con tres opciones **excluyentes** (solo se puede elegir una): *En paro*, *Autónomo/a* y *Por cuenta ajena*.

**Datos personales**:

- Nombre y apellidos (texto, obligatorios).
- Sueldo: lista desplegable con *Más de 400 €*, *Menos de 400 €* y *Variable*.
- Tres casillas independientes: *Con enfermedad profesional*, *Con padres a cargo* y *Con hijos a cargo*.

??? success "Solución"

    ```html
    <form action="#" method="post">
      <fieldset>
        <legend>Datos fiscales</legend>

        <input type="radio" id="en-paro" name="situacion" value="paro" required>
        <label for="en-paro">En paro</label><br>

        <input type="radio" id="autonomo" name="situacion" value="autonomo">
        <label for="autonomo">Autónomo/a</label><br>

        <input type="radio" id="ajena" name="situacion" value="ajena">
        <label for="ajena">Por cuenta ajena</label>
      </fieldset>

      <fieldset>
        <legend>Datos personales</legend>

        <p>
          <label for="nombre">Nombre</label>
          <input type="text" id="nombre" name="nombre" required>
        </p>
        <p>
          <label for="apellidos">Apellidos</label>
          <input type="text" id="apellidos" name="apellidos" required>
        </p>
        <p>
          <label for="sueldo">Sueldo</label>
          <select id="sueldo" name="sueldo">
            <option value="mas400">Más de 400 €</option>
            <option value="menos400">Menos de 400 €</option>
            <option value="variable">Variable</option>
          </select>
        </p>

        <input type="checkbox" id="enfermedad" name="enfermedad">
        <label for="enfermedad">Con enfermedad profesional</label><br>

        <input type="checkbox" id="padres" name="padres">
        <label for="padres">Con padres a cargo</label><br>

        <input type="checkbox" id="hijos" name="hijos">
        <label for="hijos">Con hijos a cargo</label>
      </fieldset>

      <button type="submit">Enviar</button>
    </form>
    ```

    Claves: los **radios comparten `name`** (`situacion`), de modo que solo uno puede estar marcado; las casillas son independientes y por eso cada una tiene su propio `name`.

---

## Ejercicio 2. Intereses y descripción

Crea un formulario de perfil profesional con:

- Una lista de **selección múltiple** con los sectores *Automoción*, *Metal*, *Informática* y *Finanzas* (con *Metal* y *Finanzas* preseleccionados).
- Tres casillas: *Autónomo/a*, *Por cuenta ajena* y *No sabe*.
- Un área de texto "Describa su función", con texto de ayuda (`placeholder`), un máximo de 300 caracteres y 5 filas visibles.

Todo dentro de un `fieldset` con leyenda "Perfil profesional".

??? success "Solución"

    ```html
    <form action="#" method="post">
      <fieldset>
        <legend>Perfil profesional</legend>

        <p>
          <label for="sectores">Sectores (mantén Ctrl pulsada para elegir varios)</label><br>
          <select id="sectores" name="sectores" multiple size="4">
            <option value="automocion">Automoción</option>
            <option value="metal" selected>Metal</option>
            <option value="informatica">Informática</option>
            <option value="finanzas" selected>Finanzas</option>
          </select>
        </p>

        <input type="checkbox" id="autonomo" name="tipo" value="autonomo">
        <label for="autonomo">Autónomo/a</label>

        <input type="checkbox" id="ajena" name="tipo" value="ajena">
        <label for="ajena">Por cuenta ajena</label>

        <input type="checkbox" id="nosabe" name="tipo" value="nosabe">
        <label for="nosabe">No sabe</label>

        <p>
          <label for="funcion">Describa su función</label><br>
          <textarea id="funcion" name="funcion" rows="5" cols="40" maxlength="300"
                    placeholder="Escriba aquí..."></textarea>
        </p>
      </fieldset>

      <button type="submit">Guardar perfil</button>
    </form>
    ```

    Las tres casillas comparten `name="tipo"` porque forman un mismo grupo en el que se pueden marcar varias; el servidor recibirá una lista de valores.

---

## Ejercicio 3. Datos laborales con respuesta condicionada

Crea un formulario con dos grupos:

**Laboral**:

- Casillas: *Por cuenta ajena* y *Autónomo/a*.
- Pregunta "¿Alguna vez has trabajado en el extranjero?" con dos radios: *Sí* y *No*.
- Si respondes que sí, una lista desplegable para indicar dónde: *Dentro de la UE*, *En Asia*, *En Hispanoamérica*, *En EE. UU.* y *En otro lugar*.

**Personal**:

- Apellidos y nombre.
- *Conocimientos sobre*: lista múltiple con *Informática*, *Conducción*, *Finanzas* y *Leyes*.

??? success "Solución"

    ```html
    <form action="#" method="post">
      <fieldset>
        <legend>Laboral</legend>

        <input type="checkbox" id="cuenta-ajena" name="contrato" value="ajena">
        <label for="cuenta-ajena">Por cuenta ajena</label>

        <input type="checkbox" id="autonomo" name="contrato" value="autonomo">
        <label for="autonomo">Autónomo/a</label>

        <fieldset>
          <legend>¿Has trabajado alguna vez en el extranjero?</legend>

          <input type="radio" id="ext-si" name="extranjero" value="si">
          <label for="ext-si">Sí</label>

          <label for="lugar" class="visually-hidden">Lugar</label>
          <select id="lugar" name="lugar">
            <option value="ue">Dentro de la UE</option>
            <option value="asia">En Asia</option>
            <option value="hispanoamerica">En Hispanoamérica</option>
            <option value="eeuu">En EE. UU.</option>
            <option value="otro">En otro lugar</option>
          </select>
          <br>

          <input type="radio" id="ext-no" name="extranjero" value="no">
          <label for="ext-no">No</label>
        </fieldset>
      </fieldset>

      <fieldset>
        <legend>Personal</legend>

        <p>
          <label for="nombre">Apellidos y nombre</label>
          <input type="text" id="nombre" name="nombre" required>
        </p>

        <p>
          <label for="conocimientos">Conocimientos sobre</label><br>
          <select id="conocimientos" name="conocimientos" multiple size="4">
            <option value="informatica">Informática</option>
            <option value="conduccion">Conducción</option>
            <option value="finanzas">Finanzas</option>
            <option value="leyes">Leyes</option>
          </select>
        </p>
      </fieldset>

      <button type="submit">Enviar</button>
    </form>
    ```

    Hacer que el desplegable solo aparezca si eliges "Sí" requiere JavaScript (se estudia más adelante). En HTML puro, puedes dejarlo siempre visible y explicarlo en la etiqueta ("solo si has respondido Sí"). Los `fieldset` pueden anidarse, como aquí, para agrupar una pregunta con sus opciones.

---

## Ejercicio 4. Formulario de registro con validación

Crea un formulario de alta de socio de un club que **use el tipo de campo más adecuado** para cada dato y validación nativa:

| Dato | Requisitos |
|---|---|
| Nombre de usuario | Obligatorio, entre 4 y 15 caracteres. |
| Correo electrónico | Obligatorio. |
| Contraseña | Obligatoria, mínimo 8 caracteres. |
| DNI | Obligatorio, 8 números y una letra (`pattern`), con `title` explicativo. |
| Teléfono | Opcional. |
| Fecha de nacimiento | Obligatoria; debe ser anterior a hoy. |
| Edad deseada de las actividades | Control deslizante de 6 a 18 años. |
| Foto de perfil | Archivo; solo PNG o JPEG. |
| Aceptación de las condiciones | Casilla obligatoria. |

??? success "Solución"

    ```html
    <form action="#" method="post" enctype="multipart/form-data">
      <fieldset>
        <legend>Alta de socio</legend>

        <p>
          <label for="usuario">Nombre de usuario (4-15 caracteres)</label><br>
          <input type="text" id="usuario" name="usuario" required minlength="4" maxlength="15" autocomplete="username">
        </p>

        <p>
          <label for="email">Correo electrónico</label><br>
          <input type="email" id="email" name="email" required autocomplete="email" placeholder="nombre@ejemplo.com">
        </p>

        <p>
          <label for="clave">Contraseña (mínimo 8 caracteres)</label><br>
          <input type="password" id="clave" name="clave" required minlength="8" autocomplete="new-password">
        </p>

        <p>
          <label for="dni">DNI</label><br>
          <input type="text" id="dni" name="dni" required
                 pattern="[0-9]{8}[A-Za-z]" title="8 números seguidos de una letra, sin espacios"
                 placeholder="12345678Z">
        </p>

        <p>
          <label for="tel">Teléfono (opcional)</label><br>
          <input type="tel" id="tel" name="telefono" autocomplete="tel">
        </p>

        <p>
          <label for="nacimiento">Fecha de nacimiento</label><br>
          <input type="date" id="nacimiento" name="nacimiento" required max="2026-12-02">
        </p>

        <p>
          <label for="edad">Edad deseada para las actividades (6 a 18 años)</label><br>
          <input type="range" id="edad" name="edad" min="6" max="18" value="12">
        </p>

        <p>
          <label for="foto">Foto de perfil (PNG o JPEG)</label><br>
          <input type="file" id="foto" name="foto" accept="image/png, image/jpeg">
        </p>

        <p>
          <input type="checkbox" id="condiciones" name="condiciones" required>
          <label for="condiciones">Acepto las condiciones de uso</label>
        </p>
      </fieldset>

      <button type="submit">Darme de alta</button>
    </form>
    ```

    Detalles a revisar: la subida de archivos exige `enctype="multipart/form-data"` y el método `post`; el atributo `max` de la fecha impide elegir fechas futuras (en un sitio real se generaría con JavaScript o desde el servidor, ya que aquí está fijado).

---

## Ejercicio 5. Corrige el formulario

Este formulario tiene al menos **ocho problemas** de accesibilidad, usabilidad y corrección. Localízalos y propón una versión corregida.

```html
<form>
  Nombre: <input type="text">
  Email: <input type="text" placeholder="Email">
  Sexo:
  <input type="radio" name="s1"> Hombre
  <input type="radio" name="s2"> Mujer
  Aficiones:
  <input type="checkbox" name="aficiones"> Leer
  <input type="checkbox" name="aficiones"> Cine
  <select>
    <option>Elige país</option>
    <option>España</option>
  </select>
  <input type="submit" value="OK">
  <input type="text" id="tel">
  <label for="telefono">Teléfono</label>
</form>
```

??? success "Solución"

    Problemas:

    1. Los campos no tienen `<label>` (el texto suelto no está asociado a ningún control).
    2. Ningún campo tiene `name`: no se enviaría nada al servidor.
    3. El correo usa `type="text"` en lugar de `type="email"`, y el `placeholder` hace de etiqueta.
    4. Los radios de "sexo" tienen **distinto `name`**, así que no son excluyentes.
    5. Sin `fieldset` + `legend` para los radios y las casillas.
    6. Las casillas tienen el mismo `name` pero sin `value`: el servidor no sabría cuál se marcó.
    7. El `<select>` no tiene etiqueta, `name` ni `value` en las opciones, y "Elige país" es una opción seleccionable válida.
    8. El botón `OK` no es descriptivo (mejor `<button type="submit">Enviar datos</button>`).
    9. El `label for="telefono"` no coincide con el `id="tel"`, y el campo debería ser `type="tel"`.
    10. Faltan `required` en los campos esenciales.

    ```html
    <form action="#" method="post">
      <p>
        <label for="nombre">Nombre</label>
        <input type="text" id="nombre" name="nombre" required>
      </p>

      <p>
        <label for="email">Correo electrónico</label>
        <input type="email" id="email" name="email" required placeholder="nombre@ejemplo.com">
      </p>

      <p>
        <label for="tel">Teléfono</label>
        <input type="tel" id="tel" name="telefono">
      </p>

      <fieldset>
        <legend>Sexo</legend>
        <input type="radio" id="hombre" name="sexo" value="hombre">
        <label for="hombre">Hombre</label>
        <input type="radio" id="mujer" name="sexo" value="mujer">
        <label for="mujer">Mujer</label>
      </fieldset>

      <fieldset>
        <legend>Aficiones</legend>
        <input type="checkbox" id="leer" name="aficiones" value="leer">
        <label for="leer">Leer</label>
        <input type="checkbox" id="cine" name="aficiones" value="cine">
        <label for="cine">Cine</label>
      </fieldset>

      <p>
        <label for="pais">País</label>
        <select id="pais" name="pais" required>
          <option value="">-- Elige un país --</option>
          <option value="es">España</option>
        </select>
      </p>

      <button type="submit">Enviar datos</button>
    </form>
    ```
