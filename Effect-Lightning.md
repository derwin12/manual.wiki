# Lightning Effect

![Effect-Lightning settings](images/effect-lightning.png)


Zigzag lightning bolts that strike across the display, with optional forking and drift.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Number of Segments | slider | 1-50 | Number of zigzag segments making up the bolt; more segments create a longer, more detailed bolt |
| Width of Bolt | slider | 1-20 | Horizontal deviation of each zigzag segment; higher values spread the bolt wider side-to-side |
| Forked Lightning | checkbox | true/false | When enabled, the bolt splits into a secondary fork partway through, creating a branching appearance |
| Top X Location | slider | -50 to 50 | Horizontal offset of the bolt's starting point relative to center; negative shifts left, positive shifts right |
| Top Y Location | slider | 0-100 | Vertical offset of the bolt's starting point; for "Up" direction this is measured from the bottom, for "Down" it offsets from the top |
| X Movement | slider | -50 to 50 | Drifts the entire bolt horizontally over time; positive moves right, negative moves left |
| Width | slider | 1-7 | Pixel thickness of each bolt segment line |
| Direction | dropdown | Up, Down | Direction the bolt extends: "Up" draws from bottom to top, "Down" draws from top to bottom |

## Tips

Increase Width of Bolt for a wilder, wider zigzag, or keep it low for a straighter strike. Forked Lightning adds a second branch for a more natural look. Use X Movement sparingly to make a bolt appear to drift or crawl across the display over the effect's duration.

## See Also

- [[Built-in-Effects]]

---
*Last updated: 2026-07-01*
