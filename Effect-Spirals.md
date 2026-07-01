# Spirals Effect

![Effect-Spirals settings](images/effect-spirals.png)


Spiral color bands that wrap around the model, with adjustable count, thickness, rotation, and movement.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Palette Rep | slider | 1-5 | Number of times the full color palette is repeated across the spirals. Higher values create more spiral arms by duplicating the palette pattern. |
| Spiral Wraps | slider | -30 to 30 | Number of times each spiral arm wraps around the model from bottom to top. Negative values reverse the wrap direction. Larger absolute values produce tighter spirals. |
| Thickness | slider | 0-100 | Width of each spiral arm as a percentage of the available space. At 100% the arms fill the entire model with no gaps between them. |
| Movement | slider | -20 to 20 | Speed and direction of the spiral rotation. Positive values rotate in one direction, negative in the other. Zero keeps the spirals stationary. |
| Blend | checkbox | true/false | When enabled, blends all palette colors vertically across each spiral arm instead of using distinct per-arm colors. |
| 3D | checkbox | true/false | When enabled, applies a brightness gradient across each spiral arm to simulate a 3D shading effect, making the arms appear rounded. |
| Grow | checkbox | true/false | When enabled, the spiral arms gradually increase in thickness over the effect duration. |
| Shrink | checkbox | true/false | When enabled, the spiral arms gradually decrease in thickness over the effect duration. When both Grow and Shrink are enabled, the arms grow then shrink. |

Palette Rep, Spiral Wraps, Thickness, and Movement all support value curves.

## Tips

Combine Grow and Shrink to make spiral arms pulse in thickness over the effect. Use opposite-sign Movement or Spiral Wraps values to reverse the spin/wrap direction without changing other settings.

## See Also

- [[Built-in-Effects]]

---
*Last updated: 2026-07-01*
