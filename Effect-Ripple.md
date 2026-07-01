# Ripple Effect

![Effect-Ripple settings](images/effect-ripple.png)


Expanding (or contracting) rings of a chosen shape drawn outward from a movable center point.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Draw Style | dropdown | Old, Lines Inward, Lines Outward, Lines Both, Lines Inward Ripple, Lines Outward Ripple, Lines Both Ripple, Solid Inward, Solid Outward, Solid Both, Solid Inward Ripple, Solid Outward Ripple, Solid Both Ripple, Highlight Inward, Highlight Outward, Highlight Both, Highlight Inward Ripple, Highlight Outward Ripple, Highlight Both Ripple | Rendering style and direction for the ripple waves. Lines draw outlines only, Solid fills the shapes, and Highlight emphasizes edges. Inward/Outward/Both controls the wave direction, and Ripple variants add repeated wave pulses. Default: Old |
| Object | dropdown | Circle, Square, Triangle, Star, Polygon, Heart, Tree, Candy Cane, Snow Flake, Crucifix, Present, SVG | Shape of the ripple waves expanding from the center. Choose from geometric shapes, holiday objects, or load a custom SVG outline. Default: Circle |
| SVG | file | *.svg | Path to a simple SVG file whose outline is used as the ripple shape when Object is set to SVG |
| Movement | dropdown | Explode, Implode, None | Controls whether ripple waves expand outward (Explode), contract inward (Implode), or remain stationary (None) over the effect duration. Default: Explode |
| Scale | slider | 0-500 | Overall size of the ripple pattern as a percentage. Values above 100 expand the ripples beyond the model boundaries. Default: 100 |
| Outline | slider | 0-10 | Thickness of each ripple line. Higher values draw wider ripple bands; lower values produce thinner outlines. Default: 1.0 |
| Ripples | slider | 1-100 | Number of concentric ripple rings displayed simultaneously. More ripples create a denser wave pattern. Default: 3 |
| Spacing | slider | 0.1-40 | Distance between consecutive ripple rings. Larger values spread the rings farther apart. Default: 1.0 |
| Cycle Cnt | slider | 0-30 | Number of complete ripple animation cycles over the effect duration. Higher values repeat the expand/contract motion more times. Default: 1.0 |
| Points | slider | 3-8 | Number of points for star, polygon, and snowflake shapes. Only applies when one of those shapes is selected. Default: 5 |
| Rotation | slider | -360 to 360 | Rotates the ripple shape by this many degrees. Useful for orienting non-circular shapes like triangles or stars. Default: 0 |
| Twist | slider | -45 to 45 | Applies increasing rotation to each successive ripple ring, creating a spiral twist effect. Positive and negative values twist in opposite directions. Default: 0.0 |
| X Center | slider | -100 to 100 | Horizontal position of the ripple center as a percentage offset from the model center. Default: 0 |
| Y Center | slider | -100 to 100 | Vertical position of the ripple center as a percentage offset from the model center. Default: 0 |
| Velocity | slider | 0-30 | Speed at which the ripple center moves across the model in the specified direction. Zero keeps the center stationary. Default: 0.0 |
| Direction | slider | -360 to 360 | Angle in degrees that the ripple center travels when velocity is non-zero. 0 is right, 90 is up, etc. Default: 0 |
| 3D | checkbox | true/false | When enabled, applies a brightness gradient to the ripple rings to simulate a three-dimensional depth effect. Default: false |

Points and Rotation are only enabled when Object is set to Star, Snow Flake, or Polygon.

When Draw Style is set to anything other than Old, Rotation, Scale, Spacing, Twist, Direction, Velocity, and Outline are enabled (these are disabled for the legacy Old style).

## Tips

Use Movement set to None with a high Ripples/Cycle Cnt to create a static concentric pattern, or Explode/Implode for animated waves. Twist combined with multiple Ripples produces a spiral effect. Set Velocity and Direction together to make the ripple center drift across the model while it animates.

## See Also

- [[Built-in-Effects]]

---
*Last updated: 2026-07-01*
