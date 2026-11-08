# Shape Effect

[Built-in Effects](Built-in-Effects) › **Shape**

![Effect-Shape settings](images/effect-shape.png)


Spawns geometric shapes, holiday objects, emoji, or an SVG image that grow, shrink, move, and fade across the model, optionally triggered by music or a timing track.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Object to Draw | dropdown | Circle, Ellipse, Triangle, Square, Pentagon, Hexagon, Octagon, Star, Heart, Tree, Snowflake, Candy Cane, Random, Crucifix, Present, Emoji, SVG | The geometric shape, holiday object, emoji, or SVG to draw (default Circle). Random selects a different shape for each new instance. |
| Character | custom (font) | — | Font used for rendering emoji characters when Object to Draw is set to Emoji. |
| Character Code | custom (int) | 32-917631 | Unicode code point of the emoji or character to display when Object to Draw is set to Emoji (default 127876). |
| Skin Tone | custom (choice) | Default, Light, Medium Light, Medium, Medium Dark, Dark | Skin tone modifier applied to emoji characters that support it. Only affects emoji rendering. |
| SVG File | custom (file, *.svg) | — | Path to an SVG file to use as the shape when Object to Draw is set to SVG. |
| Thickness | slider | 1-100 | Line thickness used to draw the outline of each shape. Higher values produce bolder outlines. |
| Count | slider | 1-100 | Number of shape instances spawned simultaneously on the model (default 5). |
| Start Size | slider | 0-100 | Initial size of each shape when it first appears. The shape then grows or shrinks according to Growth over its lifetime. |
| Random initial shape sizes | checkbox | true/false | When enabled (default true), each shape starts at a random size and age rather than all beginning at the same start size, creating a more organic initial appearance. |
| Growth | slider | -100 to 100 | Rate at which each shape changes size over its lifetime. Positive values grow shapes larger, negative values shrink them (default 10). |
| Points | slider | 2-9 | Number of points on star shapes (default 5). For Ellipse it sets the height as tenths of the width (5 = half as tall as wide). Only enabled for Star and Ellipse. |
| Rotation | slider | 0-360 | Rotation angle in degrees applied to each shape. Use a value curve to animate spinning over time. |
| X Center | slider | 0-100 | Horizontal spawn position for shapes as a percentage of model width, when Random Location is disabled (default 50). |
| Y Center | slider | 0-100 | Vertical spawn position for shapes as a percentage of model height, when Random Location is disabled (default 50). |
| Velocity | slider | 0-20 | Speed at which each shape moves across the model in the specified direction. Zero keeps shapes stationary. |
| Direction | slider | 0-359 | Angle in degrees that shapes travel when velocity is non-zero. 0 is right, 90 is up, 180 is left, 270 is down (default 90). |
| Lifetime | slider | 1-100 | How long each shape lives as a percentage of the total effect duration. After this time the shape is removed and a new one may be spawned (default 5). |
| Random Location | checkbox | true/false | When enabled (default true), each shape spawns at a random position on the model instead of at the X/Y Center position. |
| Random movement | checkbox | true/false | When enabled, each shape gets a random velocity and direction instead of using the Velocity and Direction settings (default false). |
| Fade Away | checkbox | true/false | When enabled (default true), shapes gradually become transparent as they age, fading out over their lifetime. |
| Hold Color | checkbox | true/false | When enabled (default true), each shape keeps the color it was assigned at creation. When disabled, shapes follow the current palette color as it changes. |
| Fire with music | checkbox | true/false | When enabled, new shapes are spawned in response to audio peaks in the music rather than at regular intervals (default false). |
| Trigger level | slider | 0-100 | Audio volume threshold for triggering new shapes when Fire with music is enabled. Lower values trigger on quieter sounds (default 50). |
| Fire with timing track | checkbox | true/false | When enabled, new shapes are spawned at each timing mark in the selected timing track instead of at regular intervals (default false). |
| Timing Track | dropdown | (populated from the timing tracks in the sequence) | Selects which timing track to use for triggering new shapes when Fire with timing track is enabled. |
| Filter Label | text | — | Only timing marks whose label matches this text will trigger new shapes. Leave empty to match all marks. |
| Reg | checkbox | true/false | When enabled, Filter Label is treated as a regular expression for matching timing mark labels instead of a plain text match (default false). |

Settings are organized into four tabs in the effect UI: **Shape** (Object to Draw through SVG File), **Size** (Thickness through Rotation), **Motion** (X Center through Hold Color), and **Triggers** (Fire with music through Reg).

Visibility rules:
- **Points** is only enabled when Object to Draw is Star or Ellipse.
- **Thickness** is disabled when Object to Draw is Snowflake or Emoji.
- **Rotation** is disabled when Object to Draw is Emoji, Candy Cane, SVG, Random, or Circle.
- **Hold Color** is disabled when Object to Draw is SVG.
- **Direction** and **Velocity** are disabled when Random movement is enabled.
- **X Center** and **Y Center** are disabled when Random Location is enabled.
- **Trigger level** is only enabled when Fire with music is enabled.
- **Timing Track**, **Filter Label**, and **Reg** are only enabled when Fire with timing track is enabled.

## Tips

Use Random Location with Fade Away and Hold Color for a classic "floating shapes" background look. Enable Fire with music or Fire with timing track to synchronize new shapes to the beat instead of a steady spawn rate. Random for Object to Draw is a good way to add variety when layering multiple Shape effects.

Emoji are drawn with the font chosen in **Character**. On Windows, Shape and Text effects render through DirectWrite, so if that font is not installed on the machine the substitute font Windows picks may differ from older xLights versions. Starfield, moving-shape and simple-shape effects in LOR S5/S6 sequences are imported as Shape effects.

## See Also

- [Built-in Effects](Built-in-Effects)
- [Value Curves](Value-Curves)
- [Timing Tracks](Timing-Tracks)
- [Changing An Effect](Changing-An-Effect)
- [Layer Settings](Layer-Settings)
- [Changing Color Settings](Changing-Color-Settings)
- [VU Meter Effect](Effect-VUMeter) (Level Shape type)
- [Text Effect](Effect-Text)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/Shape.json, src-core/effects/ShapeEffect.cpp); originally generated from effectmetadata -->
