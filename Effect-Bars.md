# Bars Effect

[Built-in Effects](Built-in-Effects) › **Bars**

![Effect-Bars settings](images/effect-bars.png)


Animated bars built from the color palette that move, expand, compress, or sit static, with optional highlight and 3D shading.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Palette Rep | slider | 1-5 | Number of times the full palette color sequence repeats across the model; higher values produce more, thinner bars (default 1) |
| Cycles | slider | 0.0-30.0 | Number of times the bars scroll completely across the model during the effect; higher values move the bars faster (default 1.0) |
| Direction | choice | up, down, expand, compress, Left, Right, H-expand, H-compress, Alternate Up, Alternate Down, Alternate Left, Alternate Right, Custom Horz, Custom Vert, Custom | Direction the bars travel. Expand/compress radiate from or collapse toward a center point; Alternate modes snap bars one step at a time; Custom Horz/Vert place static bars with an adjustable center offset; Custom moves the bars at any angle set by Angle (default up) |
| Angle | slider | -180 to 180 | Direction in degrees the bars travel when Direction is Custom: 0 is right, 90 is up, -90 is down, 180 or -180 is left (default 90) |
| Center Point | slider | -100 to 100 | Shifts the expansion/compression origin or the static bar offset; 0 is model center, negative shifts left/down, positive shifts right/up (default 0) |
| Highlight | checkbox | on/off | Adds a bright white highlight line at the leading edge of each bar |
| Use First Color for Highlight | checkbox | on/off | When Highlight is enabled, uses the first palette color for the highlight line instead of white, excluding that color from the bar pattern |
| 3D | checkbox | on/off | Applies a brightness/alpha gradient within each bar, fading from full brightness at one edge to dark at the other |
| Gradient | checkbox | on/off | Smoothly blends colors between adjacent bars instead of hard edges, creating a continuous gradient across the palette |

Center Point is only enabled when Direction is expand, compress, H-expand, H-compress, Custom Horz, or Custom Vert. Angle is only enabled when Direction is Custom.

Palette Rep, Cycles, Angle, and Center Point support [value curves](Value-Curves).

## Tips

Use `expand` or `compress` with a shifted Center Point for an off-axis heartbeat feel. `Gradient` works best with a multi-color palette. Increase Palette Rep to get many thin bars instead of a few wide ones.

The `Custom` direction (added in 2026.19) moves the bars along any angle - for example 45 for a diagonal sweep up and to the right. Put a value curve on Angle to make the direction of travel rotate during the effect.

## See Also

- [Built-in Effects](Built-in-Effects)
- [Value Curves](Value-Curves)
- [Changing Color Settings](Changing-Color-Settings)
- [Color Wash Effect](Effect-ColorWash)
- [Spirals Effect](Effect-Spirals)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/Bars.json, src-core/effects/BarsEffect.cpp); originally generated from effectmetadata -->
