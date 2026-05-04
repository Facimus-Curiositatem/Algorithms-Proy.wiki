# 07 - Solucionador común: estructura base del solver

## 1. Propósito

La estructura común del solver define cómo se conectan los algoritmos con el resto del proyecto.

Todos los solucionadores reciben un `Puzzle`, intentan construir una `Solution` y reportan estadísticas de ejecución.

La relación principal es:

```text
solver -> puzzle.py
```

Los algoritmos implementados siguen la misma interfaz general:

```python
solver = SolverClass(puzzle)
solution = solver.solve(time_limit=30.0)
stats = solver.stats
```

Esto permite comparar fuerza bruta, greedy y DP usando los mismos puzzles, la misma representación de solución y las mismas métricas.

---

## 2. Contrato común

Cada solver debe exponer:

```python
solve(time_limit: float) -> Optional[Solution]
```

y una propiedad:

```python
stats
```

La salida de `solve()` puede ser:

| Resultado | Significado |
|---|---|
| `Solution` | Se encontró una solución válida o candidata |
| `None` | No se encontró solución dentro del tiempo disponible |

La solución retornada debe construirse con:

```python
Solution(puzzle, placements)
```

donde `placements` tiene la forma:

```python
List[Tuple[Clue, Rectangle]]
```

Conceptualmente:

$$
X_i \mapsto R_i
$$

donde $X_i$ es una pista y $R_i$ es el rectángulo asignado.

---

## 3. Entrada común

Todos los algoritmos trabajan sobre un objeto:

```python
Puzzle
```

El `Puzzle` contiene:

- `rows`
- `cols`
- `clues`

Cada `Clue` representa una variable del problema:

$$
X_i
$$

El valor de la pista define el área que debe tener su rectángulo:

$$
area(R_i) = clue_i.value
$$

---

## 4. Generación de candidatos

Antes de buscar una solución, los algoritmos generan rectángulos candidatos para cada pista.

Para una pista con valor $V$, se buscan pares de factores:

$$
h \cdot w = V
$$

donde:

- $h$ es la altura del rectángulo.
- $w$ es el ancho del rectángulo.

Luego se ubican esos rectángulos de forma que contengan la pista.

Un candidato es válido si cumple:

1. Está dentro del tablero.
2. Contiene la pista correspondiente.
3. Tiene área igual al valor de la pista.
4. No contiene otra pista diferente.

El dominio de una pista se representa como:

$$
D_i = \{R_{i1}, R_{i2}, ..., R_{id_i}\}
$$

---

## 5. Restricciones comunes

Todos los algoritmos buscan una asignación que cumpla las reglas de Shikaku.

## Área correcta

Cada rectángulo debe coincidir con el valor de su pista:

$$
area(R_i) = clue_i.value
$$

## No solapamiento

Dos rectángulos distintos no pueden compartir celdas:

$$
R_i \cap R_j = \varnothing
$$

## Cobertura completa

La unión de todos los rectángulos debe cubrir el tablero:

$$
\bigcup_{i=1}^{k} R_i = Grid
$$

## Una pista por rectángulo

Cada rectángulo debe contener exactamente una pista.

---

## 6. Estadísticas comunes

Cada solver reporta estadísticas para comparar rendimiento.

Las métricas principales son:

| Métrica | Significado |
|---|---|
| `candidates_total` | Total de candidatos generados |
| `nodes_visited` | Estados, combinaciones o decisiones evaluadas |
| `backtracks` | Ramas descartadas o retrocesos |
| `elapsed_seconds` | Tiempo total de ejecución |

DP también puede reportar:

| Métrica | Significado |
|---|---|
| `memo_hits` | Estados repetidos evitados |
| `states_memoized` | Estados fallidos guardados |

Estas métricas permiten comparar comportamiento algorítmico, no solo si el puzzle fue resuelto.

---

## 7. Validación común

La validación final se delega a:

```python
solution.is_valid()
```

Esto garantiza que todos los algoritmos se evalúen con la misma regla.

Una solución válida debe cumplir:

$$
area(R_i) = clue_i.value
$$

$$
R_i \cap R_j = \varnothing
$$

$$
\bigcup_i R_i = Grid
$$

La validación tiene costo aproximado:

$$
O(k^2 + N)
$$

donde:

- $k$ es la cantidad de pistas.
- $N = rows \cdot cols$ es la cantidad de celdas.

---

## 8. Comparación entre algoritmos

Los tres algoritmos usan la misma base de candidatos, pero exploran el espacio de búsqueda de manera diferente.

| Algoritmo | Estrategia |
|---|---|
| Fuerza bruta | Prueba combinaciones completas |
| Greedy | Toma decisiones locales sin retroceder |
| DP | Explora estados y memoriza fallos |

La diferencia central está en cómo recorren el árbol de búsqueda.

Fuerza bruta explora:

$$
\prod_{i=1}^{k} d_i
$$

Greedy elige una sola rama del árbol.

DP explora estados, pero evita repetir estados fallidos:

$$
(\text{pistas pendientes}, \text{celdas ocupadas})
$$

---

## 9. Integración con la GUI

La GUI usa el solver principal para resolver o dar pistas.

También usa `visual_solver.py` para ejecutar algoritmos paso a paso.

El flujo visual es:

```text
gui.py -> visual_solver.py -> VisualStep -> gui.py
```

Cada paso visual actualiza:

- Rectángulos colocados.
- Rectángulo actual.
- Métricas.
- Panel lateral de estructuras.
- Barra de estado.

---

## 10. Integración con benchmark

El benchmark puede ejecutar todos los algoritmos sobre los mismos archivos `.txt`.

El flujo es:

```text
puzzle file -> load_puzzle() -> solver.solve() -> stats -> table
```

Esto permite construir tablas comparativas con:

- Tiempo.
- Nodos visitados.
- Backtracks.
- Candidatos.
- Calidad de solución.
- Estado final.

La calidad puede definirse como:

$$
quality =
\begin{cases}
100\%, & \text{si } solution.is\_valid() \\
0\%, & \text{si no hay solución válida}
\end{cases}
$$

---

## 11. Buenas prácticas usadas

## Interfaz uniforme

Todos los algoritmos se usan de la misma forma:

```python
solver = SolverClass(puzzle)
solution = solver.solve(time_limit=30.0)
stats = solver.stats
```

Esto simplifica la comparación.

---

## Reutilización del modelo de dominio

Todos los solvers usan:

```python
Puzzle
Clue
Rectangle
Solution
```

Así se mantiene una sola representación del problema.

---

## Separación de responsabilidades

El solver resuelve.

`puzzle.py` valida el dominio.

`parser.py` carga archivos.

`gui.py` visualiza.

`main.py` ejecuta desde terminal.

---

## Métricas comparables

Las estadísticas compartidas permiten comparar los algoritmos con criterios consistentes.

---

## 12. Rol en el proyecto

La estructura común del solver permite que los algoritmos sean intercambiables.

Esto hace posible comparar fuerza bruta, greedy y DP bajo las mismas condiciones:

```text
mismo puzzle
mismos candidatos
mismo timeout
misma validación
mismas métricas
```