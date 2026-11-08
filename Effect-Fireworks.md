# Fireworks Effect

[Built-in Effects](Built-in-Effects) › **Fireworks**

![Effect-Fireworks settings](images/effect-fireworks.png)


Bursting particle explosions with gravity, fade, and music- or timing-track-reactive triggering.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Number of Explosions | slider | 1-50 | Total explosions randomly distributed across the effect duration; disabled when using music or timing track triggers (default 16) |
| Particles in Explosion | slider | 1-100 | Number of particles created in each explosion; more particles create denser bursts (default 50) |
| Velocity of Particles | slider | 1-10 | Maximum speed of particles flying outward from the explosion center; higher values create larger bursts (default 2) |
| X Velocity | slider | -100 to 100 | Horizontal drift applied to all particles; positive pushes right, negative pushes left (default 0) |
| Y Velocity | slider | -100 to 100 | Vertical drift applied to all particles; positive pushes up, negative pushes down (default 0) |
| X Location | slider | -1 to 100 | Fixed horizontal explosion position as a percentage of buffer width; -1 = random placement (default -1) |
| Y Location | slider | -1 to 100 | Fixed vertical explosion position as a percentage of buffer height; -1 = random placement (default -1) |
| Hold color | checkbox | on/off | Each particle keeps its initial color as it fades; when off, particles cycle through the palette as they age (default on) |
| Gravity | checkbox | on/off | Particles arc downward over time; when off, they fly in straight lines (default on) |
| Particle Fade | slider | 1-100 | How long particles remain visible before fading out; higher values last longer (default 50) |
| Fire with music | checkbox | on/off | Explosions are triggered by audio volume peaks instead of being evenly distributed (default off) |
| Trigger level | slider | 0-100 | Audio volume threshold for triggering explosions when Fire with music is on; lower values trigger more easily (default 50) |
| Fire with timing track | checkbox | on/off | Explosions are triggered at the start and end marks of a selected timing track (default off) |
| Timing Track | choice | (timing tracks in the sequence) | The timing track whose marks trigger explosions when Fire with timing track is on |

Particles in Explosion, Velocity of Particles, X Velocity, Y Velocity, X Location, Y Location, and Particle Fade support [value curves](Value-Curves).

- Trigger level is only enabled when Fire with music is checked.
- Timing Track is only enabled when Fire with timing track is checked.
- Number of Explosions is disabled whenever Fire with music or Fire with timing track is checked.

## Tips

Use Fire with timing track to synchronize bursts precisely to sound cues, or Fire with music for a beat-reactive effect without manual timing marks. Turn off Hold color for particles that shift through the palette as they age, and disable Gravity for straight-line particle trails instead of arcing bursts. Fix X/Y Location when you want explosions anchored to a specific point rather than scattered randomly.

## See Also

- [Built-in Effects](Built-in-Effects)
- [Timing Tracks](Timing-Tracks)
- [Shockwave Effect](Effect-Shockwave)
- [Value Curves](Value-Curves)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/Fireworks.json, src-core/effects/FireworksEffect.cpp); originally generated from effectmetadata -->
