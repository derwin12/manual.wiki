# Music Effect

[Built-in Effects](Built-in-Effects) › **Music**

![Effect-Music settings](images/effect-music.png)


Draws vertical bars driven by the notes detected in the sequence's audio, one bar per note range across the model width.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Bars | slider | 1-100 | Number of vertical bars spread across the model width, each covering a range of notes from the audio spectrum (default 20) |
| Type | dropdown | Morph, Bounce, Collide, Separate, On | Animation style for each bar: Morph sweeps color upward, Bounce alternates direction per event, Collide moves colors inward from both ends, Separate moves them outward, On fills the whole bar (default Morph) |
| Start Note | slider | 0-127 | Lowest MIDI note number included; notes below it are ignored (default 60) |
| End Note | slider | 0-127 | Highest MIDI note number included; notes above it are ignored (default 80) |
| Sensitivity | slider | 0-100 | Threshold for triggering a music event: lower values react to quieter notes, higher values need louder audio (default 50) |
| Offset | slider | 0-100 | Horizontal pixel offset applied to the whole bar display, shifting it along the model (default 0) |
| Scale Bars | checkbox | true/false | Each bar is stretched to fill its share of the model width instead of being a single pixel wide (default off) |
| Notes Scaling | dropdown | None, Individual Notes, All Notes | How the Sensitivity threshold is scaled: None uses a fixed threshold, Individual Notes scales each bar to its own peak, All Notes scales to the overall peak volume (default None) |
| Color | dropdown | Distinct, Blend, Cycle | How palette colors are used: Distinct gives color bands by position within each bar, Blend smoothly interpolates between palette colors, Cycle moves to the next color for each music event (default Distinct) |
| Fade | checkbox | true/false | Bar colors fade in alpha from bottom to top (default off) |
| Logarithmic X axis | checkbox | true/false | Gives more bars to low notes and fewer to high notes on a logarithmic scale, matching how we hear pitch (default off) |

Offset supports a [value curve](Value-Curves).

## Tips

The effect needs the sequence's audio; Check Sequence reports an error for a Music effect in a sequence with no music. Set Start Note/End Note to bracket the instrument or vocal range you want to show; narrowing the range makes individual notes more distinct. Use Scale Bars on wide matrix models so bars aren't just single pixels. Try Notes Scaling "Individual Notes" if quieter bars are getting lost next to louder ones.

## See Also

- [VU Meter effect](Effect-VUMeter) - many other audio-reactive styles
- [Piano effect](Effect-Piano) - notes from a timing track
- [Changing Color Settings](Changing-Color-Settings)
- [Changing An Effect](Changing-An-Effect)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/MusicEffect.json, src-core/effects/MusicEffect.cpp); originally generated from effectmetadata -->
