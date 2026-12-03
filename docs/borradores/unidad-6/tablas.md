# 5. Tablas

## ¿Para qué sirven las tablas?

Una tabla muestra un conjunto de **datos relacionados en forma de matriz**: filas y columnas. Sirven para presentar información *tabular* (horarios, precios, resultados, fichas de características...).

!!! warning "Las tablas NO son para maquetar"

    Hace años se usaban tablas (a menudo anidadas) para colocar los elementos de la página. Es una **mala práctica**: confunde a los lectores de pantalla, no se adapta a móviles y complica el mantenimiento. Para la disposición visual se usa CSS (*Flexbox* y *Grid*). Usa tablas **solo** cuando los datos son realmente tabulares.

## Estructura básica

Todo el contenido de una tabla va dentro de `<table>`. Se construye **fila a fila**, de arriba abajo, y en cada fila **celda a celda**, de izquierda a derecha.

| Etiqueta | Significado |
|---|---|
| `<table>` | La tabla completa. |
| `<tr>` | *Table row*: una fila. |
| `<td>` | *Table data*: una celda de datos. |
| `<th>` | *Table header*: una celda de **cabecera**. |

```html
<table>
  <tr>
    <th>Animal</th>
    <th>Edad</th>
  </tr>
  <tr>
    <td>Rocky</td>
    <td>2 años</td>
  </tr>
  <tr>
    <td>Luna</td>
    <td>4 años</td>
  </tr>
</table>
```

!!! note "Reglas de anidamiento"

    - Dentro de `<table>` solo pueden ir filas (`<tr>`) o los grupos que veremos a continuación.
    - Dentro de `<tr>` solo pueden ir celdas (`<td>` o `<th>`).
    - **Cualquier contenido** (texto, imágenes, listas...) debe ir dentro de una celda.

    Es la misma disciplina de anidamiento que ya conoces de XML.

## Tablas completas: título, cabecera, cuerpo y pie

Una tabla bien construida usa más etiquetas que ayudan a la **semántica** y a la **accesibilidad**:

| Etiqueta | Función |
|---|---|
| `<caption>` | **Título** de la tabla. Debe ser el primer hijo de `<table>`. |
| `<thead>` | Grupo de filas de **cabecera**. |
| `<tbody>` | Grupo de filas del **cuerpo** (puede haber varios). |
| `<tfoot>` | Grupo de filas del **pie** (totales, resúmenes). |
| `<colgroup>` / `<col>` | Información asociada a **columnas** (por ejemplo, para darles estilo). |

!!! tip "El orden"

    Aunque en pantalla el pie siempre se muestra al final, en el código puede ir después del `<tbody>` (como en el ejemplo). Lo importante es que **`caption`, `colgroup`, `thead`, `tbody` y `tfoot` aparezcan en un orden válido**.

### Ejemplo: medallero olímpico

```html title="medallero.html"
<table>
  <caption>Medallero de los Juegos Olímpicos</caption>
  <thead>
    <tr>
      <th scope="col">País</th>
      <th scope="col">Oro</th>
      <th scope="col">Plata</th>
      <th scope="col">Bronce</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row">Estados Unidos</th>
      <td>40</td>
      <td>44</td>
      <td>42</td>
    </tr>
    <tr>
      <th scope="row">China</th>
      <td>40</td>
      <td>27</td>
      <td>24</td>
    </tr>
    <tr>
      <th scope="row">Japón</th>
      <td>20</td>
      <td>12</td>
      <td>13</td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <th scope="row">Total</th>
      <td>100</td>
      <td>83</td>
      <td>79</td>
    </tr>
  </tfoot>
</table>
```

Fíjate en el atributo **`scope`** de las celdas `<th>`:

- `scope="col"`: la celda es cabecera de la **columna**.
- `scope="row"`: la celda es cabecera de la **fila**.

Gracias a él, un lector de pantalla puede decir "Oro, China: 40" al llegar a una celda de datos, en lugar de leer un número sin contexto.

## Celdas combinadas: `colspan` y `rowspan`

Una celda puede ocupar **varias columnas** o **varias filas**:

| Atributo | Efecto |
|---|---|
| `colspan="n"` | La celda se extiende por `n` columnas. |
| `rowspan="n"` | La celda se extiende por `n` filas. |

```html title="horario.html"
<table>
  <caption>Horario del refugio</caption>
  <thead>
    <tr>
      <th scope="col">Día</th>
      <th scope="col" colspan="2">Horario</th>
    </tr>
    <tr>
      <td></td>
      <th scope="col">Mañana</th>
      <th scope="col">Tarde</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th scope="row" rowspan="2">Laborables</th>
      <td>9:00 – 13:00</td>
      <td>16:00 – 19:00</td>
    </tr>
    <tr>
      <td>Con cita previa</td>
      <td>Con cita previa</td>
    </tr>
    <tr>
      <th scope="row">Domingo</th>
      <td colspan="2">Cerrado</td>
    </tr>
  </tbody>
</table>
```

!!! warning "Cuenta las celdas"

    Cuando usas `rowspan` o `colspan`, las filas siguientes deben tener **menos** celdas, porque algunas posiciones ya están ocupadas. Si el número de celdas por fila no cuadra, la tabla se verá desordenada. Dibuja la tabla en papel y cuenta las columnas antes de escribirla.

## Aspecto de las tablas

El atributo `border="1"` que verás en muchos tutoriales antiguos está **obsoleto**. Todo lo visual se hace con CSS. Este ejemplo mínimo da bordes y espaciado agradables a cualquier tabla:

```css title="estilos.css"
table {
  border-collapse: collapse;   /* une los bordes de las celdas */
  width: 100%;
}
th, td {
  border: 1px solid #999;
  padding: 0.5rem 0.75rem;
  text-align: left;
}
thead th {
  background: #eee;
}
caption {
  font-weight: bold;
  margin-bottom: 0.5rem;
}
```

## Tablas y diseño adaptable

Las tablas anchas pueden desbordar la pantalla de un móvil. Un truco sencillo es envolverla en un contenedor con desplazamiento horizontal:

```html
<div class="tabla-responsive">
  <table> ... </table>
</div>
```

```css
.tabla-responsive {
  overflow-x: auto;
}
```

## Cuándo usar una tabla (y cuándo no)

| Usa `<table>` | NO uses `<table>` |
|---|---|
| Horarios, tarifas, calendarios | Colocar el menú a la izquierda y el contenido a la derecha |
| Comparativas de productos | Maquetar una galería de imágenes |
| Resultados deportivos, estadísticas | Alinear un formulario |
| Fichas de datos (característica → valor) | Centrar contenido en la página |

## Práctica guiada

!!! question "Tabla de tarifas"

    Crea `tarifas.html` con una tabla que cumpla estos requisitos:

    1. Un `<caption>` descriptivo.
    2. Una cabecera con `<thead>` y `scope="col"`.
    3. Al menos tres filas de datos con `<th scope="row">` en la primera celda.
    4. Una celda con `colspan` y otra con `rowspan`.
    5. Un pie con `<tfoot>` que muestre un total o una nota.
    6. Aplica el CSS de ejemplo y comprueba el resultado.

## Resumen

- Las tablas son **solo para datos tabulares**, nunca para maquetar.
- Una tabla completa usa `caption`, `thead`, `tbody` y `tfoot`; las cabeceras son `<th>` con `scope`.
- `colspan` y `rowspan` combinan celdas; hay que contar bien las celdas de cada fila.
- El aspecto (bordes, colores, espaciado) se define con **CSS**, no con atributos como `border`.
