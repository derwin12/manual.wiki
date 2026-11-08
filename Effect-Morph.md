# Morph Effect

[Built-in Effects](Built-in-Effects) › **Morph**

![Effect-Morph settings](images/effect-morph.png)


Animates a moving stroke from a start line to an end line, which suits sweeping arches and lines.

Settings are on three tabs: **Start** (the start line, its head length, Link Points and Quick Set), **End** (the end line, its head length and Link Points) and **Options** (timing, repeats and the Swap Start and End button). All coordinates are percentages of the buffer, 0-100.

## Parameters

### Start tab

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| X1a | slider | 0-100 | X coordinate of the first end of the start line (default 0) |
| Y1a | slider | 0-100 | Y coordinate of the first end of the start line (default 0) |
| X1b | slider | 0-100 | X coordinate of the second end of the start line; with X1a/Y1a it sets the width and angle of the start line (default 100) |
| Y1b | slider | 0-100 | Y coordinate of the second end of the start line (default 0) |
| Head Length | slider | 0-100 | Length of the colored head at the start of the morph; it blends toward the End tab's Head Length as the morph progresses (default 1) |
| Link Points | checkbox | true/false | Locks X1b/Y1b to X1a/Y1a so the morph starts from a single point instead of a line; X1b and Y1b are disabled while it is on (default off) |
| Quick Set | custom | Full Sweep Up/Down/Right/Left, Single Sweep Up/Down/Right/Left | Presets that write all eight start and end coordinates at once; after the preset is applied the list goes back to its "Morph Quickset Options" placeholder |

### End tab

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| X2a | slider | 0-100 | X coordinate of the first end of the end line (default 0) |
| Y2a | slider | 0-100 | Y coordinate of the first end of the end line (default 100) |
| X2b | slider | 0-100 | X coordinate of the second end of the end line; with X2a/Y2a it sets the width and angle of the end line (default 100) |
| Y2b | slider | 0-100 | Y coordinate of the second end of the end line (default 100) |
| Head Length | slider | 0-100 | Length of the colored head at the end of the morph; the head length changes from the Start value to this value (default 1) |
| Link Points | checkbox | true/false | Locks X2b/Y2b to X2a/Y2a so the morph ends at a single point; X2b and Y2b are disabled while it is on (default off) |

### Options tab

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Head Duration | slider | 0-100 | Percentage of the effect duration during which the head is visible and moving; the rest of the time shows only the fading tail (default 20) |
| Acceleration | slider | -10 to 10 | Accelerates or decelerates the movement: positive speeds up toward the end, negative slows down (default 0) |
| Repeat Count | slider | 0-250 | Number of parallel copies of the morph drawn alongside the original (default 0) |
| Repeat Skip | slider | 1-100 | Pixel spacing between repeated copies (default 1) |
| Stagger | slider | -100 to 100 | Time offset between repeated copies so they start one after another, giving a wave or cascade; negative values reverse the order (default 0) |
| Show Head at Start | checkbox | true/false | The full head is visible at the start position from the first frame, instead of growing in from nothing (default off) |
| Auto Repeat | checkbox | true/false | Works out the repeat count needed to fill the whole model from the morph size and Repeat Skip (default off) |

The Options tab also has a **Swap Start and End** button, which exchanges the start and end coordinates (and any active value curves) so the morph plays in reverse.

All the sliders support [value curves](Value-Curves).

On iPad, a touch editor above the tabs shows the start line (blue) and end line (orange) on a 100 × 100 grid; drag the four labelled endpoints to move them. Desktop uses the sliders instead.

## Tips

Set X1a = X1b and X2a = X2b to create a vertical sweeping line. Use Link Points to morph from or to a single point rather than a line. Stagger combined with Repeat Count creates a comet-like trail of repeats.

When a Light-O-Rama S5/S6 sequence is imported, LOR **Single Block** effects become Morph effects (see [Importing a LOR Sequence](Menus-Import#importing-a-lor-sequence)).

## See Also

- [Changing An Effect](Changing-An-Effect)
- [Value Curves](Value-Curves)
- [Changing Color Settings](Changing-Color-Settings)
- [Bars effect](Effect-Bars) and [Single Strand effect](Effect-SingleStrand)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/Morph.json, src-core/effects/MorphEffect.cpp, src-ui-wx/effectpanels/MorphPanel.cpp); originally generated from effectmetadata -->
