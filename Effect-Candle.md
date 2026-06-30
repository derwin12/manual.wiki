# Candle Effect

![Effect-Candle settings](images/effect-candle.png)


Simulates realistic flickering candle flames driven by wind and agility parameters.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Flame Agility | slider | 1-10 | How quickly the flame reacts |
| Wind Baseline | slider | 0-255 | Base wind intensity |
| Wind Variability | slider | 0-10 | Randomness of wind changes |
| Wind Calmness | slider | 0-10 | Stability of wind over time |
| Per Node | checkbox | true/false | Simulate flame independently per pixel |
| Use Palette | checkbox | true/false | Use custom color palette instead of default fire colors |

## Tips

High Wind Variability combined with low Wind Calmness creates wild flickering. `Per Node` on small models looks great.

## See Also

- [[Built-in-Effects]]

---
*Last updated: 2026-06-30*
