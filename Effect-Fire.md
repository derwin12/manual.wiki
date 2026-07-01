# Fire Effect

![Effect-Fire settings](images/effect-fire.png)


Realistic fire simulation with flames rising from a base location, supporting music-reactive growth.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Height | slider | 1-100 | How tall the flames reach; higher values extend flames further across the buffer |
| Hue Shift | slider | 0-100 | Shifts the fire color palette hue; 0 is red/yellow, higher values shift toward other colors like blue or green |
| Growth Cycles | slider | 0-20 | Number of times the fire height oscillates (grows and shrinks) over the effect duration; 0 means no oscillation |
| Grow with music | checkbox | true/false | When enabled, flame height is driven by audio volume instead of the Height and Growth Cycles settings |
| Location | dropdown | Bottom, Top, Left, Right | Which edge of the buffer the fire originates from |

When Grow with music is enabled, the Height and Growth Cycles sliders are disabled, since flame height is then driven entirely by audio volume.

## Tips

Set Location to Bottom and use a matrix model for classic flames. Enable `Grow with music` for bass-reactive flame height, but note this overrides the Height and Growth Cycles settings while active.

## See Also

- [[Built-in-Effects]]

---
*Last updated: 2026-07-01*
