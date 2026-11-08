# Pinwheel Effect

[Built-in Effects](Built-in-Effects) › **Pinwheel**

![Effect-Pinwheel settings](images/effect-pinwheel.png)


Spinning pinwheel of colored arms radiating from a center point, with twist, thickness, 3D depth and an adjustable center position.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| #Arms | slider | 1-20 | Number of arms radiating from the center; each arm uses the next palette color (default 3) |
| Size | slider | 0-400 | Length of each arm as a percentage of the maximum radius; above 100 the arms extend past the model edges (default 100) |
| Twist | slider | -360 to 360 | Degrees of curvature along each arm from center to tip; positive twists clockwise, negative counter-clockwise, giving spiral arms (default 0) |
| Thick | slider | 0-100 | Width of each arm as a percentage of the space between arms; at 100 adjacent arms touch (default 0) |
| Speed | slider | 0-50 | Rotation speed; higher values spin faster (default 10) |
| Offset | slider | 0-360 | Starting angle of the arms in degrees; rotates the initial position without changing the spin (default 0) |
| Style | dropdown | Old Render Method, New Render Method | Rendering method. New Render Method is faster (SIMD accelerated) and fills the whole buffer; Old Render Method draws the arms by stepping along radial lines (default New Render Method) |
| Rotation | checkbox (labelled CCW) | true/false | Spin direction: checked spins counter-clockwise, unchecked clockwise (default on) |
| 3D | dropdown | None, 3D, 3D Inverted, Sweep | Brightness/alpha gradient across each arm to suggest depth: 3D fades the edges, 3D Inverted fades the center, Sweep fades from one edge to the other (default None) |
| X-axis Center | slider | -100 to 100 | Horizontal position of the pinwheel center, as a percentage offset from the model center (default 0) |
| Y-axis center | slider | -100 to 100 | Vertical position of the pinwheel center, as a percentage offset from the model center (default 0) |

X-axis Center and Y-axis center are shown together as an X/Y center control. Size, Twist, Thick, Speed, Offset, X-axis Center and Y-axis center support [value curves](Value-Curves).

## Tips

Use Twist with a high Thick value to create spiral or vortex looks instead of straight blades. Sweep is useful for simulating a light source from one side; 3D and 3D Inverted work well for a glowing-edge or glowing-center look.

New effects use the New Render Method. Pinwheel effects in sequences saved before xLights 2026.06 that were using the default style are set to Old Render Method when opened, so they keep the look they were designed with; change Style to New Render Method if you want the new look.

## See Also

- [Spirals effect](Effect-Spirals) and [Fan effect](Effect-Fan)
- [Value Curves](Value-Curves)
- [Changing Color Settings](Changing-Color-Settings)
- [Changing An Effect](Changing-An-Effect)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/Pinwheel.json, src-core/effects/PinwheelEffect.cpp); originally generated from effectmetadata -->
