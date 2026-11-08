# Marquee Effect

[Built-in Effects](Built-in-Effects) › **Marquee**

![Effect-Marquee settings](images/effect-marquee.png)


Classic scrolling marquee light border with configurable band width, skip, thickness and stagger.

Settings are on two tabs: **Settings** (Band Size to Reverse) and **Position** (Scale X to Wrap Y). On the Position tab, X-axis Center and Y-axis Center are shown together as an X/Y center control with their Wrap X / Wrap Y checkboxes.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Band Size | slider | 1-100 | Number of consecutive lit pixels in each color band (default 3) |
| Skip Size | slider | 0-100 | Number of unlit pixels between color bands; 0 places bands back to back (default 0) |
| Thickness | slider | 1-100 | Number of concentric marquee rings drawn inward from the outer edge, each one pixel further in (default 1) |
| Stagger | slider | 0-50 | Offsets the starting position of each ring so inner rings are shifted against outer ones, for a spiral-like look (default 0) |
| Speed | slider | 0-50 | How fast the pattern moves around the perimeter; 0 freezes it (default 3) |
| Start Pos | slider | 0-100 | Initial offset of the pattern along the perimeter (default 0) |
| Reverse | checkbox | true/false | Moves the pattern the opposite way around the perimeter (default off) |
| Scale X | slider | 1-100 | Width of the marquee rectangle as a percentage of the buffer; below 100 shrinks it horizontally (default 100) |
| Scale Y | slider | 1-100 | Height of the marquee rectangle as a percentage of the buffer; below 100 shrinks it vertically (default 100) |
| Offsets In Pixels | checkbox | true/false | X-axis Center and Y-axis Center are read as pixel counts instead of percentages of the buffer size (default off) |
| X-axis Center | slider | -100 to 100 | Horizontal offset of the marquee center, moving the whole rectangle left or right (default 0) |
| Wrap X | checkbox | true/false | Pixels pushed past the left or right edge wrap around to the other side instead of being clipped (default off) |
| Y-axis Center | slider | -100 to 100 | Vertical offset of the marquee center, moving the whole rectangle up or down (default 0) |
| Wrap Y | checkbox | true/false | Pixels pushed past the top or bottom edge wrap around to the other side instead of being clipped (default off) |

All the sliders support [value curves](Value-Curves).

## Tips

Increase Thickness to draw several nested marquee borders at once, and pair it with Stagger for a spiral look. Use Offsets In Pixels when you need to position the marquee by exact pixel counts rather than a percentage of the buffer. Enable Wrap X / Wrap Y if shifting the center should carry pixels around to the opposite edge instead of clipping them.

## See Also

- [Changing An Effect](Changing-An-Effect)
- [Value Curves](Value-Curves)
- [Changing Color Settings](Changing-Color-Settings)
- [Single Strand effect](Effect-SingleStrand) - chases along a string

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/Marquee.json, src-core/effects/MarqueeEffect.cpp); originally generated from effectmetadata -->
