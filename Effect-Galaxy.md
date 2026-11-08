# Galaxy Effect

[Built-in Effects](Built-in-Effects) › **Galaxy**

![Effect-Galaxy settings](images/effect-galaxy.png)


Rotating spiral arm sweeping outward (or inward) from a center point, like a galaxy or pinwheel.

## Parameters

Settings are organized into three tabs in the effect panel: **Start** (Center X, Center Y, Radius, Width, Angle), **End** (Radius, Width, Rev's), and **Options** (Head Duration, Acceleration, Reverse, Blend Edges, Inward, Scale To Buffer). "Radius" and "Width" appear on both the Start and End tabs, controlling the inner and outer ends of the spiral arm.

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Center X | slider | 0-100 | *Start tab.* Horizontal position of the galaxy center, as a percentage of buffer width (default 50) |
| Center Y | slider | 0-100 | *Start tab.* Vertical position of the galaxy center, as a percentage of buffer height (default 50) |
| Radius | slider | 0-250 | *Start tab.* Inner radius of the spiral arm at the center (default 1) |
| Width | slider | 0-255 | *Start tab.* Thickness of the spiral arm at the inner starting point (default 5) |
| Angle | slider | 0-360 | *Start tab.* Initial rotation angle of the spiral arm, in degrees (default 0) |
| Radius | slider | 0-250 | *End tab.* Outer radius of the spiral arm at the edge of the galaxy (default 10) |
| Width | slider | 0-255 | *End tab.* Thickness of the spiral arm at the outer ending point (default 5) |
| Rev's | slider | 0.0-10.0 | *End tab.* Number of full revolutions the arm wraps around the center; more revolutions make a tighter spiral (default 4.0) |
| Head Duration | slider | 0-100 | *Options tab.* Percentage of the effect time the leading head of the spiral is visible, controlling how quickly it appears and disappears (default 20) |
| Acceleration | slider | -10 to 10 | *Options tab.* Adjusts the animation speed curve; positive accelerates toward the end, negative decelerates (default 0) |
| Reverse | checkbox | on/off | *Options tab.* Reverses the direction the spiral arm rotates (default off) |
| Blend Edges | checkbox | on/off | *Options tab.* Fades the spiral arm edges smoothly with alpha blending instead of hard edges (default on) |
| Inward | checkbox | on/off | *Options tab.* Draws the spiral from the outside inward instead of from the center outward (default off) |
| Scale To Buffer | checkbox | on/off | *Options tab.* Treats radius and width values as percentages of the buffer size rather than absolute pixels (default on) |

Every slider supports a [value curve](Value-Curves).

## Tips

Use Blend Edges for a smoother, glowing arm, or disable it for a crisper edge. Increasing Rev's tightens the spiral into more of a pinwheel; keeping it low produces a single sweeping arc. Toggle Inward to have the arm collapse toward the center rather than expand outward, and use Reverse to flip the rotation direction.

## See Also

- [Built-in Effects](Built-in-Effects)
- [Fan Effect](Effect-Fan)
- [Spirals Effect](Effect-Spirals)
- [Value Curves](Value-Curves)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/Galaxy.json, src-core/effects/GalaxyEffect.cpp); originally generated from effectmetadata -->
