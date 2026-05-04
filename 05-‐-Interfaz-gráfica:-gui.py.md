# `gui.py` — Interfaz gráfica

## 1. Propósito del archivo

`gui.py` implementa la interfaz gráfica del proyecto usando `tkinter`, una librería incluida en la biblioteca estándar de Python.

Su función es permitir que el usuario interactúe con el tablero de Shikaku de forma visual.

La interfaz permite:

- Cargar puzzles desde archivos `.txt`.
- Dibujar rectángulos sobre el tablero.
- Eliminar rectángulos colocados.
- Validar una solución manual.
- Solicitar una pista.
- Resolver el puzzle con el solucionador sintético.
- Ejecutar visualmente los algoritmos de fuerza bruta, greedy y DP.
- Observar en tiempo real las estructuras internas usadas por los algoritmos.

La relación principal del archivo es:

```text
gui.py -> parser.py -> puzzle.py
gui.py -> solver.py -> puzzle.py
gui.py -> visual_solver.py -> puzzle.py
```

---

## 2. Clase `ShikakuApp`

La clase principal es:

```python
class ShikakuApp:
```

Esta clase administra la ventana, el canvas, los botones, el panel lateral y el estado visual del juego.

Sus atributos principales son:

| Atributo | Función |
|---|---|
| `root` | Ventana principal de Tkinter |
| `puzzle` | Puzzle cargado actualmente |
| `placements` | Rectángulos colocados en el tablero |
| `drag_start` | Celda donde inicia el arrastre del mouse |
| `drag_preview_id` | Rectángulo temporal mostrado durante el arrastre |
| `highlight_rect` | Rectángulo resaltado durante pistas o visualización |
| `visual_running` | Indica si hay una ejecución visual activa |
| `visual_step_iterator` | Iterador de pasos del algoritmo visual |
| `visual_log` | Historial corto de eventos recientes |

`placements` almacena objetos `Rectangle`, los cuales representan las regiones seleccionadas por el usuario o generadas por los algoritmos.

---

## 3. Construcción de la interfaz

La interfaz se construye con tres métodos principales:

```python
self._build_toolbar()
self._build_canvas()
self._build_statusbar()
```

## `_build_toolbar()`

Crea la barra superior de botones.

Incluye las acciones principales:

- `Open puzzle...`
- `Demo`
- `Clear`
- `Validate`
- `Solve (CSP)`
- `Hint`
- `Visual BF`
- `Visual Greedy`
- `Visual DP`
- `Stop`

Cada botón llama a un método `cmd_*`, encargado de ejecutar una acción concreta sobre el tablero.

Los botones visuales ejecutan algoritmos paso a paso usando `VisualSolverRunner`.

---

## `_build_canvas()`

Crea el área principal de trabajo.

Esta sección contiene:

- El `Canvas` donde se dibuja el tablero.
- El panel lateral `Algorithm state`, donde se muestran las estructuras internas del algoritmo.

El canvas registra los eventos del mouse:

```python
<Button-1>
<B1-Motion>
<ButtonRelease-1>
<Button-3>
```

Estos eventos permiten seleccionar, previsualizar, confirmar y eliminar rectángulos.

---

## `_build_statusbar()`

Crea la barra inferior de estado.

Esta barra muestra mensajes sobre el estado actual del juego, por ejemplo:

```text
Loaded puzzle
Rectangle removed
Running visual algorithm: greedy
Visual algorithm finished
```

---

## 4. Carga del puzzle

## `set_puzzle(puzzle)`

Carga un nuevo puzzle en la interfaz.

```python
def set_puzzle(self, puzzle: Puzzle) -> None:
```

Este método:

1. Detiene cualquier visualización activa.
2. Guarda el puzzle recibido.
3. Limpia los rectángulos colocados.
4. Limpia el rectángulo resaltado.
5. Ajusta el tamaño del canvas.
6. Redibuja el tablero.
7. Actualiza el panel lateral y la barra de estado.

El tamaño del canvas se calcula con:

$$
width = cols \cdot CELL\_{SIZE} + 2 \cdot GRID\_{PADDING}
$$

$$
height = rows \cdot CELL\_{SIZE} + 2 \cdot GRID\_{PADDING}
$$

---

## `_demo_puzzle()`

Crea un puzzle inicial de ejemplo.

Este método permite abrir la interfaz con un tablero listo para probar.

---

## 5. Conversión de coordenadas

La interfaz usa dos sistemas de coordenadas:

| Sistema | Uso |
|---|---|
| Pixeles | Posición real del mouse en el canvas |
| Celdas | Posición lógica dentro del tablero |

## `_pixel_to_cell(x, y)`

Convierte una posición en pixeles a una celda `(row, col)`.

```python
def _pixel_to_cell(self, x: int, y: int) -> Optional[Tuple[int, int]]:
```

Su complejidad es:

$$
O(1)
$$

---

## `_cell_to_pixel(row, col)`

Convierte una celda del tablero en coordenadas de pixeles.

```python
def _cell_to_pixel(self, row: int, col: int) -> Tuple[int, int, int, int]:
```

Este método se usa para dibujar celdas, rectángulos, pistas y resaltados.

Su complejidad es:

$$
O(1)
$$

---

## 6. Manejo de eventos

## `_on_left_press(event)`

Guarda la celda donde comienza la selección del rectángulo.

```python
self.drag_start = cell
```

---

## `_on_left_drag(event)`

Dibuja una previsualización del rectángulo mientras el usuario arrastra el mouse.

---

## `_on_left_release(event)`

Confirma el rectángulo seleccionado al soltar el mouse.

El método crea un `Rectangle`, lo agrega a `placements` y redibuja el tablero.

---

## `_on_right_click(event)`

Elimina el rectángulo que contiene la celda seleccionada con clic derecho.

La complejidad es:

$$
O(k)
$$

donde $k$ es la cantidad de rectángulos colocados.

---

## 7. Creación de rectángulos

## `_normalize_drag(a, b)`

Convierte dos celdas en un objeto `Rectangle`.

```python
def _normalize_drag(a, b) -> Rectangle:
```

Ordena las filas y columnas para construir el rectángulo correctamente, sin importar la dirección del arrastre.

El rectángulo usa intervalos semiabiertos:

$$
[r_0, r_1) \times [c_0, c_1)
$$

Por eso se suma `1` al límite final:

```python
Rectangle(r0, c0, r1 + 1, c1 + 1)
```

---

## `_add_player_rectangle(rect)`

Agrega un rectángulo al tablero.

Antes de insertarlo, elimina los rectángulos que se sobreponen con el nuevo.

La complejidad es:

$$
O(k)
$$

donde $k$ es la cantidad de rectángulos colocados.

---

## 8. Renderizado del tablero

## `redraw()`

Redibuja todo el tablero.

```python
def redraw(self) -> None:
```

Este método:

1. Limpia el canvas.
2. Dibuja los rectángulos colocados.
3. Dibuja las líneas de la grilla.
4. Dibuja las pistas numéricas.
5. Dibuja el rectángulo resaltado, si existe.

Si el tablero tiene $N = rows \cdot cols$ celdas y $k$ rectángulos colocados, el costo aproximado es:

$$
O(N + k)
$$

---

## 9. Comandos principales

## `cmd_open()`

Abre un selector de archivos y carga un puzzle con:

```python
load_puzzle(path)
```

Después llama a `set_puzzle()` para mostrarlo en la interfaz.

---

## `cmd_clear()`

Limpia todos los rectángulos colocados, borra el resaltado y actualiza el panel lateral.

```python
self.placements.clear()
self.highlight_rect = None
```

---

## `cmd_validate()`

Valida la solución construida por el usuario.

El método asocia cada pista con un rectángulo que:

1. Contiene la pista.
2. Tiene área igual al valor de la pista.

Luego construye una `Solution` y ejecuta:

```python
sol.is_valid()
```

Una solución válida cumple:

$$
area(R_i) = clue_i.value
$$

$$
R_i \cap R_j = \varnothing
$$

$$
\bigcup_i R_i = Grid
$$

---

## `cmd_solve()`

Ejecuta el solucionador sintético principal.

```python
solver = ShikakuSolver(self.puzzle)
solution = solver.solve(time_limit=30.0)
```

Cuando encuentra una solución, reemplaza los rectángulos actuales por los rectángulos de `solution.placements`.

También muestra estadísticas de ejecución:

- Tiempo.
- Nodos visitados.
- Backtracks.

---

## `cmd_hint()`

Genera una pista parcial usando el solver.

El método:

1. Ejecuta el solver.
2. Busca un rectángulo correcto que aún no esté colocado.
3. Elimina rectángulos que se sobreponen con esa pista.
4. Agrega el rectángulo correcto.
5. Resalta el rectángulo agregado.
6. Redibuja el tablero.

---

## 10. Visualización de algoritmos

## `cmd_visual_algorithm(algorithm)`

Ejecuta visualmente un algoritmo sobre el puzzle cargado.

```python
def cmd_visual_algorithm(self, algorithm: str) -> None:
```

Los algoritmos disponibles son:

```text
brute_force
greedy
dp
```

El método crea un `VisualSolverRunner` y obtiene un iterador de pasos:

```python
runner = VisualSolverRunner(self.puzzle)
self.visual_step_iterator = iter(
    runner.steps(algorithm=algorithm, time_limit=30.0)
)
```

Cada paso representa un evento del algoritmo.

---

## `cmd_stop_visual()`

Detiene la ejecución visual activa.

```python
self.visual_running = False
self.visual_step_iterator = None
```

---

## `_consume_visual_step()`

Consume un paso del algoritmo visual.

El método usa:

```python
self.root.after(self.visual_delay_ms, self._consume_visual_step)
```

Esto permite actualizar la interfaz paso a paso sin congelar la ventana.

---

## `_apply_visual_step(step)`

Aplica un paso visual sobre el tablero.

Este método:

1. Actualiza los rectángulos colocados.
2. Actualiza el rectángulo resaltado.
3. Guarda el evento en `visual_log`.
4. Redibuja el tablero.
5. Actualiza el panel lateral.
6. Actualiza la barra de estado.

---

## `_update_visual_panel(step)`

Actualiza el panel lateral `Algorithm state`.

El panel muestra:

- Algoritmo.
- Evento actual.
- Mensaje.
- Candidatos generados.
- Nodos visitados.
- Backtracks.
- Memo hits.
- Estados memorizados.
- Celdas ocupadas.
- Pistas restantes.
- Clue actual.
- Rectángulo actual.
- Eventos recientes.

---

## 11. Buenas prácticas usadas

## Separación de responsabilidades

`gui.py` concentra la interacción visual del usuario.

La carga de puzzles se realiza mediante:

```python
load_puzzle(path)
```

La solución sintética se obtiene mediante:

```python
ShikakuSolver(puzzle).solve()
```

La visualización paso a paso se obtiene mediante:

```python
VisualSolverRunner(puzzle)
```

---

## Programación dirigida por eventos

La interfaz responde a eventos del usuario:

- Click.
- Arrastre.
- Soltar mouse.
- Clic derecho.
- Botones.
- Pasos programados con `root.after(...)`.

Este enfoque es natural para aplicaciones gráficas con `tkinter`.

---

## Reutilización del modelo de dominio

La interfaz usa directamente las clases del dominio:

```python
Puzzle
Clue
Rectangle
Solution
```

Esto mantiene consistencia entre la GUI, la CLI, el parser y los algoritmos.

---

## Bajo acoplamiento

La GUI se comunica con las demás capas usando APIs públicas:

```text
load_puzzle()
ShikakuSolver.solve()
VisualSolverRunner.steps()
Solution.is_valid()
Rectangle.overlaps()
Rectangle.contains()
```

---

## Feedback visual

La interfaz actualiza el tablero, el resaltado, el panel lateral y la barra de estado después de cada acción relevante.

Esto permite observar tanto la solución construida como las estructuras internas usadas por cada algoritmo.

---

## 12. Relación con el enfoque algorítmico

La interfaz permite ejecutar y observar diferentes algoritmos sobre el mismo tablero.

El flujo general para la visualización es:

```text
usuario -> gui.py -> visual_solver.py -> VisualStep -> gui.py
```

Cada `VisualStep` actualiza:

- El tablero.
- El rectángulo actual.
- Las estadísticas.
- El panel de estructuras.

Esto permite comparar fuerza bruta, greedy y DP desde la misma interfaz gráfica.