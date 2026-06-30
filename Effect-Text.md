# Text Effect

![Effect-Text settings](images/effect-text.png)


Renders animated text on the model with font, scroll, and color-per-word options.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Text Line 1-4 | text | any text | Text to display (up to 4 lines) |
| Font | dropdown | built-in bitmap fonts | Display font |
| Direction | dropdown | None, Left, Right, Up, Down, Bounce Left/Right, Countdown | Scroll direction |
| Speed | slider | 0-100 | Scroll speed |
| X Start | slider | -500 to 500 | Starting X pixel position |
| Y Start | slider | -500 to 500 | Starting Y pixel position |
| X End | slider | -500 to 500 | Ending X pixel position |
| Y End | slider | -500 to 500 | Ending Y pixel position |
| Pixel Offsets | checkbox | true/false | Use pixel units for position |
| Color Per Word | checkbox | true/false | Each word gets a different palette color |

## Tips

Use `Countdown` direction to display a live countdown timer. Combine with large pixel fonts on a matrix.

## See Also

- [[Built-in-Effects]]

---
*Last updated: 2026-06-30*
