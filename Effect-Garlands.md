# Garlands Effect

[Built-in Effects](Built-in-Effects) › **Garlands**

![Effect-Garlands settings](images/effect-garlands.png)


Rows of drooping garland curves that stack and move across the display.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Garland Type | slider | 0-4 | Garland droop pattern; 0 is flat, 1-4 create increasingly deep U-shaped sags between attachment points (default 0) |
| Spacing | slider | 1-100 | Distance between garland rows as a percentage of the buffer size; higher values spread rows further apart (default 10) |
| Cycles | slider | 0.0-20.0 | Number of times the garland animation cycles over the effect duration; controls the speed of garland movement (default 1.0) |
| Stack Direction | choice | Up, Down, Left, Right, Up then Down, Down then Up, Left then Right, Right then Left | Direction the garlands stack and move; the "then" options reverse direction at the midpoint of the effect (default Up) |

Spacing and Cycles support [value curves](Value-Curves).

## Tips

Lower Spacing values pack the garland rows tightly together, while higher values spread them out. Use one of the "then" Stack Direction options for a back-and-forth stacking motion instead of continuous scrolling in one direction.

## See Also

- [Built-in Effects](Built-in-Effects)
- [Tree Effect](Effect-Tree)
- [Fill Effect](Effect-Fill)
- [Value Curves](Value-Curves)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/Garlands.json, src-core/effects/GarlandsEffect.cpp); originally generated from effectmetadata -->
