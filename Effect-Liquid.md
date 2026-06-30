# Liquid Effect

![Effect-Liquid settings](images/effect-liquid.png)


Physics-based fluid simulation with configurable gravity, particle sources, and barriers.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Top Barrier | checkbox | true/false | Solid barrier at top edge |
| Bottom Barrier | checkbox | true/false | Solid barrier at bottom edge |
| Left Barrier | checkbox | true/false | Solid barrier at left edge |
| Right Barrier | checkbox | true/false | Solid barrier at right edge |
| Hold Color | checkbox | true/false | Preserve particle color |
| Mix Colors | checkbox | true/false | Blend colors on collision |
| Particle Type | dropdown | Elastic, Viscous | Fluid behavior |
| Lifetime | slider | 0-1000 | Particle lifespan in ms |
| Size | slider | 0-1000 | Particle radius |
| Warm Up Time | slider | 0-1000 | Pre-simulation frames |
| Despeckle | slider | 0-100 | Remove isolated pixels |
| Gravity | slider | -100 to 100 | Gravity strength |
| Gravity Angle | slider | 0-360 | Gravity direction |

## Tips

Set all four barriers ON and Gravity to downward for a pooling liquid. Mix Colors creates paint-pour blending.

## See Also

- [[Built-in-Effects]]

---
*Last updated: 2026-06-30*
