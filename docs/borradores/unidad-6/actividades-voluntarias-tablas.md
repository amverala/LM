# 10.2 Actividades voluntarias: tablas

!!! info "Sobre las tablas anidadas"

    En versiones anteriores de esta unidad se practicaba con tablas **anidadas** (una tabla dentro de la celda de otra) y con el atributo `border`. Hoy ambas cosas se consideran malas prácticas: las tablas anidadas complican la accesibilidad y el atributo `border` está obsoleto. Estos ejercicios practican lo mismo (estructurar datos en filas y columnas) con las herramientas actuales: `caption`, `thead`/`tbody`/`tfoot`, `scope`, `colspan` y `rowspan`.

Guarda cada ejercicio en un archivo y enlaza la hoja de estilos del apartado [Buenas prácticas y accesibilidad](buenas-practicas.md#5-un-primer-paso-con-css) para ver los bordes.

---

## Ejercicio 1. Tabla simple y completa

Crea una tabla con los siguientes datos de animales del refugio. Debe tener **título**, **cabecera** con `scope="col"` y la **primera celda de cada fila** como cabecera de fila.

| Nombre | Especie | Edad | Vacunado |
|---|---|---|---|
| Rocky | Perro | 2 años | Sí |
| Luna | Gata | 4 años | Sí |
| Kiwi | Conejo | 1 año | No |

??? success "Solución"

    ```html
    <table>
      <caption>Animales disponibles para adopción</caption>
      <thead>
        <tr>
          <th scope="col">Nombre</th>
          <th scope="col">Especie</th>
          <th scope="col">Edad</th>
          <th scope="col">Vacunado</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <th scope="row">Rocky</th>
          <td>Perro</td>
          <td>2 años</td>
          <td>Sí</td>
        </tr>
        <tr>
          <th scope="row">Luna</th>
          <td>Gata</td>
          <td>4 años</td>
          <td>Sí</td>
        </tr>
        <tr>
          <th scope="row">Kiwi</th>
          <td>Conejo</td>
          <td>1 año</td>
          <td>No</td>
        </tr>
      </tbody>
    </table>
    ```

---

## Ejercicio 2. Medallero con totales

Reproduce el medallero con **pie de tabla** que calcula los totales de cada columna.

| País | Oro | Plata | Bronce |
|---|---|---|---|
| España | 5 | 4 | 9 |
| Francia | 16 | 26 | 22 |
| Italia | 12 | 13 | 15 |
| **Total** | **33** | **43** | **46** |

??? success "Solución"

    ```html
    <table>
      <caption>Medallero resumido</caption>
      <thead>
        <tr>
          <th scope="col">País</th>
          <th scope="col">Oro</th>
          <th scope="col">Plata</th>
          <th scope="col">Bronce</th>
        </tr>
      </thead>
      <tbody>
        <tr><th scope="row">España</th><td>5</td><td>4</td><td>9</td></tr>
        <tr><th scope="row">Francia</th><td>16</td><td>26</td><td>22</td></tr>
        <tr><th scope="row">Italia</th><td>12</td><td>13</td><td>15</td></tr>
      </tbody>
      <tfoot>
        <tr><th scope="row">Total</th><td>33</td><td>43</td><td>46</td></tr>
      </tfoot>
    </table>
    ```

---

## Ejercicio 3. Celdas combinadas

Construye una tabla con esta estructura (la celda **B** ocupa dos columnas, la celda **D** ocupa dos filas y **E** ocupa dos columnas):

```text
+--------+-----------------+
|   A    |        B        |
+--------+--------+--------+
|        |   C1   |   C2   |
|   D    +--------+--------+
|        |        E        |
+--------+-----------------+
```

??? success "Solución"

    La tabla tiene **tres columnas** en total. La primera fila tiene `A` (1 columna) y `B` (2 columnas). En la segunda, `D` ocupa dos filas, y por eso la tercera fila solo necesita la celda `E` (que ocupa las 2 columnas restantes).

    ```html
    <table>
      <tr>
        <td>A</td>
        <td colspan="2">B</td>
      </tr>
      <tr>
        <td rowspan="2">D</td>
        <td>C1</td>
        <td>C2</td>
      </tr>
      <tr>
        <td colspan="2">E</td>
      </tr>
    </table>
    ```

---

## Ejercicio 4. Datos económicos sin tablas anidadas

Antiguamente este ejercicio se resolvía metiendo una tabla dentro de cada celda. Hazlo ahora correctamente con **una sola tabla** que use `rowspan`:

```text
+--------+-----------+--------+
| País   | Indicador | Valor  |
+--------+-----------+--------+
|        | PIB       | -0,1 % |
| España | Déficit   | 5 %    |
|        | Paro      | 25,4 % |
+--------+-----------+--------+
|        | PIB       | 0,4 %  |
| USA    | Déficit   | 3 %    |
|        | Paro      | 11 %   |
+--------+-----------+--------+
```

??? success "Solución"

    ```html
    <table>
      <caption>Datos económicos por país</caption>
      <thead>
        <tr>
          <th scope="col">País</th>
          <th scope="col">Indicador</th>
          <th scope="col">Valor</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <th scope="rowgroup" rowspan="3">España</th>
          <td>PIB</td>
          <td>-0,1 %</td>
        </tr>
        <tr>
          <td>Déficit</td>
          <td>5 %</td>
        </tr>
        <tr>
          <td>Paro</td>
          <td>25,4 %</td>
        </tr>
      </tbody>
      <tbody>
        <tr>
          <th scope="rowgroup" rowspan="3">USA</th>
          <td>PIB</td>
          <td>0,4 %</td>
        </tr>
        <tr>
          <td>Déficit</td>
          <td>3 %</td>
        </tr>
        <tr>
          <td>Paro</td>
          <td>11 %</td>
        </tr>
      </tbody>
    </table>
    ```

    Se ha usado un `<tbody>` por país: una tabla puede tener **varios** `<tbody>` para agrupar filas relacionadas. `scope="rowgroup"` indica que esa cabecera afecta a todo el grupo de filas.

---

## Ejercicio 5. Horario semanal

Crea el horario de un ciclo formativo con estas condiciones:

- Columnas: *Hora*, *Lunes*, *Martes*, *Miércoles*.
- Filas: 8:00-10:00, 10:00-12:00, recreo (12:00-12:30) y 12:30-14:30.
- El **recreo** ocupa todas las columnas con una única celda.
- *Lenguajes de marcas* ocupa **dos filas seguidas** el lunes (8:00-12:00).
- Invéntate el resto de módulos.

??? success "Solución"

    ```html
    <table>
      <caption>Horario semanal</caption>
      <thead>
        <tr>
          <th scope="col">Hora</th>
          <th scope="col">Lunes</th>
          <th scope="col">Martes</th>
          <th scope="col">Miércoles</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <th scope="row">8:00 – 10:00</th>
          <td rowspan="2">Lenguajes de marcas</td>
          <td>Programación</td>
          <td>Bases de datos</td>
        </tr>
        <tr>
          <th scope="row">10:00 – 12:00</th>
          <td>Entornos de desarrollo</td>
          <td>Programación</td>
        </tr>
        <tr>
          <th scope="row">12:00 – 12:30</th>
          <td colspan="3">Recreo</td>
        </tr>
        <tr>
          <th scope="row">12:30 – 14:30</th>
          <td>Sistemas informáticos</td>
          <td>Bases de datos</td>
          <td>Lenguajes de marcas</td>
        </tr>
      </tbody>
    </table>
    ```

    Comprueba que en la segunda fila **solo hay tres celdas** (`th`, y dos `td`), porque la primera columna de datos la ocupa la celda del lunes con `rowspan="2"`.

---

## Ejercicio 6. Corrige la tabla

Esta tabla tiene varios errores. Encuéntralos y corrígelos.

```html
<table border="1">
  <tr>
    <td>Producto</td>
    <td>Precio</td>
  </tr>
  <tr>
    <td>Cuaderno</td>
    <td>2,50 €
  </tr>
  Total: 2,50 €
  <tfoot>
    <tr><td>Total</td><td>2,50 €</td></tr>
  </tfoot>
</table>
```

??? success "Solución"

    Errores:

    1. Atributo `border` obsoleto (el aspecto se define con CSS).
    2. Sin `<caption>`.
    3. La primera fila usa `<td>` en vez de `<th>`, y no hay `<thead>`/`<tbody>`.
    4. Falta el cierre `</td>` de la celda del precio.
    5. Hay texto suelto (`Total: 2,50 €`) directamente dentro de `<table>`; todo el contenido debe estar dentro de una celda.
    6. El `<tfoot>` aparece sin un `<tbody>` que agrupe las filas de datos, y su primera celda debería ser una cabecera de fila (`<th scope="row">`).

    ```html
    <table>
      <caption>Lista de productos</caption>
      <thead>
        <tr>
          <th scope="col">Producto</th>
          <th scope="col">Precio</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <th scope="row">Cuaderno</th>
          <td>2,50 €</td>
        </tr>
      </tbody>
      <tfoot>
        <tr>
          <th scope="row">Total</th>
          <td>2,50 €</td>
        </tr>
      </tfoot>
    </table>
    ```

---

## Ejercicio 7. Comparativa de productos

Crea una tabla comparativa de tres teléfonos móviles ficticios con al menos cinco características (pantalla, batería, cámara, almacenamiento, precio). Piensa qué debe ser **cabecera de columna** y qué **cabecera de fila**. Después aplica CSS para:

- Bordes colapsados y relleno en las celdas.
- Fila de cabecera con fondo gris.
- Filas alternas con distinto color de fondo (pista: `tbody tr:nth-child(even)`).
- Que la tabla no desborde en pantallas estrechas (pista: contenedor con `overflow-x: auto`).

??? success "Solución (estructura y CSS)"

    ```html
    <div class="tabla-responsive">
      <table>
        <caption>Comparativa de teléfonos</caption>
        <thead>
          <tr>
            <th scope="col">Característica</th>
            <th scope="col">Modelo A</th>
            <th scope="col">Modelo B</th>
            <th scope="col">Modelo C</th>
          </tr>
        </thead>
        <tbody>
          <tr><th scope="row">Pantalla</th><td>6,1"</td><td>6,5"</td><td>6,7"</td></tr>
          <tr><th scope="row">Batería</th><td>4000 mAh</td><td>4500 mAh</td><td>5000 mAh</td></tr>
          <tr><th scope="row">Cámara</th><td>12 MP</td><td>48 MP</td><td>50 MP</td></tr>
          <tr><th scope="row">Almacenamiento</th><td>128 GB</td><td>128 GB</td><td>256 GB</td></tr>
        </tbody>
        <tfoot>
          <tr><th scope="row">Precio</th><td>399 €</td><td>499 €</td><td>649 €</td></tr>
        </tfoot>
      </table>
    </div>
    ```

    ```css
    .tabla-responsive { overflow-x: auto; }
    table { border-collapse: collapse; width: 100%; }
    th, td { border: 1px solid #999; padding: 0.5rem 0.75rem; text-align: left; }
    thead th { background: #ddd; }
    tbody tr:nth-child(even) { background: #f3f3f3; }
    ```
