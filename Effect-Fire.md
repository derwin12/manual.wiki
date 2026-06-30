# Fire Effect

![Effect-Fire settings](images/effect-fire.png)


Realistic fire simulation with flames rising from a base location, supporting music-reactive growth.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Height | slider | 1-100 | Flame height as % of model |
| Hue Shift | slider | 0-100 | Shift fire color — 0=orange, higher=teal |
| Growth Cycles | slider | 0-20 | Frames for fire to grow to full height |
| Grow With Music | checkbox | true/false | Fire height follows audio level |
| Location | dropdown | Bottom, Top, Left, Right | Edge where flames originate |

## Tips

Set Location to Bottom and use a matrix model for classic flames. `Grow With Music` creates great bass-hit effects.

## See Also

- [[Built-in-Effects]]

---
*Last updated: 2026-06-30*
