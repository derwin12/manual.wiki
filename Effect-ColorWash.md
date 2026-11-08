# ColorWash Effect

[Built-in Effects](Built-in-Effects) › **ColorWash**

![Effect-ColorWash settings](images/effect-colorwash.png)


Fills the display with blended palette colors, with optional horizontal/vertical fading, shimmer, and circular palette wrapping.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Count | slider | 0.1-20.0 | Number of times the full palette color sequence cycles during the effect; higher values make color transitions happen faster (default 1.0) |
| Vertical Fade | checkbox | on/off | Fades the wash color from full brightness at the vertical center to black at the top and bottom edges |
| Horizontal Fade | checkbox | on/off | Fades the wash color from full brightness at the horizontal center to black at the left and right edges |
| Reverse Fades | checkbox | on/off | Reverses the vertical/horizontal fades so brightness is at the edges and fades to black at the center |
| Shimmer | checkbox | on/off | Alternates between the current wash color and black on every other frame for a rapid strobe-like flicker |
| Circular Palette | checkbox | on/off | Wraps the palette by blending the last color back into the first for a seamless continuous color loop |

Count supports a [value curve](Value-Curves). All six settings are always active.

## Tips

ColorWash is the simplest way to put a gradient wash across a matrix. Combine Vertical Fade and Horizontal Fade for a fade toward the center from all edges (or toward the edges if Reverse Fades is checked). Circular Palette is useful with multi-color palettes to avoid a visible hard cut when the cycle restarts.

## See Also

- [Built-in Effects](Built-in-Effects)
- [On Effect](Effect-On)
- [Changing Color Settings](Changing-Color-Settings)
- [Value Curves](Value-Curves)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/ColorWash.json, src-core/effects/ColorWashEffect.cpp); originally generated from effectmetadata -->
