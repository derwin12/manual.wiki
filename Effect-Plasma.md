# Plasma Effect

[Built-in Effects](Built-in-Effects) › **Plasma**

![Effect-Plasma settings](images/effect-plasma.png)


Animated color noise with sine-wave interference patterns and rich flowing colors.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Color Choice | dropdown | Normal, Preset Colors 1, Preset Colors 2, Preset Colors 3, Preset Colors 4 | Color scheme: Normal uses the effect's palette colors; the presets use built-in color combinations with different hue ranges (default Normal) |
| Add Twist to Effect | slider | 1-10 | Selects the formula used to generate the pattern; higher values give more complex, twisted interference patterns (default 1) |
| Line Density | slider | 1-10 | How tightly packed the wave lines are; higher values give finer patterns with more color changes across the model (default 1) |
| Speed | slider | 0-100 | How fast the pattern flows (default 10) |

Speed supports a [value curve](Value-Curves).

## Tips

Plasma is great for background layers. Layer a Shimmer on top for a sparkle-over-plasma look.

Plasma renders with SIMD acceleration using fast math, so the same sequence can differ by one brightness level on a few channels between different CPU types, a difference too small to see.

## See Also

- [Shimmer effect](Effect-Shimmer)
- [Butterfly effect](Effect-Butterfly) - another flowing color pattern
- [Changing Color Settings](Changing-Color-Settings)
- [Layer Blending](Layer-Blending)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/Plasma.json, src-core/effects/PlasmaEffect.cpp); originally generated from effectmetadata -->
