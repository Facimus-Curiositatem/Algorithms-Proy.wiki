# `puzzle.py` — Modelo de dominio

`puzzle.py` contiene el modelo de dominio del proyecto Shikaku. Contiene la representación de las piezas básicas del juego como objetos.

Define cuatro elementos principales:

- `Clue`: pista numérica del tablero.
- `Rectangle`: región rectangular que cubre celdas.
- `Puzzle`: tablero completo con filas, columnas y pistas.
- `Solution`: asignación de rectángulos a pistas.

El resto del proyecto usa este archivo como base.

## Convención de coordenadas

El código usa coordenadas de matriz:

```python
(row, col)
```

Es decir:

- `row`: fila.
- `col`: columna.

Los rectángulos usan intervalos semiabiertos:

$$
[r_0, r_1) \times [c_0, c_1)
$$

Por ejemplo:

```python
Rectangle(0, 0, 2, 3)
```

cubre las filas `0, 1` y las columnas `0, 1, 2`.

Su área es:

$$
\text{area} = (r_1 - r_0)(c_1 - c_0)
$$

---

# `Clue`

`Clue` representa una pista del tablero. Cada pista tiene:

```python
row: int
col: int
value: int
```

| Atributo | Significado |
|---|---|
| `row` | Fila donde está la pista |
| `col` | Columna donde está la pista |
| `value` | Área que debe tener el rectángulo que cubra la pista |

Ejemplo:

```python
Clue(row=2, col=3, value=6)
```

Esto indica que la pista está en la posición `(2, 3)` y que el rectángulo asociado debe tener área `6`.

La regla asociada es:

$$
\text{area}(R) = clue.value
$$

`Clue` está definida como `@dataclass(frozen=True)`, por lo que es inmutable. Esto evita cambios accidentales y permite usar pistas como claves en diccionarios dentro del solver.

---

# `Rectangle`

`Rectangle` representa un rectángulo alineado con la grilla. Puede ser un rectángulo dibujado por el usuario, un candidato generado por el solver o parte de una solución.

Tiene cuatro límites:

```python
r0: int
c0: int
r1: int
c1: int
```

| Atributo | Significado |
|---|---|
| `r0` | Fila inicial, incluida |
| `c0` | Columna inicial, incluida |
| `r1` | Fila final, excluida |
| `c1` | Columna final, excluida |

## Propiedades

La altura se calcula como:

$$
\text{height} = r_1 - r_0
$$

El ancho se calcula como:

$$
\text{width} = c_1 - c_0
$$

El área se calcula como:

$$
\text{area} = \text{height} \cdot \text{width}
$$

Estas propiedades tienen complejidad:

$$
O(1)
$$

## `cells()`

Retorna todas las celdas cubiertas por el rectángulo como tuplas `(row, col)`.

Ejemplo:

```python
Rectangle(0, 0, 2, 2).cells()
```

produce:

```text
(0, 0), (0, 1), (1, 0), (1, 1)
```

Si el rectángulo tiene área $A$, el costo es:

$$
O(A)
$$

## `cell_set()`

Convierte las celdas del rectángulo en un `frozenset`. Esto sirve para comparar conjuntos de celdas o hacer verificaciones de pertenencia.

Su costo también es:

$$
O(A)
$$

## `contains(row, col)`

Indica si una celda pertenece al rectángulo.

La condición es:

$$
r_0 \leq row < r_1
$$

$$
c_0 \leq col < c_1
$$

Su costo es:

$$
O(1)
$$

## `overlaps(other)`

Determina si dos rectángulos se sobreponen.

Dos rectángulos se sobreponen si sus rangos de filas y columnas se intersectan al mismo tiempo:

$$
[r_0, r_1) \cap [r'_0, r'_1) \neq \varnothing
$$

$$
[c_0, c_1) \cap [c'_0, c'_1) \neq \varnothing
$$

Esta función es clave para validar que dos rectángulos no cubran la misma celda.

La restricción del juego es:

$$
R_i \cap R_j = \varnothing
$$

para todo $i \neq j$.

Su costo es:

$$
O(1)
$$

---

# `Puzzle`

`Puzzle` representa el tablero completo. Tiene:

```python
rows: int
cols: int
clues: Tuple[Clue, ...]
```

El área total del tablero es:

$$
N = rows \cdot cols
$$

La validación principal revisa que la suma de las pistas coincida con el área total:

$$
\sum_{i=1}^{k} clue_i.value = rows \cdot cols
$$

Esto significa que los rectángulos pedidos por las pistas pueden cubrir exactamente todo el tablero.

## `from_grid()`

Construye un `Puzzle` desde una matriz de enteros.

La convención es:

- `0`: celda vacía.
- número positivo: pista.

Ejemplo:

```python
grid = [
    [0, 0, 3],
    [0, 0, 0],
    [6, 0, 0],
]
```

El método recorre la matriz, crea un `Clue` por cada valor positivo y retorna un `Puzzle` validado.

Su costo es:

$$
O(rows \cdot cols) = O(N)
$$

## `validate()`

Verifica que el puzzle esté bien formado.

Revisa que:

- `rows >= 1`
- `cols >= 1`
- cada pista esté dentro del tablero
- cada pista tenga valor positivo
- la suma de pistas sea igual al área del tablero

La condición más importante es:

$$
\sum_{i=1}^{k} clue_i.value = rows \cdot cols
$$

Su costo es:

$$
O(k)
$$

## `clue_at(row, col)`

Busca si hay una pista en una celda específica. Si la encuentra, retorna el `Clue`; si no, retorna `None`.

Como recorre las pistas, su costo es:

$$
O(k)
$$

## `in_bounds(r0, c0, r1, c1)`

Verifica si un rectángulo cabe dentro del tablero.

La condición es:

$$
r_0 \geq 0
$$

$$
c_0 \geq 0
$$

$$
r_1 \leq rows
$$

$$
c_1 \leq cols
$$

Su costo es:

$$
O(1)
$$

## `__str__()`

Devuelve una representación del tablero usando números para las pistas y `.` para las celdas vacías.

Ejemplo:

```text
. . 3
. . .
6 . .
```

Como recorre todas las celdas, su costo es:

$$
O(N)
$$

---

# `Solution`

`Solution` representa una asignación de rectángulos a pistas dentro de un puzzle.

No es el algoritmo de búsqueda. Es la estructura donde se guarda una solución parcial o completa.

Conceptualmente tiene esta forma:

```python
Solution(
    puzzle,
    [
        (clue_1, rectangle_1),
        (clue_2, rectangle_2),
    ],
)
```

Matemáticamente:

$$
X_i \mapsto R_i
$$

donde $X_i$ es una pista y $R_i$ es su rectángulo asignado.

## Atributos

```python
puzzle: Puzzle
placements: Tuple[Tuple[Clue, Rectangle], ...]
```

| Atributo | Significado |
|---|---|
| `puzzle` | Puzzle al que pertenece la solución |
| `placements` | Pares `(Clue, Rectangle)` |

`Solution` también es inmutable. Si se quiere agregar o quitar una asignación, se retorna una nueva solución en lugar de modificar la actual.

## `assignment_map`

Convierte `placements` en un diccionario:

```python
Dict[Clue, Rectangle]
```

Esto permite consultar qué rectángulo está asignado a una pista.

Su costo es:

$$
O(k)
$$

## `get(clue)`

Retorna el rectángulo asignado a una pista, o `None` si la pista no está asignada.

Como construye el diccionario desde `assignment_map`, su costo es:

$$
O(k)
$$

## `is_complete()`

Verifica si todas las pistas del puzzle tienen exactamente un rectángulo asignado.

La condición es:

$$
|assignments| = |clues|
$$

Su costo es:

$$
O(k)
$$

## `is_valid()`

Verifica si la solución cumple las reglas de Shikaku.

Comprueba que:

- la solución esté completa
- cada rectángulo esté dentro del tablero
- cada rectángulo tenga el área correcta
- cada rectángulo contenga su propia pista
- ningún rectángulo contenga otra pista
- no haya rectángulos sobrepuestos
- todo el tablero quede cubierto

Las restricciones principales son:

$$
\text{area}(R_i) = clue_i.value
$$

$$
R_i \cap R_j = \varnothing
$$

$$
\bigcup_{i=1}^{k} R_i = Grid
$$

La complejidad aproximada es:

$$
O(k^2 + N)
$$

## `label_grid()`

Retorna una matriz donde cada celda tiene el número del rectángulo al que pertenece.

Ejemplo:

```text
1 1 1
2 2 3
2 2 3
```

Esto sirve para imprimir, guardar o dibujar una solución.

Su costo es:

$$
O(N)
$$

---

# Patrones y buenas prácticas usadas

## Modelo de dominio

`puzzle.py` separa las reglas del juego de la interfaz, el parser y el solver. Esto evita mezclar lógica del dominio con detalles de entrada/salida o visualización.

## Value Object

`Clue` y `Rectangle` funcionan como objetos de valor. Se definen por sus datos y no por una identidad mutable.

Por ejemplo:

```python
Rectangle(0, 0, 2, 3)
```

siempre representa la misma región del tablero.

## Inmutabilidad

Se usa `@dataclass(frozen=True)` en objetos clave. Esto ayuda a evitar efectos secundarios durante la búsqueda y permite usar objetos como claves en diccionarios.

## Single Responsibility Principle

Cada clase tiene una responsabilidad clara:

| Clase | Responsabilidad |
|---|---|
| `Clue` | Representar una pista |
| `Rectangle` | Manejar geometría rectangular |
| `Puzzle` | Representar y validar el tablero |
| `Solution` | Representar y validar asignaciones |

## Information Expert

Cada clase tiene los métodos que corresponden a la información que conoce.

- `Rectangle` calcula área, celdas y solapamientos.
- `Puzzle` valida dimensiones y pistas.
- `Solution` valida si una asignación resuelve el juego.

## High Cohesion

Todas las clases del archivo están relacionadas con el estado y las reglas del Shikaku.

## Low Coupling

`puzzle.py` no depende de `gui.py`, `solver.py`, `parser.py` ni `main.py`. Esto permite probar el dominio por separado y evita dependencias circulares.

## Tipado explícito

El uso de `typing` mejora la lectura del código y deja más claras las interfaces entre clases.

También se usa:

```python
from __future__ import annotations
```

para mantener compatibilidad con anotaciones adelantadas en Python.

## Validación temprana

`Puzzle` llama `validate()` al construirse. Si el tablero está mal formado, el error aparece de inmediato y no llega al solver.