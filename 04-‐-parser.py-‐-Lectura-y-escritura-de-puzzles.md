# `parser.py` — Lectura y escritura de puzzles

## 1. Propósito del archivo

`parser.py` se encarga de convertir archivos de texto en objetos del modelo de dominio y de guardar puzzles o soluciones.

En la arquitectura del proyecto, su relación principal es hacia `puzzle.py`

Esto mantiene separada la lectura de archivos del modelo de dominio y del solver.

---

## 2. Formato del archivo de entrada

Un puzzle se guarda como texto plano.

La primera línea contiene las dimensiones:

```text
ROWS COLS
```

Luego vienen `ROWS` líneas, cada una con `COLS` tokens.

Cada token puede ser:

| Token | Significado |
|---|---|
| `.` | Celda vacía |
| Entero positivo | Pista o `Clue` |

Ejemplo:

```text
5 5
. . 3 . .
. . . . 4
6 . . . .
. . . . .
. . . 6 6
```

Las líneas vacías y las líneas que empiezan con `#` se ignoran.

---

## 3. Función `load_puzzle(path)`

La función `load_puzzle()` lee un archivo `.txt` y retorna un objeto `Puzzle`.

```python
def load_puzzle(path: str) -> Puzzle:
```

Su proceso es:

1. Abre el archivo en UTF-8.
2. Elimina líneas vacías y comentarios.
3. Lee las dimensiones `ROWS COLS`.
4. Recorre las filas del tablero.
5. Convierte cada número positivo en un objeto `Clue`.
6. Construye un objeto `Puzzle`.
7. Ejecuta la validación estructural del puzzle.

La función transforma una representación textual en el modelo de dominio:

```text
archivo .txt -> Clue -> Puzzle
```

La validación final depende de `Puzzle`, que revisa la condición:

$$
\sum_{i=1}^{k} clue_i.value = rows \cdot cols
$$

Si el archivo está mal formado, se lanza un `ValueError`.

La complejidad de lectura es:

$$
O(N)
$$

donde:

$$
N = rows \cdot cols
$$

porque se recorren las celdas del tablero una vez.

---

## 4. Función `save_puzzle(puzzle, path)`

La función `save_puzzle()` escribe un objeto `Puzzle` en disco usando el mismo formato de entrada.

```python
def save_puzzle(puzzle: Puzzle, path: str) -> None:
```

Su proceso es:

1. Crea una grilla llena de puntos `.`.
2. Inserta cada `Clue` en su posición correspondiente.
3. Crea la carpeta de destino si no existe.
4. Escribe las dimensiones y la grilla en el archivo.

Ejemplo de salida:

```text
5 5
. . 3 . .
. . . . 4
6 . . . .
. . . . .
. . . 6 6
```

La complejidad es:

$$
O(N + k)
$$

donde $N$ es el número de celdas y $k$ es el número de pistas.

---

## 5. Función `save_solution(solution, path)`

La función `save_solution()` guarda una `Solution` como una grilla etiquetada.

```python
def save_solution(solution: Solution, path: str) -> None:
```

Cada rectángulo recibe un número entero. Todas las celdas del mismo rectángulo comparten la misma etiqueta.

Ejemplo:

```text
# Shikaku solution: 3x3, 1 rectangles
1 1 1
1 1 1
1 1 1
```

Internamente, la función usa:

```python
solution.puzzle
solution.placements
```

Por eso depende de que `Solution` tenga una referencia al puzzle y una lista de asignaciones `(Clue, Rectangle)`.

El proceso es:

1. Crea una matriz de etiquetas.
2. Recorre los rectángulos de la solución.
3. Marca cada celda cubierta por cada rectángulo.
4. Escribe la matriz en disco.

Si la solución cubre todo el tablero, la complejidad es:

$$
O(N)
$$

---

## 6. Manejo de errores

`parser.py` detecta errores comunes antes de construir el puzzle:

- Archivo vacío.
- Encabezado inválido.
- Cantidad incorrecta de filas.
- Cantidad incorrecta de columnas.
- Tokens que no son `.` ni enteros válidos.

Esto evita que el solver reciba entradas mal formadas.

---

## 7. Buenas prácticas usadas

## Separación de responsabilidades

`parser.py` solo se encarga de entrada y salida. No valida soluciones, no resuelve el puzzle y no dibuja la interfaz.

## Bajo acoplamiento

El archivo solo depende del modelo de dominio:

```python
from puzzle import Clue, Puzzle, Solution
```

No depende de `gui.py`, `main.py` ni `solver.py`.

## Validación temprana

Los errores de formato se detectan al cargar el archivo. Luego, la estructura lógica del tablero se delega a `Puzzle.validate()`.