# Lightning Effect

[Built-in Effects](Built-in-Effects) › **Lightning**

![Effect-Lightning settings](images/effect-lightning.png)


Zigzag lightning bolts that strike across the display, with optional forking and drift.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Number of Segments | slider | 1-50 | Number of zigzag segments making up the bolt; more segments create a longer, more detailed bolt (default 10) |
| Width of Bolt | slider | 1-20 | Horizontal deviation of each zigzag segment; higher values spread the bolt wider side to side (default 5) |
| Forked Lightning | checkbox | true/false | The bolt splits into a secondary fork partway through, creating a branching appearance (default off) |
| Top X Location | slider | -50 to 50 | Horizontal offset of the bolt's starting point relative to center; negative shifts left, positive shifts right (default 0) |
| Top Y Location | slider | 0-100 | Vertical offset of the bolt's starting point; for Up it is measured from the bottom, for Down from the top (default 0) |
| X Movement | slider | -50 to 50 | Drifts the whole bolt horizontally over time; positive moves right, negative moves left (default 0) |
| Width | slider | 1-7 | Pixel thickness of each bolt segment line (default 1) |
| Direction | dropdown | Up, Down | Direction the bolt extends: Up draws from bottom to top, Down from top to bottom (default Up) |

Number of Segments, Width of Bolt, Top X Location and Top Y Location support [value curves](Value-Curves).

## Tips

Increase Width of Bolt for a wilder, wider zigzag, or keep it low for a straighter strike. Forked Lightning adds a second branch for a more natural look. Use X Movement sparingly to make a bolt appear to drift or crawl across the display over the effect's duration.

## See Also

- [Changing An Effect](Changing-An-Effect)
- [Value Curves](Value-Curves)
- [Strobe effect](Effect-Strobe)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/Lightning.json, src-core/effects/LightningEffect.cpp); originally generated from effectmetadata -->
