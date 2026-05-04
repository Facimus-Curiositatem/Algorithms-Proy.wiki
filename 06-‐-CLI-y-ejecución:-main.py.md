# `main.py` — CLI y ejecución

## 1. Propósito del archivo

`main.py` implementa la interfaz de línea de comandos del proyecto.

Su función es permitir ejecutar el sistema desde terminal para:

- Resolver un puzzle desde archivo.
- Abrir la interfaz gráfica.
- Ejecutar benchmarks sobre varios puzzles.

La relación principal del archivo es:

```text
main.py -> parser.py -> puzzle.py
main.py -> solver.py -> puzzle.py
main.py -> gui.py
```
---

## 2. Comandos disponibles

La CLI se construye con `argparse` y expone tres subcomandos principales:

```bash
python main.py solve <puzzle>
python main.py gui
python main.py bench
```

Cada comando está asociado a una función controladora:

| Comando | Función |
|---|---|
| `solve` | `cmd_solve()` |
| `gui` | `cmd_gui()` |
| `bench` | `cmd_bench()` |

---

## 3. Comando `solve`

El comando `solve` resuelve un puzzle individual.

Ejemplo:

```bash
python main.py solve puzzle_5x5_easy.txt
```

También permite guardar la solución:

```bash
python main.py solve puzzle_5x5_easy.txt --output solution.txt
```

Y definir un límite de tiempo:

```bash
python main.py solve puzzle_5x5_easy.txt --timeout 30
```

---

## `cmd_solve(args)`

La función `cmd_solve()` ejecuta el flujo completo para resolver un archivo.

```python
def cmd_solve(args: argparse.Namespace) -> int:
```

Su proceso es:

1. Carga el puzzle con `load_puzzle()`.
2. Imprime las dimensiones y pistas del tablero.
3. Crea un `ShikakuSolver`.
4. Ejecuta `solver.solve()`.
5. Imprime estadísticas del solver.
6. Muestra la solución en consola.
7. Guarda la solución si se recibe `--output`.

El solver se ejecuta con:

```python
solution = solver.solve(time_limit=args.timeout)
```

Si no encuentra solución, retorna código `1`.

Si encuentra solución, retorna código `0`.

---

## 4. Renderizado de soluciones

## `_render_solution(solution)`

Esta función convierte una `Solution` en una grilla de etiquetas para imprimirla en consola.

```python
def _render_solution(solution: Solution) -> str:
```

Cada rectángulo recibe una etiqueta entera.

Ejemplo:

```text
1 1 1
2 2 3
2 2 3
```

Internamente usa:

```python
solution.puzzle
solution.placements
```

Si la solución cubre $N = rows \cdot cols$ celdas, el costo de renderizado es:

$$
O(N)
$$

---

## 5. Comando `gui`

El comando `gui` abre la interfaz gráfica.

```bash
python main.py gui
```

---

## `cmd_gui(_args)`

La función `cmd_gui()` importa y ejecuta la GUI.

```python
def cmd_gui(_args: argparse.Namespace) -> int:
```

El import se hace de forma tardía:

```python
from gui import main as gui_main
```

Esto permite usar los comandos de consola aunque la interfaz gráfica no se haya ejecutado todavía.

El flujo es:

```text
main.py -> gui.py -> ShikakuApp
```

---

## 6. Comando `bench`

El comando `bench` ejecuta el solver sobre todos los archivos `.txt` de una carpeta.

Ejemplo:

```bash
python main.py bench --folder . --timeout 30
```

---

## `cmd_bench(args)`

La función `cmd_bench()` automatiza pruebas sobre varios puzzles.

```python
def cmd_bench(args: argparse.Namespace) -> int:
```

Su proceso es:

1. Verifica que la carpeta exista.
2. Busca archivos `.txt`.
3. Carga cada puzzle.
4. Ejecuta el solver.
5. Valida la solución.
6. Imprime una tabla con métricas.

La tabla incluye:

| Métrica | Significado |
|---|---|
| `puzzle` | Nombre del archivo |
| `size` | Dimensión del tablero |
| `clues` | Número de pistas |
| `cands` | Candidatos generados |
| `nodes` | Nodos visitados |
| `time(ms)` | Tiempo de ejecución |
| `status` | `OK` o `FAIL` |

El estado se calcula con:

```python
status = "OK" if solution and solution.is_valid() else "FAIL"
```

---

## 7. Estadísticas del solver

`main.py` muestra las estadísticas producidas por el solver:

```text
candidates generated
search nodes visited
backtracks
elapsed
```

Estas métricas permiten comparar el comportamiento algorítmico.

En términos generales:

- `candidates generated`: tamaño inicial del espacio de búsqueda.
- `search nodes visited`: cantidad de estados explorados.
- `backtracks`: ramas descartadas.
- `elapsed`: tiempo total de ejecución.

Estas métricas son necesarias para la comparación experimental entre algoritmos.

---

## 8. Construcción del parser de argumentos

## `build_parser()`

Esta función configura la CLI completa.

```python
def build_parser() -> argparse.ArgumentParser:
```

Define:

- Nombre del programa.
- Descripción.
- Subcomandos.
- Argumentos de cada subcomando.
- Función que ejecuta cada comando.

Cada subcomando se registra con:

```python
set_defaults(func=...)
```

Esto permite que `main()` invoque directamente la función asociada al comando seleccionado.

---

## 9. Función `main(argv)`

La función `main()` es el punto de entrada lógico del programa.

```python
def main(argv: List[str] = None) -> int:
```

Su proceso es:

1. Construye el parser.
2. Procesa los argumentos.
3. Ejecuta la función asociada al comando.
4. Retorna el código de salida.

El flujo es:

```text
argumentos -> argparse -> cmd_* -> resultado
```

Al final del archivo se ejecuta:

```python
if __name__ == "__main__":
    sys.exit(main())
```

Esto permite correr el proyecto directamente desde terminal.

---

## 10. Complejidad

`main.py` no define el costo principal del algoritmo. Su costo depende del comando ejecutado.

Para `solve`, el costo está dominado por el solver:

$$
T_{solve} = T_{load} + T_{solver} + T_{render}
$$

donde:

$$
T_{load} = O(N)
$$

$$
T_{render} = O(N)
$$

y $T_{solver}$ depende del algoritmo usado.

Para `bench`, si hay $m$ puzzles en la carpeta, el costo total es:

$$
T_{bench} = \sum_{j=1}^{m} T_{solve_j}
$$

---

## 11. Buenas prácticas usadas

## Separación de responsabilidades

`main.py` coordina la ejecución desde terminal.

La lectura de puzzles se delega a:

```python
load_puzzle()
```

La escritura de soluciones se delega a:

```python
save_solution()
```

La solución algorítmica se delega a:

```python
ShikakuSolver
```

---

## Controladores por comando

Cada subcomando tiene su propia función:

```python
cmd_solve()
cmd_gui()
cmd_bench()
```

Esto mantiene el código organizado y facilita extender la CLI.

---

## Import tardío de la GUI

La GUI se importa dentro de `cmd_gui()`.

Esto mejora la compatibilidad en entornos sin interfaz gráfica y permite correr `solve` o `bench` desde terminal.

---

## Tipado explícito

El archivo usa anotaciones de tipos en funciones principales:

```python
def main(argv: List[str] = None) -> int:
def cmd_solve(args: argparse.Namespace) -> int:
def cmd_bench(args: argparse.Namespace) -> int:
```

Esto mejora la claridad de la interfaz interna.

---

## Salidas reproducibles

El comando `bench` imprime una tabla uniforme, útil para reportes y comparación de rendimiento.

---

## 12. Relación con el enfoque algorítmico

`main.py` permite ejecutar y medir el solver desde consola.

El flujo principal para resolver un puzzle es:

```text
usuario -> main.py -> parser.py -> solver.py -> Solution -> main.py
```

Para benchmarking:

```text
carpeta de puzzles -> main.py -> solver.py -> métricas
```

Esto convierte la CLI en una herramienta útil para comparar algoritmos con los mismos puzzles, límites de tiempo y métricas de salida.