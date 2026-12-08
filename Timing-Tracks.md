# Timing Tracks

[Sequencer Tab](Sequencer-Tab) › **Timing Tracks**

## Timing Tracks

A timing track is a row of timing marks at the top of the sequencer grid. The marks divide the song into beats, bars, phrases, words or any other intervals you like, and give you a grid to drop effects onto. A sequence can have as many timing tracks as you need, each with its own spacing of marks.

Timing tracks belong to the sequence they are created in. A new musical sequence gets a timing track called **New Timing** if no other timing track was created while setting it up.

> [!NOTE]
> Timing marks are only a guide. Once an effect has been dropped it has no link to the marks that were used to place it, so you can switch to a different timing track and get a completely different grid without moving any effects.

![Timing tracks at the top of the grid, including a lyric track with phrase, word and phoneme rows](images/sequencer/timing-tracks-rows.png)

### Active Timing Tracks

Each timing track has a checkbox (the circle to the left of its name). Ticking it makes the track *active*: its marks are drawn down through the effects grid and effects you drop, paste or size snap to them.

- In the **Master View** more than one timing track can be active at the same time, so you can see several sets of marks together.
- Each timing track draws its marks in a different color, so it is easy to tell them apart when several are shown.
- Key bindings can select the first nine timing tracks, or none (see [Shortcuts](Sequencer-Tab-Shortcuts)).

### Timing Track Menu

Right-click the name of a timing track in the row headings to open its menu.

| Item | What it does |
|---|---|
| **Add Timing Track** | Opens the **New Timing** dialog (see [Adding a Timing Track](#adding-a-timing-track)) |
| **Rename Timing Track** | Renames the track. The name must not match another timing track or a model |
| **Delete Timing Track** | Deletes the track after confirmation |
| **Import Timing Track** | Imports timing tracks from a file (see [Importing Timing Tracks](#importing-timing-tracks)) |
| **Export Timing Track** | Saves timing tracks to a file (see [Exporting Timing Tracks](#exporting-timing-tracks)) |
| **Make Timing Track Variable** | Converts a fixed interval track into an editable one. Only enabled on fixed tracks |
| **Hide All Timing Tracks** | Hides every timing track. Only offered in the Master View |
| **Show All Timing Tracks** | Shows hidden timing tracks again. Offered in any view, whenever a track is hidden |
| **Add Timing Tracks to All Views** | Adds the sequence's timing tracks to every view you have defined |
| **Select Timing Marks** | Selects all the marks on the track |
| **Generate Subdivided Timing Tracks** | Creates new tracks from this one with each mark split or combined (see [Subdividing Marks](#subdividing-and-dividing-marks)) |
| **Import Notes** | Creates a note track from a MIDI, Music XML, Audacity or polyphonic transcription file (see [Import Notes](#import-notes)) |
| **AI Speech 2 Lyrics** | Builds a lyric track from the audio using an AI speech-to-text service. Only shown when such a service is configured and the sequence has audio |
| **Import Lyrics** | Type or paste lyrics into the track (see [Singing Faces](Singing-Faces#importing-phrases)) |
| **Create Song Regions from Timing Track** | Turns the marks into [Song Structure Regions](Song-Structure-Regions#creating-regions-from-a-timing-track) |
| **Search for Lyrics Online...** | Finds synced lyrics on LRCLIB and imports them (see [Online Lyric Search](#online-lyric-search)) |
| **Breakdown Phrases** / **Breakdown Words** | Splits phrases into words, or words into phonemes ([Singing Faces](Singing-Faces#breakdown-phrases)) |
| **Remove Words** / **Remove Phonemes** / **Remove Words and Phonemes** | Removes the lower rows of a lyric track |
| **Copy Row** / **Paste Row** | Copies the track's marks and pastes them onto another timing track |
| **Edit Display Elements** | Opens the Display Elements window ([Views](Sequencer-Tab-Views)) |

The lyric items (Breakdown and Remove) only appear on ordinary timing tracks, not on FPP Commands or FPP Effects tracks.

Adding, deleting, renaming and reordering timing tracks, making one variable, importing timing and lyrics, and Breakdown and Remove can all be undone with **Edit › Undo** (see [What Undo Covers](Menus-Edit#what-undo-covers)).

### Adding a Timing Track

Right-click in the timing track area and choose **Add Timing Track**, or use **New** on the **Timings** tab of [Sequence Settings](Sequence-Settings#timings). The **New Timing** dialog asks you to **Select New Timing Interval**:

![The New Timing dialog with its list open](images/sequencer/new-timing-dialog.png)

| Choice | What it creates |
|---|---|
| **Empty** | An empty variable track. You are asked for a name |
| **25ms** / **50ms** / **100ms** | A fixed track with a mark every 25, 50 or 100 ms. 25ms is only offered at 40 fps or faster, 50ms at 20 fps or faster |
| **Metronome** | A fixed track with marks at an interval you enter (in milliseconds, rounded to the sequence frame time). You can name it; the suggested name is e.g. *500ms Metronome* |
| **Metronome w/ Tags** | A metronome track whose marks are labelled. Set **Metronome Timing(ms)**, a **Repeating Tag Count**, optional **Text Labels (eg up,down,left)**, and optionally **Random Timing** (with a **Min Timing (ms)**) and **Random Tags** |
| **FPP Commands** / **FPP Effects** | A track whose marks carry FPP commands or effect starts for the Falcon Player |
| **Audio Onsets** | Detects percussive onsets in the audio and creates a variable track called *Onsets* with back-to-back marks between them |
| **Audio Tempo** | Detects the tempo, shows the BPM and confidence for you to confirm, then creates a track called e.g. *Tempo (120 BPM)* with one mark per beat |
| **Audio Chords** | Detects the key and chord progression, shows the opening chords for you to confirm, then creates a track called e.g. *Chords in G* whose marks are labelled with the chord names |
| **AI Lyrics from Audio** | Builds lyrics from the audio using the configured AI speech-to-text service |
| *Vamp plugin entries* | Timing generated by the Vamp audio-analysis plugins installed on your computer (beats, bars, onsets, segments...) |
| **Download Queen Mary Vamp plugins for audio analysis** | Shown instead of the plugin entries when no Vamp plugins are installed. Opens the download |

The audio entries are only listed when the sequence has audio. Audio Onsets, Tempo and Chords run entirely in xLights; no plugins are needed. If you have selected an alternate audio track in the sequencer, the Vamp plugins analyse that track.

**AI Lyrics from Audio** (and **AI Speech 2 Lyrics** on the track menu) need a service that supports speech to text, set up in [Preferences › Services](Preferences-Services). On macOS this can be Apple Intelligence; it works best on clean voice tracks and announcement-style audio.

> [!TIP]
> On the waveform, right-click and choose **Show onsets** to see the detected onsets as faint amber lines before you create an onset track, and use the **Perceptual (LUFS)** waveform filter on heavily compressed songs (see [Timeline and Waveform](Timeline-and-Waveform)).

New timing tracks are added to the current view (and to the Master View). Use **Add Timing Tracks to All Views** to put them in every view. Imported timing tracks are added to all views.

### Fixed and Variable Timing Tracks

Tracks made from **25ms**, **50ms**, **100ms** and **Metronome** are *fixed*: the marks are generated at a set interval and cannot be moved, split or labelled. To edit one, right-click it and choose **Make Timing Track Variable**. If you try to add a label to a fixed track, xLights offers to convert it for you.

All other tracks are *variable*: every mark can be moved, resized, split, labelled or deleted.

### Creating and Editing Marks

Timing marks behave much like effects: each has a start and an end, and there can be gaps between them.

- **Tap out marks while playing**: with a timing track active, play the sequence and press **t** wherever you want a mark. This works like a tapper.
- **Add a mark over a range**: select a range on the timeline and press **t** to create a mark covering it.
- **Split a mark**: press **s** to split the mark under the play position in two.
- **Move marks**: drag a mark's edge to change its time.
- **Label a mark**: double-click it while holding **Shift** to open **Edit Label** (or plain double-click, depending on the **Double Click Mode** in [Preferences › Effects Grid](Effects-Grid#double-click-mode)). By default a plain double-click plays the interval between the marks.
- **Delete several marks**: drag a selection box over them and press **Delete**.

> [!TIP]
> Timing marks are created just like effects, so a mark can run from 1 to 2 seconds and the next from 3 to 4 seconds with nothing in between. To fill the gap, select the range and press **t**, then drag the edges to meet the neighbouring marks.

Right-clicking a timing mark gives these extra items:

| Item | What it does |
|---|---|
| **Breakdown Phrase** / **Breakdown Selected Phrases** | On the phrase row of a lyric track: splits the phrase(s) into words |
| **Breakdown Word** / **Breakdown Selected Words** | On the word row: splits the word(s) into phonemes |
| **Generate AI Image for Phrase...** | On a labelled mark in the first row (for example a lyric phrase): asks which model row to use, opens the AI **Generate Image** dialog with the label as the prompt, and adds a [Pictures](Effect-Pictures) effect showing the image on that row for the mark's time range. The image is embedded in the sequence. Needs an AI service with **Enable Images** ticked (see [Services](Preferences-Services)) |
| **Divide Timings** | Splits the selected marks into a number of equal parts (2 to 100). Not available on fixed tracks |
| **Auto Label Timings** | On the first row: numbers the selected marks from a **Start Label** to an **End Label**. Tick **Overwrite Existing Labels** to replace labels already there |
| **Add "-shimmer"** / **Remove "-shimmer"** | On the phoneme row: marks phonemes so the Faces effect shimmers them |
| **Duplicate Selection to Timing Track...** | Copies the selected marks onto another timing track. On a lyric track, highlighted phrases, words and phonemes are copied together. Marks that would overlap marks already on the destination track are skipped, and you are told how many. Shown when the sequence has more than one timing track |
| **Lock** / **Unlock**, **Cut** / **Copy** / **Paste** / **Delete** | As for effects |
| **Find...**, **Find Next**, **Find Previous**, **Replace All...** | Searches the labels on the row, and replaces text across them |

### Subdividing and Dividing Marks

There are three ways to break marks into smaller ones:

- **Divide Timings** on a mark's right-click menu splits the selected marks by any number from 2 to 100.
- The **TIMING_DIVIDE_2**, **_3**, **_4**, **_6**, **_8**, **_12** and **_16** key bindings split the selected marks on the active track. They have no key assigned by default; give them keys in **File › Key bindings** (see [Shortcuts](Sequencer-Tab-Shortcuts)).
- **Generate Subdivided Timing Tracks** on the track's menu leaves the original alone and creates a new track for each option you tick: **1/2**, **1/3**, **1/4**, **1/6** and **1/8** split every mark, while **2x**, **4x** and **8x** combine every 2, 4 or 8 marks into one. The new tracks are named after the original, e.g. *Beats - 1/2*.

### Online Lyric Search

Right-click a timing track and choose **Search for Lyrics Online...** to look up lyrics on LRCLIB. The **Search** box is filled in from the song title and artist in the sequence's [meta data](Sequence-Settings#meta-data). Results show **Track**, **Artist**, **Album**, **Duration** and whether they are **Synced**, with a **Preview** of the lyrics.

![Search for Lyrics Online with results for Jingle Bells and a synced result selected, its timed lyrics in the Preview box](images/sequencer/search-lyrics-online.png)

When you click **OK**, everything on the track is replaced. Synced lyrics become one phrase per line at the times in the lyric file; plain lyrics are spread evenly across the song. You can then break the phrases down into words and phonemes for [Singing Faces](Singing-Faces).

### Importing Timing Tracks

Right-click a timing track and choose **Import Timing Track**, or use **Import** on the **Timings** tab of [Sequence Settings](Sequence-Settings#timings). In the **Choose Timing file(s)** window you can pick one or more files of the same type:

| File type | Notes |
|---|---|
| **Timing files (\*.xtiming)** | xLights timing export, including lyric tracks with phrases, words and phonemes |
| **Papagayo files (\*.pgo)** | Papagayo lip-sync files, one track per voice (see [Singing Faces](Singing-Faces#importing-papagayo-files)) |
| **Subrip Subtitle File (\*.srt)** | Subtitles become labelled marks |
| **Text files (\*.txt)** | Audacity label files |
| **Vixen 3 (\*.tim)** | You choose which of the file's timing tracks to import |
| **LOR (\*.lms)** / **LOR (\*.las)** | Timing grids from LOR sequences |
| **LSP (\*.msq)** | Light Show Pro timing |
| **xLights (\*.xsq)** / **Old xLights (\*.xml)** | Timing tracks from another xLights sequence; you choose which ones |
| **Eleven Labs (\*.json)** | ElevenLabs speech timing |

The new track becomes the active timing track.

![The Import Timing Tracks dialog listing the timing tracks of another sequence, with Beats and Bars ticked](images/sequencer/import-timing-select.png)

> [!NOTE]
> If a LOR timing grid does not come in, open the LOR file in an XML editor and check that the `<timingGrids>` section has a `<timingGrid>` entry with the attribute `type="freeform"`.

Timing tracks can also come in with effects. When you use [Import Effects](Menus-Import#import-effects), the mapping dialog lists the source sequence's timing tracks so you can tick the ones you want. LOR S5/S6 files also list a lip-sync timing track for each singing face (one per voice), built from its mouth shapes; see [Singing Faces](Singing-Faces#importing-singing-faces-from-lor-s5-or-s6).

### Exporting Timing Tracks

Right-click a timing track and choose **Export Timing Track**.

- Save as **Timing files (\*.xtiming)** to use the timing in another xLights sequence. A dialog lets you tick several timing tracks to save in one file.
- **Papagayo files (\*.pgo)** is offered when the track has phrases, words and phonemes, so lyric tracks can be used in other sequencers such as LOR.

![The Select Timings dialog after Export Timing Track on Beats, with Beats and Bars ticked](images/sequencer/export-timing-select.png)

## Import Notes

**Import Notes** creates a timing track of musical notes, for example to drive the [Piano](Effect-Piano) effect.

Right-click a timing track and choose **Import Notes**, then set:

| Setting | Meaning |
|---|---|
| **Timing Name** | Name of the track to create (default *Notes*) |
| **Notes Source** | **Audacity Timing File**, **Music XML File**, **MIDI File** or **Polyphonic Transcription** |
| **File** | The file to read. A polyphonic transcription file has three numbers per line: start time and end time in seconds, and the MIDI note number |
| **Track** | For MIDI and Music XML, which track to import, or **All**. MIDI tracks are listed by number |
| **Start Time Adjust (s)** | Shifts the notes earlier or later |
| **Speed Adjust %** | Stretches or squeezes the notes in time |

![The Import Notes dialog with Notes Source MIDI File, a .mid file chosen and the Track list showing All, 2 and 3](images/sequencer/import-notes-dialog.png)

Click **Ok** to create the track. You can edit its marks like any other timing track, then pick it as the notes source in the Piano effect.

## Effects Driven by Timing Tracks

Several effects and tools read timing tracks directly:

- **Faces** uses a lyric track's phonemes to move the mouth ([Faces effect](Effect-Faces)).
- **Shockwave** and **Ripple** can start a new cycle at each mark, using their **Timing Track**, **Filter** and **Regex** settings ([Shockwave](Effect-Shockwave), [Ripple](Effect-Ripple)).
- **Single Strand** chases can run a set number of cycles per timing mark ([Single Strand](Effect-SingleStrand)).
- Value curves of type **Timing Track Toggle**, **Timing Track Fade Fixed** and **Timing Track Fade Proportional** react to marks ([Value Curves](Value-Curves)).
- **Tools › Generate Moving Head Effects** adds sparse white moving head effects (sweeps on section changes, chorus ping-pong, an outro, and dark move-into-position time) from a **Bars timing track** and an optional **Sections timing track**, such as those made by the Vamp bar and segmenter plugins ([Moving Head effect](Effect-MovingHead)).
- **Fill Region from Timing Marks** copies an effect onto each mark of the active track inside a [Song Structure Region](Song-Structure-Regions#filling-a-region-from-timing-marks).

> [!TIP]
> Scripts and AI assistants can read and write timing tracks and lyrics, and save a music analysis (beats, onsets, highlights) as a timing track, through [Automation](Automation).

<!-- maintained-in-wiki: updated for xLights 2026.22 from source (src-ui-wx/sequencer/EffectsGrid.cpp, src-ui-wx/sequencer/RowHeading.cpp, src-core/render/SequenceElementCommands.h, NewTimingDialog.cpp, MetronomeLabelDialog.cpp, NoteImportDialog.cpp, LRCLIBSearchDialog.cpp, AutoLabelDialog.cpp, EffectsGrid.cpp, MainSequencer.cpp, tabSequencer.cpp, MovingHeadSongDialog.cpp, app-shell/KeyBindings.cpp, import_export/SeqFileUtilities.cpp, README.txt); originally from manual chapters/chapter-four-sequencer/timing-tracks.md -->
