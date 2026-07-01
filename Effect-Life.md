# Life Effect

![Effect-Life settings](images/effect-life.png)


Conway's Game of Life cellular automaton — a randomly seeded population of cells evolves generation by generation according to a selectable ruleset.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Cells to start | slider | 0-100 | Percentage of buffer cells that are initially alive; higher values create a denser starting population |
| Type | slider | 0-4 | Selects the cellular automaton ruleset: 0=B3/S23 (classic Conway), 1=B35/S236, 2=B357/S1358, 3=B378/S235678, 4=B25678/S5678 — each produces different growth/decay patterns |
| Speed | slider | 1-30 | Controls how fast generations advance; higher values evolve the population more rapidly |

## Tips

"Cells to start" and "Type" are lockable, so you can hold the starting density and ruleset constant while adjusting other settings. Try different Type values (0-4) to see very different growth and decay behavior from the same starting density — some rulesets die out quickly while others sustain long-lived, sprawling patterns.

## See Also

- [[Built-in-Effects]]

---
*Last updated: 2026-07-01*
