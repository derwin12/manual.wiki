# On Effect

[Built-in Effects](Built-in-Effects) › **On**

![Effect-On settings](images/effect-on.png)


Displays a palette color at a set brightness, with an optional linear ramp between a start and end intensity, repeating cycles, transparency, and a shimmer flicker between two palette colors.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Start Intensity | slider | 0-100 | Brightness at the beginning of the effect, as a percentage of the palette color's full value (default 100) |
| End Intensity | slider | 0-100 | Brightness at the end of the effect, as a percentage. Intensity ramps linearly from Start to End over the effect duration (default 100) |
| Transparency | slider | 0-100 | Alpha transparency of the effect. 0 is fully opaque; 100 is fully transparent, letting effects on lower layers show through. Supports a value curve (default 0) |
| Cycle Count | slider | 0.0-100.0 | Number of times the start-to-end intensity ramp repeats over the effect duration. Values greater than 1 create a pulsing look (default 1.0) |
| Shimmer | checkbox | on/off | Alternates between the first and second palette colors on each frame, creating a rapid flickering shimmer (default off) |

## Tips

Set Start Intensity=100 and End Intensity=0 for a fade-out, or the reverse for a fade-in. Increase Cycle Count above 1 to repeat the ramp multiple times for a pulsing effect. Enable Shimmer with a two-color palette for a flicker effect.

## See Also

- [Built-in Effects](Built-in-Effects)
- [Off Effect](Effect-Off)
- [Shimmer Effect](Effect-Shimmer)
- [Value Curves](Value-Curves)
- [Changing Color Settings](Changing-Color-Settings)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/On.json, src-core/effects/OnEffect.cpp); originally generated from effectmetadata -->
