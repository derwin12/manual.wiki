# Liquid Effect

![Effect-Liquid settings](images/effect-liquid.png)


Physics-based particle fluid simulation with configurable barriers, gravity, and up to four particle sources.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Top Barrier | checkbox | true/false | Solid wall at the top edge that prevents particles from escaping upward |
| Bottom Barrier | checkbox | true/false | Solid wall at the bottom edge that prevents particles from falling through (default on) |
| Left Barrier | checkbox | true/false | Solid wall at the left edge that prevents particles from escaping to the left |
| Right Barrier | checkbox | true/false | Solid wall at the right edge that prevents particles from escaping to the right |
| Hold Particle Color | checkbox | true/false | Particles keep the color assigned at creation when enabled (default on) |
| Mix Colors | checkbox | true/false | Particles that touch blend their colors together via the physics engine |
| Type | dropdown | Powder, Elastic, Spring, Tensile, Viscous, Static Pressure, Water, Reactive, Repulsive | Particle physics behavior (default Elastic); e.g. Water flows freely, Elastic bounces, Viscous sticks together, Powder behaves like sand |
| Lifetime | slider | 0-1000 | How long each particle lives, in hundredths of a second (1000 = ~10s); 0 = lives for the whole effect duration |
| Size | slider | 1-10000 | Particle radius in thousandths of a pixel; larger values are blobbier, values above 1000 can slow rendering |
| Warm Up Time | slider | 0-25 | Simulation time before the first visible frame, in seconds, letting particles settle before the effect begins |
| Despeckle Threshold | slider | 0-4 | Max number of neighboring black pixels allowed before a gap is filled with the surrounding average color |
| Gravity | slider | -100 to 100 | Strength of the gravitational force; positive pulls in the Gravity Angle direction, negative pushes the opposite way |
| Gravity Angle | slider | 0-360 | Direction of gravity in degrees: 0 = down, 90 = left, 180 = up, 270 = right |
| Enabled (source 1, "Top" tab) | checkbox | true/false | Enables particle source 1 (default on) |
| X (source 1) | slider | 0-100 | Horizontal position of source 1, as % of buffer width (default 50) |
| Y (source 1) | slider | 0-100 | Vertical position of source 1, as % of buffer height (default 100) |
| Direction (source 1) | slider | 0-360 | Emission angle for source 1 in degrees: 0 = right, 90 = up, 180 = left, 270 = down (default 270) |
| Velocity (source 1) | slider | 0-1000 | Initial speed of particles emitted from source 1 (default 100) |
| Flow (source 1) | slider | 0-1000 | Particles created per frame from source 1; higher = denser stream (default 100) |
| Source Size (source 1) | slider | 0-100 | Width of source 1's emission area, perpendicular to its direction; 0 = point emission |
| Flow Matches Music (source 1) | checkbox | true/false | Scales source 1's flow rate with current music volume |
| Enabled (source 2, "Lef" tab) | checkbox | true/false | Enables particle source 2 (default off) |
| X (source 2) | slider | 0-100 | Horizontal position of source 2, as % of buffer width (default 0) |
| Y (source 2) | slider | 0-100 | Vertical position of source 2, as % of buffer height (default 50) |
| Direction (source 2) | slider | 0-360 | Emission angle for source 2 in degrees (default 0) |
| Velocity (source 2) | slider | 0-1000 | Initial speed of particles emitted from source 2 (default 100) |
| Flow (source 2) | slider | 0-1000 | Particles created per frame from source 2 (default 100) |
| Source Size (source 2) | slider | 0-100 | Width of source 2's emission area, perpendicular to its direction |
| Flow Matches Music (source 2) | checkbox | true/false | Scales source 2's flow rate with current music volume |
| Enabled (source 3, "Bot" tab) | checkbox | true/false | Enables particle source 3 (default off) |
| X (source 3) | slider | 0-100 | Horizontal position of source 3, as % of buffer width (default 50) |
| Y (source 3) | slider | 0-100 | Vertical position of source 3, as % of buffer height (default 0) |
| Direction (source 3) | slider | 0-360 | Emission angle for source 3 in degrees (default 90) |
| Velocity (source 3) | slider | 0-1000 | Initial speed of particles emitted from source 3 (default 100) |
| Flow (source 3) | slider | 0-1000 | Particles created per frame from source 3 (default 100) |
| Source Size (source 3) | slider | 0-100 | Width of source 3's emission area, perpendicular to its direction |
| Flow Matches Music (source 3) | checkbox | true/false | Scales source 3's flow rate with current music volume |
| Enabled (source 4, "Rig" tab) | checkbox | true/false | Enables particle source 4 (default off) |
| X (source 4) | slider | 0-100 | Horizontal position of source 4, as % of buffer width (default 100) |
| Y (source 4) | slider | 0-100 | Vertical position of source 4, as % of buffer height (default 50) |
| Direction (source 4) | slider | 0-360 | Emission angle for source 4 in degrees (default 180) |
| Velocity (source 4) | slider | 0-1000 | Initial speed of particles emitted from source 4 (default 100) |
| Flow (source 4) | slider | 0-1000 | Particles created per frame from source 4 (default 100) |
| Source Size (source 4) | slider | 0-100 | Width of source 4's emission area, perpendicular to its direction |
| Flow Matches Music (source 4) | checkbox | true/false | Scales source 4's flow rate with current music volume |

Lifetime, Gravity, Gravity Angle, and all per-source X/Y/Direction/Velocity/Flow/Source Size sliders support value curves.

Sources 1-4 are organized into four tabs — **Top** (source 1), **Lef** (source 2), **Bot** (source 3), and **Rig** (source 4) — each containing that source's Enabled, X, Y, Direction, Velocity, Flow, Source Size, and Flow Matches Music controls. For each source, X, Y, Direction, Velocity, Flow, Source Size, and Flow Matches Music are only enabled when that source's Enabled checkbox is checked.

## Tips

Set all four barriers on and point Gravity downward (angle 0) for a pooling liquid. Enable multiple sources on different tabs to create competing streams, and use Mix Colors for paint-pour style blending. Larger Size values are more realistic-looking but can slow rendering — keep it modest on large models.

## See Also

- [[Built-in-Effects]]

---
*Last updated: 2026-07-01*
