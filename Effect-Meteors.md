# Meteors Effect

[Built-in Effects](Built-in-Effects) › **Meteors**

![Effect-Meteors settings](images/effect-meteors.png)


Falling or moving meteor trails with configurable length, swirl and music reactivity.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Colors | dropdown | Rainbow, Range, Palette | Color scheme for the meteors: Rainbow uses random hues, Range picks random colors from the palette range, Palette cycles through the palette colors (default Rainbow) |
| Effect | dropdown | Down, Up, Left, Right, Implode, Explode, Icicles, Icicles + bkg | Direction of meteor movement: Down/Up/Left/Right move in a straight line, Implode moves toward the center, Explode moves out from the center, and Icicles create random-length dripping streaks (default Down) |
| Count | slider | 1-100 | Number of new meteors spawned per frame; higher values give a denser shower (default 10) |
| Trail Length | slider | 1-100 | Length of the fading trail behind each meteor; higher values give longer, more gradually fading tails (default 25) |
| Swirl Intensity | slider | 0-20 | Adds a random sideways wobble to each meteor; higher values swirl more (default 0) |
| Speed | slider | 0-50 | How fast meteors travel across the model, in pixels per frame (default 10) |
| Warm up frames | slider | 0-100 | Number of frames simulated before the first visible frame, so meteors are already in flight when the effect starts (default 0) |
| Horizontal Offset | slider | -100 to 100 | Moves the center point horizontally for Implode and Explode; negative moves it left, positive right (default 0) |
| Vertical Offset | slider | -100 to 100 | Moves the center point vertically for Implode and Explode; negative moves it down, positive up (default 0) |
| Adjust count based on music | checkbox | true/false | Scales the meteor count by the current music volume: more meteors in loud passages, fewer in quiet ones (default off) |
| Starfield simulation | checkbox | true/false | For Implode and Explode, meteors fade with their distance from the center for a 3D starfield depth illusion (default off) |

Count, Trail Length, Swirl Intensity, Speed and Horizontal/Vertical Offset support [value curves](Value-Curves).

Horizontal Offset, Vertical Offset and Starfield simulation are only enabled when Effect is set to Implode or Explode, the two modes that have a center point.

## Tips

Meteors renders quickly even on large matrices, with GPU acceleration where available; the Implode and Explode styles in particular render several times faster and use far less memory than in older versions, with the same output.

## See Also

- [Changing An Effect](Changing-An-Effect)
- [Value Curves](Value-Curves)
- [Changing Color Settings](Changing-Color-Settings)
- [Snowstorm effect](Effect-Snowstorm) and [Fireworks effect](Effect-Fireworks)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/Meteors.json, src-core/effects/MeteorsEffect.cpp); originally generated from effectmetadata -->
