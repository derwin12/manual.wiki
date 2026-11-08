# Liquid Effect

[Built-in Effects](Built-in-Effects) › **Liquid**

![Effect-Liquid settings](images/effect-liquid.png)


Physics-based particle fluid simulation with configurable barriers, gravity, and up to four particle sources.

The general settings sit above a set of four tabs, **Top**, **Lef**, **Bot** and **Rig**, one per particle source (sources 1-4). Each tab holds the same eight controls for its source.

## Parameters

### General

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Top Barrier | checkbox | true/false | Solid wall along the top edge that stops particles escaping upward (default off) |
| Bottom Barrier | checkbox | true/false | Solid wall along the bottom edge that stops particles falling through (default on) |
| Left Barrier | checkbox | true/false | Solid wall along the left edge that stops particles escaping to the left (default off) |
| Right Barrier | checkbox | true/false | Solid wall along the right edge that stops particles escaping to the right (default off) |
| Hold Particle Color | checkbox | true/false | Particles keep the color they were given when created (default on) |
| Mix Colors | checkbox | true/false | Particles that touch blend their colors together over time (default off) |
| Type | dropdown | Powder, Elastic, Spring, Tensile, Viscous, Static Pressure, Water, Reactive, Repulsive | Physics behavior of the particles, e.g. Water flows freely, Elastic bounces, Viscous sticks together, Powder behaves like sand (default Elastic) |
| Lifetime | slider | 0-1000 | How long each particle lives, in hundredths of a second (1000 = about 10 seconds); 0 means particles live for the whole effect (default 1000) |
| Size | slider | 1-10000 | Particle radius in thousandths of a pixel; larger values give bigger, blobbier particles. Values above 1000 can slow rendering a lot (default 500) |
| Warm Up Time | slider | 0.00-25.00 seconds | How long the simulation runs before the first visible frame, so particles have settled when the effect begins. Stored in hundredths of a second (100 = 1 second) and independent of the sequence frame rate (default 0) |
| Despeckle Threshold | slider | 0-4 | Fills isolated black pixels surrounded by particles: the maximum number of black neighbors a gap may have and still be filled with the surrounding average color (default 0) |
| Gravity | slider | -100.0 to 100.0 | Strength of gravity; positive values pull in the Gravity Angle direction, negative values push the opposite way (default 10.0) |
| Gravity Angle | slider | 0-360 | Direction of gravity in degrees: 0 pulls down, 90 left, 180 up, 270 right (default 0) |

### Particle sources (Top, Lef, Bot and Rig tabs)

Each source tab has these controls. Defaults differ per source and are listed as Top / Lef / Bot / Rig.

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Enabled | checkbox | true/false | Turns this particle source on; when off, the source emits nothing and its other controls are disabled (default on / off / off / off) |
| X | slider | 0-100 | Horizontal position of the source as a percentage of the buffer width (default 50 / 0 / 50 / 100) |
| Y | slider | 0-100 | Vertical position of the source as a percentage of the buffer height (default 100 / 50 / 0 / 50) |
| Direction | slider | 0-360 | Angle in degrees at which particles are emitted: 0 right, 90 up, 180 left, 270 down (default 270 / 0 / 90 / 180) |
| Velocity | slider | 0-1000 | Initial speed of the emitted particles; the whole range now gives visible differences, not just the low end (default 100) |
| Flow | slider | 0-1000 | How many particles the source emits per second. Non-linear: 0-500 maps linearly to 0-2,000 particles/sec, 500-1000 rises exponentially to 20,000 particles/sec. Low values emit a particle now and then rather than jumping straight to a steady stream (default 100) |
| Source Size | slider | 0-100 | Width of the emission area, spread across the emission direction; 0 emits from a point, higher values give a wider spray (default 0) |
| Flow Matches Music | checkbox | true/false | Scales this source's flow with the current music volume (default off) |

Lifetime, Gravity, Gravity Angle and every source's X, Y, Direction, Velocity, Flow and Source Size support [value curves](Value-Curves).

## Tips

Turn all four barriers on and point Gravity downward (angle 0) for a pooling liquid. Enable more sources on the other tabs to create competing streams, and use Mix Colors for paint-pour style blending. Larger Size values look more realistic but slow rendering, so keep Size modest on large models.

The effect is frame-rate independent: a sequence copied or imported between frame rates (for example 25 fps and 40 fps) looks the same, because Flow is in particles per second and Warm Up Time is a time rather than a frame count. Sequences made with older versions (which had Warm Up Frames and per-frame Flow) are converted automatically when opened, using each sequence's own frame timing.

Check Sequence warns when Flow Matches Music is on but the sequence has no audio, when Lifetime × total Flow would exceed the 100,000-particle limit, and when Size is above 1000.

## See Also

- [Changing An Effect](Changing-An-Effect)
- [Value Curves](Value-Curves)
- [Changing Color Settings](Changing-Color-Settings)
- [Fire effect](Effect-Fire) and [Snowstorm effect](Effect-Snowstorm)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/Liquid.json, src-core/effects/LiquidEffect.cpp); originally generated from effectmetadata -->
