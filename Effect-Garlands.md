# Garlands Effect

![Effect-Garlands settings](images/effect-garlands.png)


Rows of drooping garland curves that stack and move across the display.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Garland Type | slider | 0-4 | Garland droop pattern; 0 is flat, 1-4 create increasingly deep U-shaped sags between attachment points |
| Spacing | slider | 1-100 | Distance between garland rows as a percentage of the buffer size; higher values spread rows further apart |
| Cycles | slider | 0-20 | Number of times the garland animation cycles over the effect duration; controls speed of garland movement |
| Stack Direction | dropdown | Up, Down, Left, Right, Up then Down, Down then Up, Left then Right, Right then Left | Direction the garlands stack and move; "then" options reverse direction at the midpoint of the effect |

Spacing and Cycles both support value curves.

## Tips

Lower Spacing values pack the garland rows tightly together, while higher values spread them out. Use one of the "then" Stack Direction options for a back-and-forth stacking motion instead of continuous scrolling in one direction.

## See Also

- [[Built-in-Effects]]

---
*Last updated: 2026-07-01*
