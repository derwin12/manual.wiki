# Pinwheel Effect

![Effect-Pinwheel settings](images/effect-pinwheel.png)


Spinning pinwheel of colored arms radiating from a center point, with twist, thickness, 3D depth, and adjustable center position.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| #Arms | slider | 1-20 | Number of colored arms radiating from the center of the pinwheel. Each arm uses the next color from the palette. |
| Size | slider | 0-400 | Length of each arm as a percentage of the maximum radius. Values above 100 extend the arms beyond the model edges. |
| Twist | slider | -360 to 360 | Degrees of curvature applied along each arm from center to tip. Positive values twist clockwise, negative values twist counter-clockwise, creating spiral arms. |
| Thick | slider | 0-100 | Width of each arm as a percentage of the angular space between arms. At 100, adjacent arms touch with no gap between them. |
| Speed | slider | 0-50 | Rotation speed of the pinwheel. Higher values make the arms spin faster. |
| Offset | slider | 0-360 | Starting angular offset in degrees for the pinwheel arms. Rotates the initial position of the entire pinwheel without affecting the spin animation. |
| Style | dropdown | Old Render Method, New Render Method | Rendering algorithm to use. The new method uses ISPC-accelerated rendering for better performance and fills the entire buffer; the old method draws arms by stepping along radial lines. Existing sequences are migrated to preserve "Old Render Method" so their look doesn't change. |
| Rotation (CCW) | checkbox | true/false | Sets the rotation direction. When checked, the pinwheel spins counter-clockwise; when unchecked, it spins clockwise. |
| 3D | dropdown | None, 3D, 3D Inverted, Sweep | Applies a brightness or alpha gradient across each arm to simulate depth. 3D fades edges, 3D Inverted fades the center, and Sweep applies a directional gradient from one edge to the other. |
| X-axis Center | slider | -100 to 100 | Horizontal position of the pinwheel center as a percentage offset from the model center. |
| Y-axis center | slider | -100 to 100 | Vertical position of the pinwheel center as a percentage offset from the model center. |

X-axis Center and Y-axis center are grouped in the UI as a single XY-center control for positioning the pinwheel's origin point.

## Tips

Use Twist with a high Thick value to create spiral/vortex looks instead of straight blades. Sweep under 3D is useful for simulating a light source from one side; 3D/3D Inverted work well for a glowing-center or glowing-edge look. Leave Style at "New Render Method" for new sequences — "Old Render Method" exists mainly to preserve the appearance of sequences created before the new renderer was added.

## See Also

- [[Built-in-Effects]]

---
*Last updated: 2026-07-01*
