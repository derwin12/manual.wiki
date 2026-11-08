# Off Effect

[Built-in Effects](Built-in-Effects) › **Off**

![Effect-Off settings](images/effect-off.png)


Turns every pixel off on this model; if set to be transparent it does not change any pixels.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Style | choice | Black, Transparent, Black -> Transparent, Transparent -> Black | How pixels are turned off. Black sets all pixels to black, Transparent leaves pixels unchanged, and the two conversion modes swap black pixels to transparent or vice versa (default Black) |

## Tips

Use `Transparent` style to leave gaps in a multi-layer composition so lower layers show through. Use the `Black -> Transparent` or `Transparent -> Black` conversion modes to swap only the black pixels for transparency (or back), without affecting any other colors already rendered on the model.

The non-Black styles only do something useful with **Canvas** mode turned on in [Layer Blending](Layer-Blending), and Canvas mode on a Black Off effect does nothing but slow rendering - the sequence checker warns about both combinations. Older sequences that used the former "Transparent" checkbox are converted to the matching Style automatically.

## See Also

- [Built-in Effects](Built-in-Effects)
- [On Effect](Effect-On)
- [Layer Blending](Layer-Blending)
- [Changing An Effect](Changing-An-Effect)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/Off.json, src-core/effects/OffEffect.cpp); originally generated from effectmetadata -->
