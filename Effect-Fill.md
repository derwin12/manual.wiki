# Fill Effect

![Effect-Fill settings](images/effect-fill.png)


Progressively fills the buffer from an edge, with optional banded/striped patterns.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Position | slider | 0-100 | How far the fill extends across the buffer as a percentage; typically animated with a value curve for a filling/emptying motion |
| Band Size | slider | 0-250 | Width of each colored band in pixels; when zero, colors blend smoothly across the fill area |
| Skip Size | slider | 0-250 | Number of blank (black) pixels between each colored band; only applies when Band Size is greater than zero |
| Offset | slider | 0-100 | Shifts the starting position of the fill; interpretation depends on Offset in Pixels |
| Offset in Pixels | checkbox | true/false | When enabled, Offset is in pixels; when disabled, Offset is a percentage of the buffer dimension |
| Change Color based on Time | checkbox | true/false | When enabled, color is determined by effect time position; when disabled, color is based on spatial position within the fill |
| Wrap | checkbox | true/false | When enabled, the fill wraps around to the beginning of the buffer after reaching the end |
| Direction | dropdown | Up, Down, Left, Right | Direction the fill progresses across the buffer |

Position, Band Size, Skip Size, Offset, and Direction all support value curves; Position, Band Size, Skip Size, and Direction are lockable. The JSON metadata declares no conditional show/hide rules for this effect — all settings are always visible.

## Tips

Animate Position with a value curve to create a classic filling or draining motion. Set Band Size above zero and pair it with Skip Size to create striped/banded fills instead of a solid block. Enable Change Color based on Time to have the fill's color shift over the effect's duration rather than by position.

## See Also

- [[Built-in-Effects]]

---
*Last updated: 2026-07-01*
