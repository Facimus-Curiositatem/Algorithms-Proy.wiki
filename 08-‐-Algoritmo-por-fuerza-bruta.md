# 08 - Algoritmo por fuerza bruta

## 1. Propósito

El algoritmo por fuerza bruta se implementa como el punto de comparación más directo del proyecto.

Su objetivo es probar todas las combinaciones posibles de rectángulos candidatos hasta encontrar una `Solution` válida.

La relación principal es:

```text
brute_force_solver.py -> puzzle.py
```

La clase principal es:

```python
BruteForceShikakuSolver
```

---

## 2. Idea general

Cada pista del tablero se interpreta como una variable:

$$
X_i
$$

Cada variable tiene un conjunto de rectángulos candidatos:

$$
D_i = \{R_{i1}, R_{i2}, ..., R_{id_i}\}
$$

El algoritmo prueba asignaciones completas de la forma:

$$
X_i \mapsto R_i
$$

Una asignación completa se valida usando:

```python
solution.is_valid()
```

Si la solución es válida, el algoritmo retorna esa `Solution`.

---

## 3. Generación de candidatos

Para cada `Clue`, el algoritmo genera rectángulos que cumplen:

$$
area(R_i) = clue_i.value
$$

Además, cada candidato debe:

1. Estar dentro del tablero.
2. Contener la pista correspondiente.
3. No contener otra pista distinta.

Para una pista con valor $V$, se buscan pares de factores:

$$
h \cdot w = V
$$

donde:

- $h$ es la altura del rectángulo.
- $w$ es el ancho del rectángulo.

Luego se prueban posiciones posibles para ubicar ese rectángulo sobre la pista.

---

## 4. Flujo del algoritmo

El flujo general es:

```text
1. Generar candidatos para cada pista.
2. Seleccionar la primera pista.
3. Probar cada rectángulo candidato.
4. Avanzar a la siguiente pista.
5. Repetir hasta completar una asignación.
6. Validar la Solution.
7. Retornar la primera solución válida.
```

Pseudocódigo:

```text
brute_force(i, placements):
    if i == number_of_clues:
        solution = Solution(puzzle, placements)

        if solution.is_valid():
            return solution

        return None

    clue = clues[i]

    for rect in candidates[clue]:
        placements.add(clue, rect)

        result = brute_force(i + 1, placements)

        if result != None:
            return result

        placements.remove(clue)

    return None
```

---

## 5. Estructuras de datos usadas

| Estructura | Uso |
|---|---|
| `Dict[Clue, Tuple[Rectangle, ...]]` | Guarda los candidatos de cada pista |
| `List[Tuple[Clue, Rectangle]]` | Representa la asignación parcial |
| `Solution` | Valida una asignación completa |
| `BruteForceSolverStats` | Guarda métricas de ejecución |

Las métricas reportadas son:

| Métrica | Significado |
|---|---|
| `candidates_total` | Total de candidatos generados |
| `nodes_visited` | Asignaciones completas evaluadas |
| `backtracks` | Combinaciones rechazadas |
| `elapsed_seconds` | Tiempo total de ejecución |

---

## 6. Complejidad temporal

Sea:

- $k$ la cantidad de pistas.
- $d_i$ la cantidad de candidatos de la pista $i$.
- $N = rows \cdot cols$ la cantidad total de celdas.

El algoritmo explora el producto cartesiano de los dominios:

$$
\prod_{i=1}^{k} d_i
$$

Cada combinación completa se valida con `Solution.is_valid()`, cuyo costo aproximado es:

$$
O(k^2 + N)
$$

Por tanto, la complejidad temporal aproximada es:

$$
O\left(\prod_{i=1}^{k} d_i \cdot (k^2 + N)\right)
$$

Este crecimiento es exponencial respecto al número de pistas.

---

## 7. Complejidad espacial

El espacio está dominado por:

1. La tabla de candidatos.
2. La lista de asignaciones parciales.
3. La pila recursiva.

La complejidad espacial aproximada es:

$$
O\left(\sum_{i=1}^{k} d_i + k\right)
$$

---

## 8. Ventajas

- Es simple de entender.
- Sirve como baseline experimental.
- Es completo si termina dentro del tiempo disponible.
- Usa la misma clase `Solution` que el resto de algoritmos.
- Permite medir el costo real de probar combinaciones completas.

---

## 9. Limitaciones

- Tiene crecimiento exponencial.
- Evalúa muchas combinaciones inválidas.
- No usa poda temprana.
- No usa MRV.
- No usa forward checking.
- Puede volverse inviable en puzzles grandes.

---

## 10. Uso dentro del proyecto

Ejemplo de uso:

```python
from parser import load_puzzle
from brute_force_solver import BruteForceShikakuSolver

puzzle = load_puzzle("puzzle_5x5_easy.txt")

solver = BruteForceShikakuSolver(puzzle)
solution = solver.solve(time_limit=30.0)

print(solution)
print(solver.stats)
```

---

## 11. Rol en la comparación

Fuerza bruta se usa como referencia para comparar contra greedy y DP.

La comparación se realiza bajo las mismas condiciones:

```text
mismo puzzle
mismo timeout
misma validación
mismas métricas
```

Su rol principal es mostrar el costo de explorar el espacio completo de combinaciones:

$$
\prod_{i=1}^{k} d_i
$$

En la comparación final, este algoritmo representa el enfoque más directo y costoso.