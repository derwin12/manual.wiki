# Fan Effect

![Effect-Fan settings](images/effect-fan.png)


Rotating fan blades emanating from a configurable center point, with blade/element shaping and speed options.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Center X | slider | 0-100 | Horizontal position of the fan center as a percentage of the buffer width |
| Center Y | slider | 0-100 | Vertical position of the fan center as a percentage of the buffer height |
| Radius1 | slider | 0-2500 | Inner radius of the fan blades; pixels closer to the center than this are not drawn |
| Angle | slider | 0-360 | Starting rotation angle of the fan blades in degrees |
| Radius2 | slider | 0-2500 | Outer radius of the fan blades; pixels farther from the center than this are not drawn |
| Rev's | slider | 0-10 | Total number of revolutions the fan rotates over the duration of the effect |
| # Blades | slider | 1-16 | Number of blades evenly spaced around the fan |
| Width | slider | 5-100 | Angular width of each blade as a percentage of the space between blades; higher values make wider blades with less gap |
| Angle | slider | -360 to 360 | Twist angle applied to each blade based on distance from center, creating curved or spiral blade shapes |
| # Elements | slider | 1-4 | Number of colored sub-elements within each blade; each element uses the next palette color |
| Width | slider | 5-100 | Width of each element as a percentage of the available element space; lower values create gaps between elements |
| Duration | slider | 0-100 | Percentage of the effect time that the blades are fully visible; lower values cause the blades to grow in and shrink out |
| Acceleration | slider | -10 to 10 | Adjusts the rotation speed curve; positive values accelerate toward the end, negative values decelerate |
| Reverse | checkbox | true/false | Reverses the direction of fan rotation |
| Blend Edges | checkbox | true/false | When enabled, blade edges fade smoothly using alpha or brightness instead of having hard edges |
| Scale to Buffer | checkbox | true/false | When enabled, radius values are treated as percentages of the buffer size rather than absolute pixel values |

Settings are organized into three tabs in the effect UI: **Position** (Center X, Center Y, Radius1, Angle, Radius2, Rev's), **Blades** (# Blades, Width, Angle, # Elements, Width), and **Options** (Duration, Acceleration, Reverse, Blend Edges, Scale to Buffer).

All sliders except Reverse, Blend Edges, and Scale to Buffer support value curves and are lockable.

## Tips

Use Radius1/Radius2 to carve out a ring or a solid disc of blades, and Scale to Buffer to decide whether those radii are absolute pixels or percentages of the model size. Blade Angle lets you twist straight blades into a pinwheel or spiral. Combine # Elements with Element Width to get multi-color banded blades instead of a single solid color per blade.

## See Also

- [[Built-in-Effects]]

---
*Last updated: 2026-07-01*
