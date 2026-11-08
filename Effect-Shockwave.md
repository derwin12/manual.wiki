# Shockwave Effect

[Built-in Effects](Built-in-Effects) › **Shockwave**

![Effect-Shockwave settings](images/effect-shockwave.png)


Expanding (or repeated) ring of light from a center point, with configurable start/end radius, width, acceleration, and optional timing-track triggering.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Center X | slider | 0-100 | Horizontal center of the shockwave ring as a percentage of the buffer width |
| Center Y | slider | 0-100 | Vertical center of the shockwave ring as a percentage of the buffer height |
| Radius1 | slider | 0-750 | Starting radius of the expanding ring at the beginning of each cycle |
| Radius2 | slider | 0-750 | Ending radius of the expanding ring at the end of each cycle |
| Width1 | slider | 0-255 | Thickness of the ring band at the start of each cycle |
| Width2 | slider | 0-255 | Thickness of the ring band at the end of each cycle |
| Acceleration | slider | -10 to 10 | Adjusts the expansion speed curve; positive values make the ring expand slowly then accelerate, negative values make it start fast then decelerate |
| Cycles | slider | 1-100 | Number of times the shockwave ring expands from Radius1 to Radius2 over the effect duration; in Timing Track mode, this many rings fire per timing mark |
| Blend Edges | checkbox | true/false | When enabled, the ring edges fade out smoothly based on distance from the ring center, creating a soft glow instead of hard edges |
| Scale to Buffer | checkbox | true/false | When enabled, radius and width values are treated as percentages of the buffer size; when disabled, values are in absolute pixels |
| Timing Track | dropdown | (timing tracks in the sequence) | When set, each timing mark triggers a new shockwave ring expansion; Duration controls how long each expansion lasts |
| Filter | text | (free text) | Text filter applied to timing track labels; only timing marks whose labels match this filter text will trigger a shockwave |
| Regex | checkbox | true/false | When enabled, the Filter text is treated as a regular expression pattern instead of a plain text match |
| Duration (ms) | slider | 50-5000 | How long each shockwave ring expansion lasts in milliseconds after a timing mark fires; only active when a Timing Track is selected |

Center X, Center Y, Radius1, Radius2, Width1, and Width2 support [value curves](Value-Curves).

Settings are organized into two tabs in the effect UI: **Position** (Center X through Width2) and **Options** (Acceleration through Duration (ms)).

Filter, Regex, and Duration (ms) are only enabled when a Timing Track is selected. With no timing track, the rings expand **Cycles** times evenly across the whole effect; with a timing track, nothing is drawn until the first matching timing mark, and each matching mark fires **Cycles** rings one after another, each lasting **Duration (ms)**.

## Tips

Use Timing Track with a Filter to trigger rings only on specific beat/labeled marks, giving precise sync to music. Negative Acceleration produces a sharp initial burst that slows as it expands; positive Acceleration produces a slow build that snaps outward. Turn off Scale to Buffer to work in absolute pixel units when precise ring sizing across differently sized models is needed. The [Ripple effect](Effect-Ripple) has the same Timing Track / Filter / Regex / Duration triggering.

## See Also

- [Built-in Effects](Built-in-Effects)
- [Value Curves](Value-Curves)
- [Timing Tracks](Timing-Tracks)
- [Changing An Effect](Changing-An-Effect)
- [Layer Settings](Layer-Settings)
- [Changing Color Settings](Changing-Color-Settings)
- [Ripple Effect](Effect-Ripple)
- [Circles Effect](Effect-Circles)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/Shockwave.json, src-core/effects/ShockwaveEffect.cpp); originally generated from effectmetadata -->
