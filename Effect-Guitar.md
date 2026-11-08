# Guitar Effect

[Built-in Effects](Built-in-Effects) › **Guitar**

![Effect-Guitar settings](images/effect-guitar.png)


Visualizes MIDI note data from a timing track as notes played on the strings and frets of a guitar-style neck.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Type | dropdown | Guitar, Bass Guitar, Banjo, Violin | Instrument type, which determines the number of strings and the tuning used to map MIDI notes to fret positions (default Guitar) |
| Track | dropdown | (timing tracks in the sequence) | Timing track containing the MIDI note data that drives the visualization |
| String Appearance | dropdown | On, Wave | How active strings are drawn: On fills a solid band for each string, Wave draws a sine wave simulating a vibrating string (default On) |
| Fret Count | slider | 8-30 | Maximum number of frets on the instrument neck; higher fret notes are drawn shorter across the buffer width (default 19) |
| Base Wavelength | slider | 0.1-10.0 | Base wavelength multiplier for the Wave string appearance; higher values produce longer, smoother waves (default 1.0) |
| Vary Wavelength By String | slider | 0.0-10.0 | How much the wavelength varies between strings; higher values make lower-pitched strings wave more slowly than higher ones (default 0.0) |
| Fade | checkbox | true/false | Notes fade out over their duration by reducing alpha transparency (default off) |
| Collapse | checkbox | true/false | The height of each string's visual shrinks over the note duration, simulating a decaying vibration (default off) |
| Show Strings | checkbox | true/false | Draws a thin line for each string beyond the fret position, showing the unfretted part of the string (default off) |
| Vary Wavelength By Fret | checkbox | true/false | The wavelength varies with fret position, so higher frets produce shorter, tighter waves (default on) |

Base Wavelength, Vary Wavelength By String and Vary Wavelength By Fret are only enabled when String Appearance is set to Wave.

## Tips

Feed the effect a timing track of notes, for example one made with [Import Notes](Timing-Tracks#import-notes) from a MIDI file or a polyphonic transcription, so notes can be mapped to strings and frets. Check Sequence reports an error if the chosen track has no notes. Use the Wave string appearance for a more animated, vibrating-string look, and combine Fade or Collapse to simulate natural note decay.

The waveform's **Stem - Guitar** filter (Windows and Linux) and **Classify Audio...** (macOS) only change what the [waveform](Timeline-and-Waveform#waveform-display-options) shows and plays, which helps when checking note timing by ear; the effect itself is driven only by the timing track.

## See Also

- [Piano effect](Effect-Piano) - the same kind of note track drawn as a keyboard
- [Timing Tracks](Timing-Tracks)
- [Changing An Effect](Changing-An-Effect)
- [Changing Color Settings](Changing-Color-Settings)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/Guitar.json, src-core/effects/GuitarEffect.cpp); originally generated from effectmetadata -->
