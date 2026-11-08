# Spirograph Effect

[Built-in Effects](Built-in-Effects) › **Spirograph**

![Effect-Spirograph settings](images/effect-spirograph.png)


Draws an animated spirograph (hypotrochoid/epitrochoid) pattern traced by a point on a circle rolling inside a larger fixed circle.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Speed | slider | 0-50 | Controls how fast the spirograph pattern rotates over time. Higher values make the drawing point orbit more quickly. |
| R - Radius of outer circle | slider | 1-100 | Radius of the fixed outer circle as a percentage of the buffer width. This sets the overall size of the spirograph pattern. |
| r - Radius of inner circle | slider | 1-100 | Radius of the rolling inner circle as a percentage of the buffer width. The ratio of R to r determines the number of lobes in the pattern. Must be less than or equal to R. |
| d - Distance | slider | 1-100 | Distance of the drawing point from the center of the inner circle as a percentage of the buffer width. Controls how far the lobes extend outward. |
| a - Animation | slider | -50 to 50 | Gradually changes the distance parameter (d) over time, causing the spirograph pattern to morph and evolve as it draws. |
| Length | slider | 0-50 | How much of the spirograph curve is drawn each frame, measured in degrees. Higher values draw more of the pattern, creating a longer visible trail. |
| Width | slider | 1-50 | Thickness of the drawn spirograph line in pixels. The line is drawn along the normal to the curve at each point. |

Note: r should be <= R. All seven settings support [value curves](Value-Curves).

## Tips

The ratio of R to r determines the number of lobes in the pattern. Use the Animation (a) parameter to make the pattern morph continuously rather than tracing a single static curve.

## See Also

- [Built-in Effects](Built-in-Effects)
- [Value Curves](Value-Curves)
- [Changing An Effect](Changing-An-Effect)
- [Layer Settings](Layer-Settings)
- [Changing Color Settings](Changing-Color-Settings)
- [Spirals Effect](Effect-Spirals)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/Spirograph.json, src-core/effects/SpirographEffect.cpp); originally generated from effectmetadata -->
