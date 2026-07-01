# On Effect

![Effect-On settings](images/effect-on.png)


Displays a palette color at a set brightness, with an optional linear ramp between a start and end intensity, repeating cycles, transparency, and a shimmer flicker between two palette colors.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Start Intensity | slider | 0-100 | Brightness level at the beginning of the effect, as a percentage of the palette color's full value |
| End Intensity | slider | 0-100 | Brightness level at the end of the effect, as a percentage. Intensity ramps linearly from Start to End over the effect duration |
| Transparency | slider | 0-100 | Alpha transparency of the effect. 0 is fully opaque; 100 is fully transparent, letting effects on lower layers show through. Supports a value curve |
| Cycle Count | slider | 0.0-100.0 | Number of times the start-to-end intensity ramp repeats over the effect duration. Values greater than 1 create a pulsing look |
| Shimmer | checkbox | true/false | When enabled, alternates between the first and second palette colors on each frame, creating a rapid flickering shimmer |

## Tips

Set Start Intensity=100 and End Intensity=0 for a fade-out, or the reverse for a fade-in. Increase Cycle Count above 1 to repeat the ramp multiple times for a pulsing effect. Enable Shimmer with a two-color palette for a flicker effect.

## See Also

- [[Built-in-Effects]]

---
*Last updated: 2026-07-01*
