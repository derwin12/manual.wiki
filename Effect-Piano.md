# Piano Effect

[Built-in Effects](Built-in-Effects) › **Piano**

![Effect-Piano settings](images/effect-piano.png)


Displays the notes in a timing track as lit keys on a piano keyboard, or as bars.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Type | dropdown | True Piano, Bars | How notes are shown: True Piano draws a keyboard whose keys light up; Bars draws a bar for each active note (default True Piano) |
| Start MIDI Channel [0-127] | spin box | 0-127 | Lowest MIDI note number shown; notes below it are ignored. Middle C is 60 (default 60) |
| End MIDI Channel | spin box | 0-127 | Highest MIDI note number shown; with Start MIDI Channel it sets the note range on the keyboard (default 72) |
| Show Sharps and Flats | checkbox | true/false | Draws the black keys (sharps/flats); when off, only white keys are shown (default on) |
| Fade notes | checkbox | true/false | Notes fade out over their duration instead of staying at full brightness until they end (default off) |
| Track | dropdown | (timing tracks in the sequence) | Timing track holding the notes that drive the display |
| Vertical Scale | slider | 0-100 | Height of the keys or bars as a percentage of the buffer; 100 uses the full height (default 100) |
| Horizontal Offset | slider | 0-100 | Shifts the display left or right within the buffer, to position the keyboard when the note range doesn't fill the width (default 0) |

Vertical Scale supports a [value curve](Value-Curves).

## Tips

Create a notes timing track with [Import Notes](Timing-Tracks#import-notes) (from a MIDI file, Music XML, an Audacity timing file or a polyphonic transcription) and pick it in Track. Check Sequence reports an error if no track is chosen or the track has no notes. Use Start/End MIDI Channel to frame just the note range your model needs, and Vertical Scale/Horizontal Offset to fit the keyboard or bars to your buffer.

## See Also

- [Guitar effect](Effect-Guitar) - the same kind of note track drawn on strings
- [Timing Tracks](Timing-Tracks)
- [Changing An Effect](Changing-An-Effect)
- [Changing Color Settings](Changing-Color-Settings)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/Piano.json, src-core/effects/PianoEffect.cpp); originally generated from effectmetadata -->
