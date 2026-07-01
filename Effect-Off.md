# Off Effect

![Effect-Off settings](images/effect-off.png)


Turns every pixel off on this model; if set to be transparent it does not change any pixels.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Style | dropdown | Black, Transparent, Black -> Transparent, Transparent -> Black | Controls how pixels are turned off. Black sets all pixels to black, Transparent leaves pixels unchanged, and the conversion modes swap black pixels to transparent or vice versa (default Black) |

## Tips

Use `Transparent` style to leave gaps in a multi-layer composition so lower layers show through. Use the `Black -> Transparent` or `Transparent -> Black` conversion modes to swap only the black pixels for transparency (or back), without affecting any other colors already rendered on the model.

## See Also

- [[Built-in-Effects]]

---
*Last updated: 2026-07-01*
