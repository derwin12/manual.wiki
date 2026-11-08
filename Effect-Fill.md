# Fill Effect

[Built-in Effects](Built-in-Effects) › **Fill**

![Effect-Fill settings](images/effect-fill.png)


Progressively fills the buffer from an edge, with optional banded/striped patterns.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Position | slider | 0-100 | How far the fill extends across the buffer as a percentage; typically animated with a value curve for a filling/emptying motion (default 100) |
| Band Size | slider | 0-250 | Width of each colored band in pixels; when zero, colors blend smoothly across the fill area (default 0) |
| Skip Size | slider | 0-250 | Number of blank (black) pixels between each colored band; only applies when Band Size is greater than zero (default 0) |
| Offset | slider | 0-100 | Shifts the starting position of the fill; interpretation depends on Offset in Pixels (default 0) |
| Offset in Pixels | checkbox | on/off | When on, Offset is in pixels; when off, Offset is a percentage of the buffer dimension (default on) |
| Change Color based on Time | checkbox | on/off | When on, color comes from the effect's time position; when off, color is based on spatial position within the fill (default off) |
| Wrap | checkbox | on/off | Wraps the fill around to the beginning of the buffer after reaching the end (default on) |
| Direction | choice | Up, Down, Left, Right | Direction the fill progresses across the buffer (default Up) |

Position, Band Size, Skip Size, and Offset support [value curves](Value-Curves). All settings are always available.

## Tips

Animate Position with a value curve to create a classic filling or draining motion. Set Band Size above zero and pair it with Skip Size to create striped/banded fills instead of a solid block. Enable Change Color based on Time to have the fill's color shift over the effect's duration rather than by position.

Fill renders on the GPU/SIMD path where available, so it is fast even on large models.

## See Also

- [Built-in Effects](Built-in-Effects)
- [Curtain Effect](Effect-Curtain)
- [Bars Effect](Effect-Bars)
- [Value Curves](Value-Curves)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/Fill.json, src-core/effects/FillEffect.cpp); originally generated from effectmetadata -->
