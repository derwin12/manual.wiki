# Butterfly Effect

[Built-in Effects](Built-in-Effects) › **Butterfly**

![Effect-Butterfly settings](images/effect-butterfly.png)


Draws animated mathematical butterfly/plasma curves with configurable styles and color schemes.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Colors | choice | Rainbow, Palette | Color source: Rainbow uses a full HSV rainbow cycle, Palette uses the palette colors (default Rainbow) |
| Style | slider | 1-10 | Pattern formula; styles 1-5 produce geometric butterfly-like patterns, styles 6-10 generate animated plasma effects (default 1) |
| Bkgrd Chunks | slider | 1-10 | Divides the pattern into repeated segments, increasing the frequency of the function for more detailed or tiled patterns (default 1) |
| Bkgrd Skip | slider | 2-10 | Spacing interval used when sampling the pattern; higher values skip more of it for a coarser, more spread-out look (default 2) |
| Speed | slider | 0-100 | Animation rate; for styles 1-5 this sets the scroll rate, for plasma styles 6-10 higher values give slower, smoother animation (default 10) |
| Direction | choice | Normal, Reverse | Animation direction; Reverse inverts the pattern movement (default Normal) |

Bkgrd Chunks, Bkgrd Skip, and Speed support [value curves](Value-Curves).

## Tips

Style 1 gives the classic butterfly shape; styles 2-5 produce related geometric variants, while styles 6-10 switch to smoother plasma-style animation. Use Bkgrd Chunks and Bkgrd Skip together to tile or coarsen the pattern, and animate Speed with a value curve for dynamic acceleration.

Since 2026.20 the accelerated (SIMD) render path uses a faster math library, so a few channels can differ by one brightness level between CPU types. This is not visible in practice.

## See Also

- [Built-in Effects](Built-in-Effects)
- [Plasma Effect](Effect-Plasma)
- [Value Curves](Value-Curves)
- [Changing Color Settings](Changing-Color-Settings)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/Butterfly.json, src-core/effects/ButterflyEffect.cpp); originally generated from effectmetadata -->
