# Conway's Game of Life

Conway's Game of Life is a cellular automaton devised by the mathematician John Horton Conway. It's a zero-player game that evolves based on an initial configuration and a set of simple rules.

## Board and cells
- The universe is an infinite two-dimensional grid of square cells.
- Each cell is either alive (on) or dead (off).
- Time advances in discrete steps called generations.

## The rules (applied to every cell simultaneously each generation)
1. Any live cell with fewer than two live neighbours dies (underpopulation).
2. Any live cell with two or three live neighbours lives on to the next generation (survival).
3. Any live cell with more than three live neighbours dies (overpopulation).
4. Any dead cell with exactly three live neighbours becomes a live cell (reproduction).

Note: "Neighbours" means the eight surrounding cells (horizontal, vertical, and diagonal).

## How it evolves
- Given an initial configuration (the seed), these rules are applied to every cell to compute the next generation.
- Iterating this step produces patterns that may stabilize (still lifes), oscillate, move, or grow chaotically.

## Common example patterns

### Still life (does not change)
Block (2x2):

```
##
##
```

### Oscillator (repeats every N generations)
Blinker (period 2):

Generation 0:
```
.#.
.#.
.#.
```
Generation 1:
```
...
###
...
```
(Here `#` = live cell, `.` = dead cell.)

### Spaceship (moves across the board)
Glider (moves diagonally):

One small orientation of the glider:
```
.#.
..#
###
```

## Tips & usage notes
- Implementations typically use a finite grid with an edge policy: wrap (toroidal), fixed dead edges, or dynamically expanding grid.
- For debugging or visualization, render live cells as `#` or a filled square and dead cells as `.` or blank.
- Small changes to the initial seed can produce drastically different behaviour—try experimenting!

## References
- John Conway — Game of Life (classic rules).

---
Generated README containing the basic rules and a few example patterns.
