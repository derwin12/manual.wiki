# SingleStrand (Chase) Effect

![Effect-SingleStrand settings](images/effect-singlestrand.png)


Moving chase pattern along a single strand, with an optional skip/band pattern and WS2812FX-style animation layer.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Colors | dropdown | Rainbow, Palette | Color source for the chase (default Palette) |
| Number of Chases | slider | 1-20 | Simultaneous chase segments running across the strand |
| Chase Size | slider | 1-100 | Length of each chase segment as % of the strand; overlaps if segments × size > 100% |
| Cycles | slider | 0.1-50 | Number of full chase traversals over the effect duration (higher = faster) |
| Timing Track | dropdown | (timing tracks in sequence) | When set, Cycles runs between each pair of timing marks instead of over the whole effect; no chase is drawn outside the first/last mark |
| Offset | slider | -500 to 500 | Shifts the chase starting position along the strand (percentage, wraps beyond ±100) |
| Chase Types | dropdown | Left-Right, Right-Left, Bounce from Left, Bounce from Right, Dual Chase, From Middle, To Middle, Bounce to Middle, Bounce from Middle, Static Left-Right, Static Right-Left, Static Dual, Static From Middle, Static To Middle, Static Double-Ended | Direction/movement pattern; Bounce reverses at edges, Dual runs two chases, Middle types expand/contract from center, Static types show without motion |
| Fade | dropdown | None, From Head, From Tail, Head and Tail, Middle | Brightness fade applied to each chase segment |
| Group All Strands | checkbox | true/false | Treats all strands of the model as one continuous strand for the chase |
| Band Size | slider | 1-20 | Number of consecutive lit pixels in each colored band of the skip pattern |
| Skip Size | slider | 0-20 | Number of unlit pixels between each colored band; 0 = no gaps |
| Starting Position | slider | 1-20 | Pixel offset where the first band begins |
| Number of Advances | slider | 0-100 | Number of times the skip pattern shifts position over the effect duration |
| Skip Direction | dropdown | Left, Right, From Middle, To Middle | Direction the skip pattern is drawn |
| FX | dropdown | (WS2812FX-style animations, e.g. Blink, Breath, Color Wipe, Rainbow, Fire Flicker, and many more) | Animation layered on top of the strand (default Blink) |
| FX Palette | dropdown | (depends on selected FX) | Color palette mode used by the selected FX animation |
| FX Intensity | slider | 0-255 | Intensity of the selected FX animation (meaning varies by effect — brightness, size, or density) |
| FX Speed | slider | 0-255 | Speed of the selected FX animation |

Settings are organized into three tabs in the effect UI: **Chase** (Colors through Group All Strands), **Skips** (Band Size through Skip Direction), and **FX** (FX through FX Speed).

When Chase Types is set to any "Static" option, Cycles and Timing Track are disabled since the pattern doesn't move.

## Tips

Chase works best on single-strand models like arches and rooflines. Use a "Bounce" Chase Type for a ping-pong effect, or a "Static" type for a fixed candy-cane look. The Skips tab can be combined with the Chase tab to create banded chase patterns.

## See Also

- [[Built-in-Effects]]

---
*Last updated: 2026-07-01*
