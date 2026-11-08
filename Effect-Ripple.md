# Ripple Effect

[Built-in Effects](Built-in-Effects) › **Ripple**

![Effect-Ripple settings](images/effect-ripple.png)


Expanding (or contracting) rings of a chosen shape drawn from a movable center point, either over the whole effect or restarted by timing marks.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Draw Style | dropdown | Old, Lines Inward, Lines Outward, Lines Both, Lines Inward Ripple, Lines Outward Ripple, Lines Both Ripple, Solid Inward, Solid Outward, Solid Both, Solid Inward Ripple, Solid Outward Ripple, Solid Both Ripple, Highlight Inward, Highlight Outward, Highlight Both, Highlight Inward Ripple, Highlight Outward Ripple, Highlight Both Ripple | Rendering style: Lines draws outlines only, Solid fills the shapes and Highlight emphasizes the edges; Inward/Outward/Both sets the direction, and the Ripple variants add repeated pulses (default Old) |
| Object | dropdown | Circle, Square, Triangle, Star, Polygon, Heart, Tree, Candy Cane, Snow Flake, Crucifix, Present, SVG | Shape of the rings: geometric shapes, holiday objects, or the outline of an SVG file (default Circle) |
| SVG | file picker | .svg file | A simple SVG file whose outline is used as the shape when Object is SVG |
| Movement | dropdown | Explode, Implode, None | Whether the rings expand outward (Explode), contract inward (Implode) or stay still (None) (default Explode) |
| Scale | slider | 0-500 | Overall size of the pattern as a percentage; above 100 the rings extend past the model edges (default 100) |
| Outline | slider | 0.0-10.0 | Thickness of each ring line (default 1.0) |
| Ripples | slider | 1-100 | Number of rings shown at once; more rings give a denser pattern (default 3) |
| Spacing | slider | 0.1-40.0 | Distance between consecutive rings (default 1.0) |
| Cycle Cnt | slider | 0.0-30.0 | Number of complete ripple cycles over the effect, or after each timing mark when a Timing Track is set (default 1.0) |
| Points | slider | 3-8 | Number of points for the Star, Polygon and Snow Flake shapes (default 5) |
| Rotation | slider | -360 to 360 | Rotates the shape by this many degrees, useful for orienting stars and other non-circular shapes (default 0) |
| Twist | slider | -45.0 to 45.0 | Adds increasing rotation to each successive ring for a spiral twist; positive and negative twist opposite ways (default 0.0) |
| X Center | slider | -100 to 100 | Horizontal position of the ripple center, as a percentage offset from the model center (default 0) |
| Y Center | slider | -100 to 100 | Vertical position of the ripple center, as a percentage offset from the model center (default 0) |
| Velocity | slider | 0.0-30.0 | Speed at which the center travels across the model in the Direction; 0 keeps it still (default 0.0) |
| Direction | slider | -360 to 360 | Angle in degrees the center travels when Velocity is above 0: 0 is right, 90 is up (default 0) |
| 3D | checkbox | true/false | Applies a brightness gradient across the rings to suggest depth (default off) |
| Timing Track | dropdown | (timing tracks in the sequence) | When set, each timing mark starts a new ripple cycle; leave blank to run the ripple over the whole effect (default blank) |
| Filter | text | (label text) | Only timing marks whose label matches this text start a ripple; blank accepts every mark |
| Regex | checkbox | true/false | Treats Filter as a regular expression instead of plain text (default off) |
| Duration (ms) | slider | 50-5000 | How long each ripple cycle lasts after a timing mark, in milliseconds (default 1000) |

All sliders except Points and Duration (ms) support [value curves](Value-Curves).

Points is only enabled when Object is Star, Snow Flake or Polygon. Rotation is enabled for those shapes and for every Draw Style other than Old. Scale, Spacing, Twist, Direction, Velocity and Outline are only enabled when Draw Style is not Old. Filter, Regex and Duration (ms) are only enabled when a Timing Track is chosen.

## Tips

Use Movement set to None with a high Ripples/Cycle Cnt to create a static concentric pattern, or Explode/Implode for animated waves. Twist combined with several Ripples produces a spiral. Set Velocity and Direction together to make the ripple center drift across the model while it animates.

To fire a ripple on every beat, pick a beat timing track in Timing Track, the same way as the [Shockwave effect](Effect-Shockwave). Each matching mark inside the effect starts a ripple that runs Cycle Cnt cycles (at least one) of Duration (ms) each; nothing is drawn before the first mark, and the effect bar in the grid shows where the marks fall. Use Filter (and Regex) to react only to marks with certain labels.

Ripple renders much faster than in older versions, with the same output.

## See Also

- [Shockwave effect](Effect-Shockwave)
- [Timing Tracks](Timing-Tracks#effects-driven-by-timing-tracks)
- [Value Curves](Value-Curves)
- [Changing An Effect](Changing-An-Effect)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/Ripple.json, src-core/effects/RippleEffect.cpp); originally generated from effectmetadata -->
