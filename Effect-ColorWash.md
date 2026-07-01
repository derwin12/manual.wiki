# ColorWash Effect

![Effect-ColorWash settings](images/effect-colorwash.png)


Fills the display with blended palette colors, with optional horizontal/vertical fading, shimmer, and circular palette wrapping.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Count | slider | 0.1-20 | Number of times the full palette color sequence cycles during the effect; higher values make color transitions happen faster |
| Vertical Fade | checkbox | true/false | Fades the wash color from full brightness at the vertical center to black at the top and bottom edges |
| Horizontal Fade | checkbox | true/false | Fades the wash color from full brightness at the horizontal center to black at the left and right edges |
| Reverse Fades | checkbox | true/false | Reverses the vertical/horizontal fades so brightness is at the edges and fades to black at the center |
| Shimmer | checkbox | true/false | Alternates between the current wash color and black on every other frame for a rapid strobe-like flicker |
| Circular Palette | checkbox | true/false | Wraps the palette by blending the last color back into the first for a seamless continuous color loop |

The JSON declares no visibility/enable-disable rules between these settings — all six are always active regardless of the others' values.

## Tips

ColorWash is the simplest way to put a gradient wash across a matrix. Combine Vertical Fade and Horizontal Fade for a fade toward the center from all edges (or toward the edges if Reverse Fades is checked). Circular Palette is useful with multi-color palettes to avoid a visible hard cut when the cycle restarts.

## See Also

- [[Built-in-Effects]]

---
*Last updated: 2026-07-01*
