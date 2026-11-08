# Fan Effect

[Built-in Effects](Built-in-Effects) › **Fan**

![Effect-Fan settings](images/effect-fan.png)


Rotating fan blades emanating from a configurable center point, with blade/element shaping and speed options.

## Parameters

Settings are organized into three tabs in the effect panel: **Position** (Center X, Center Y, Radius1, Angle, Radius2, Rev's), **Blades** (# Blades, Width, Angle, # Elements, Width), and **Options** (Duration, Acceleration, Reverse, Blend Edges, Scale to Buffer).

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Center X | slider | 0-100 | *Position tab.* Horizontal position of the fan center as a percentage of the buffer width (default 50) |
| Center Y | slider | 0-100 | *Position tab.* Vertical position of the fan center as a percentage of the buffer height (default 50) |
| Radius1 | slider | 0-2500 | *Position tab.* Inner radius of the fan blades; pixels closer to the center are not drawn (default 1) |
| Angle | slider | 0-360 | *Position tab.* Starting rotation angle of the fan blades in degrees (default 0) |
| Radius2 | slider | 0-2500 | *Position tab.* Outer radius of the fan blades; pixels farther from the center are not drawn (default 50) |
| Rev's | slider | 0.0-10.0 | *Position tab.* Total number of revolutions the fan rotates over the effect duration (default 2.0) |
| # Blades | slider | 1-16 | *Blades tab.* Number of blades evenly spaced around the fan (default 3) |
| Width | slider | 5-100 | *Blades tab.* Angular width of each blade as a percentage of the space between blades; higher values give wider blades with less gap (default 50) |
| Angle | slider | -360 to 360 | *Blades tab.* Twist applied to each blade based on distance from center, creating curved or spiral blades (default 90) |
| # Elements | slider | 1-4 | *Blades tab.* Number of colored sub-elements within each blade; each element uses the next palette color (default 1) |
| Width | slider | 5-100 | *Blades tab.* Width of each element as a percentage of the available element space; lower values create gaps between elements (default 100) |
| Duration | slider | 0-100 | *Options tab.* Percentage of the effect time that the blades are fully visible; lower values make the blades grow in and shrink out (default 80) |
| Acceleration | slider | -10 to 10 | *Options tab.* Adjusts the rotation speed curve; positive values accelerate toward the end, negative values decelerate (default 0) |
| Reverse | checkbox | on/off | *Options tab.* Reverses the direction of fan rotation (default off) |
| Blend Edges | checkbox | on/off | *Options tab.* Fades blade edges smoothly using alpha or brightness instead of hard edges (default on) |
| Scale to Buffer | checkbox | on/off | *Options tab.* Treats radius values as percentages of the buffer size rather than absolute pixels (default on) |

Every slider supports a [value curve](Value-Curves).

## Tips

Use Radius1/Radius2 to carve out a ring or a solid disc of blades, and Scale to Buffer to decide whether those radii are absolute pixels or percentages of the model size. The Blades-tab Angle lets you twist straight blades into a pinwheel or spiral. Combine # Elements with the element Width to get multi-color banded blades instead of a single solid color per blade.

## See Also

- [Built-in Effects](Built-in-Effects)
- [Galaxy Effect](Effect-Galaxy)
- [Pinwheel Effect](Effect-Pinwheel)
- [Value Curves](Value-Curves)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/Fan.json, src-core/effects/FanEffect.cpp); originally generated from effectmetadata -->
