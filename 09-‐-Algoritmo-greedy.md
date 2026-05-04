# 09 - Algoritmo greedy

## 1. Propósito

El algoritmo greedy construye una solución tomando decisiones locales en cada paso.

Su objetivo es resolver el puzzle rápidamente, escogiendo en cada iteración una pista y un rectángulo que parezcan convenientes según una heurística.

La relación principal es:

```text
greedy_solver.py -> puzzle.py
```

---

## 2. Idea general

El algoritmo mantiene:

- Un conjunto de pistas pendientes.
- Un conjunto de celdas ocupadas.
- Una lista de rectángulos ya asignados.

En cada paso selecciona una pista y fija un rectángulo para ella.

La asignación tiene la forma:

$$
X_i \mapsto R_i
$$

A diferencia del backtracking o DP, el greedy no retrocede cuando toma una decisión.

---

## 3. Heurística usada

Primero se calcula el conjunto de candidatos factibles para cada pista pendiente.

Luego se elige la pista con menos candidatos disponibles:

$$
\min |D_i|
$$

Esta idea es similar a MRV, porque intenta resolver primero la pista más restringida.

Después, entre los candidatos de esa pista, se escoge el rectángulo que elimina menos opciones futuras.

La decisión local puede representarse como:

$$
\min_{R_i \in D_i} conflictos\_futuros(R_i)
$$

---

## 4. Flujo del algoritmo

El flujo general es:

```text
1. Generar candidatos para cada pista.
2. Calcular candidatos factibles según las celdas ocupadas.
3. Elegir la pista con menos candidatos factibles.
4. Elegir el rectángulo con menor conflicto futuro.
5. Fijar el rectángulo.
6. Repetir hasta completar el tablero o fallar.
```

En pseudocódigo:

```text
greedy():
    remaining = all clues
    occupied = empty
    placements = empty

    while remaining is not empty:
        feasible = candidates not overlapping occupied

        if some clue has no feasible candidates:
            return None

        clue = clue with minimum feasible domain
        rect = best local rectangle for clue

        placements.add(clue, rect)
        occupied.add(rect.cells)
        remaining.remove(clue)

    solution = Solution(puzzle, placements)
    return solution if solution.is_valid() else None
```

---

## 5. Estructuras de datos usadas

| Estructura | Uso |
|---|---|
| `Dict[Clue, Tuple[Rectangle, ...]]` | Candidatos por pista |
| `Dict[Rectangle, FrozenSet[Cell]]` | Celdas cubiertas por cada rectángulo |
| `Set[Clue]` | Pistas pendientes |
| `Set[Cell]` | Celdas ocupadas |
| `List[Tuple[Clue, Rectangle]]` | Asignación parcial |
| `GreedySolverStats` | Estadísticas de ejecución |

Las estadísticas principales son:

- `candidates_total`
- `nodes_visited`
- `backtracks`
- `elapsed_seconds`

En greedy, `backtracks` normalmente es `0`.

---

## 6. Complejidad

Sea:

- $k$ la cantidad de pistas.
- $D$ la cantidad promedio de candidatos por pista.
- $N = rows \cdot cols$ la cantidad de celdas.

En cada iteración se revisan candidatos factibles y se evalúa el impacto sobre pistas futuras.

Una cota razonable es:

$$
O(k^2D^2)
$$

La complejidad espacial está dominada por los candidatos y los conjuntos de celdas:

$$
O(kD + N)
$$

---

## 7. Ventajas

- Es rápido en comparación con fuerza bruta.
- Produce buenas soluciones en puzzles pequeños o poco conflictivos.
- Es fácil de visualizar paso a paso.
- Permite explicar el efecto de las heurísticas locales.

---

## 8. Limitaciones

- No es completo.
- Puede fallar aunque exista solución.
- Una decisión local puede bloquear una pista futura.
- La calidad depende mucho de la heurística.

---

## 9. Caso observado en `10x10`

En el puzzle `10x10`, greedy puede fallar porque deja una pista sin candidatos factibles.

El caso observado fue:

```text
(7,8)=4 -> 0 candidatos factibles
```

Esto ocurre porque decisiones anteriores ocuparon celdas necesarias para esa pista.

Formalmente, el dominio de esa pista queda vacío:

$$
D_{(7,8)} = \varnothing
$$

DP sí logra resolver ese caso porque puede retroceder y memorizar estados fallidos.

---

## 10. Uso dentro del proyecto

La clase principal es:

```python
GreedyShikakuSolver
```

Ejemplo:

```python
from parser import load_puzzle
from greedy_solver import GreedyShikakuSolver

puzzle = load_puzzle("puzzle_5x5_easy.txt")
solver = GreedyShikakuSolver(puzzle)

solution = solver.solve(time_limit=30.0)
```

---

## 11. Rol en la comparación

Greedy representa el enfoque rápido y heurístico.

En la comparación final se usa para mostrar el intercambio entre velocidad y calidad:

```text
más rápido, pero no siempre encuentra solución
```