# SingleStrand Effect

[Built-in Effects](Built-in-Effects) › **SingleStrand**

![Effect-SingleStrand settings](images/effect-singlestrand.png)


Shown as **Single Strand** in the effect list. Draws one of three patterns along a strand, chosen by the tab that is showing: a moving chase (**Chase**), a banded skip pattern (**Skips**), or a WS2812FX-style animation (**FX**).

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Colors | dropdown | Rainbow, Palette | Color source for the chase (default Palette) |
| Number Chases | slider | 1-20 | Number of simultaneous chase segments running across the strand; they may overlap if the Chase Size is more than can fit |
| Chase Size | slider | 1-100 | Length of each chase segment as % of the strand; overlaps if segments × size > 100% |
| Cycles | slider | 0.1-50 | Number of full chase traversals over the effect duration (higher = faster) |
| Timing Track | dropdown | (timing tracks in sequence) | When set, Cycles runs between each pair of timing marks instead of over the whole effect; no chase is drawn outside the first/last mark |
| Offset | slider | -500 to 500 | Shifts the chase starting position along the strand (percentage, wraps beyond ±100) |
| Chase Types | dropdown | Left-Right, Right-Left, Bounce from Left, Bounce from Right, Dual Chase, From Middle, To Middle, Bounce to Middle, Bounce from Middle, Static Left-Right, Static Right-Left, Static Dual, Static From Middle, Static To Middle, Static Double-Ended | Direction/movement pattern; Bounce reverses at edges, Dual runs two chases, Middle types expand/contract from center, Static types show without motion |
| Fade | dropdown | None, From Head, From Tail, Head and Tail, Middle | Brightness fade applied to each chase segment |
| Group All Strands | checkbox | true/false | Treats all strands of the model as one continuous strand for the chase |
| Band size | slider | 1-20 | Number of consecutive lit pixels in each colored band of the skip pattern |
| Skip size | slider | 0-20 | Number of unlit pixels between each colored band; 0 = no gaps |
| Starting Position | slider | 1-20 | Pixel offset where the first band begins |
| Number of Advances | slider | 0-100 | Number of times the skip pattern shifts position over the effect duration |
| Direction | dropdown | Left, Right, From Middle, To Middle | Direction the skip pattern is drawn; From Middle and To Middle mirror the pattern about the center of the strand |
| FX | dropdown | (WS2812FX-style animations, e.g. Blink, Breath, Color Wipe, Rainbow, Fire Flicker, and many more) | Animation layered on top of the strand (default Blink) |
| Palette | dropdown | (depends on selected FX) | Color palette mode used by the selected FX animation |
| Intensity | slider | 0-255 | Intensity of the selected FX animation (meaning varies by effect: brightness, size, or density) |
| Speed | slider | 0-255 | Speed of the selected FX animation; higher is faster |

Settings are organized into three tabs in the effect UI: **Chase** (Colors through Group All Strands), **Skips** (Band size through Direction), and **FX** (FX through Speed). The tab that is showing when you apply the effect decides which of the three patterns is rendered.

Number Chases, Chase Size, Cycles, Offset, Intensity and Speed support [value curves](Value-Curves).

When Chase Types is set to any "Static" option, Cycles and Timing Track are disabled since the pattern doesn't move.

With a **Timing Track** selected, the chase runs its Cycles count between each pair of timing marks on that track, restarting at every mark, so the chase lines up with beats or phrases. Nothing is drawn before the first mark or after the last one.

## Tips

Chase works best on single-strand models like arches and rooflines. Use a "Bounce" Chase Type for a ping-pong effect, or a "Static" type for a fixed candy-cane look. Only one tab's pattern renders per effect, so to combine a chase with a skip pattern put them on two layers. Use a Timing Track to make each chase pass land on a beat.

## See Also

- [Built-in Effects](Built-in-Effects)
- [Value Curves](Value-Curves)
- [Timing Tracks](Timing-Tracks)
- [Changing An Effect](Changing-An-Effect)
- [Layer Settings](Layer-Settings)
- [Changing Color Settings](Changing-Color-Settings)
- [Marquee Effect](Effect-Marquee)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/SingleStrand.json, src-core/effects/SingleStrandEffect.cpp); originally generated from effectmetadata -->
