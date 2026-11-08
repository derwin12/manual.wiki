# New Sequence

[Menus](Menus) › [File](Menus-File) › **New Sequence**

To create a new sequence, click the New Sequence button on the toolbar, choose **File › New Sequence**, or press **Ctrl+N** (**Cmd+N** on macOS). Any open sequence is closed first (you are offered the chance to save it). The new sequence wizard then opens in the **Sequence Settings** dialog, on a **Wizard** tab.

<!-- SCREENSHOT: images/menus/new-sequence-wizard.png — File > New Sequence, first wizard page showing the Musical / Animation / Effect sequence buttons -->

The wizard steps are:

1. **Sequence type**: musical, animation or effect.
2. **Frame timing**: 25 ms (40 fps), 50 ms (20 fps) or custom.
3. **View**: which models to start with, then **Quick Start** or **More Options >>**.
4. *(More Options only)* **Import Data (Optional):** import another sequencer's file as a data layer, or **Skip >>**.
5. *(More Options only)* **Other Optional Tasks:** **Edit Metadata**, **Import Timings**, then **Done >>**.

> [!NOTE]
> If you change your mind, click **Don't Create Sequence** to close the wizard without creating anything.

## Step 1: Sequence Type

### Musical Sequence

A sequence timed to an audio file. Click the musical sequence button and the **Choose Audio file** window opens at your first media folder. The file type filter offers:

| Filter | File types |
|---|---|
| **FPP Audio Files** | \*.mp3, \*.ogg, \*.m4p, \*.mp4, \*.m4a, \*.aac, \*.wav, \*.flac, \*.wma, \*.au, \*.mkv, \*.mov |
| **xLights Audio Files** | \*.mp3, \*.ogg, \*.m4p, \*.mp4, \*.avi, \*.wma, \*.au, \*.wav, \*.m4a, \*.mid, \*.mkv, \*.mov, \*.mpg, \*.asf, \*.flv, \*.mpeg, \*.wmv, \*.flac |
| **xLights Sequence Package (\*.zip;\*.piz;\*.xsqz)** | A packaged sequence: xLights extracts the audio into `ImportedMedia/<package name>` in the show folder and uses it, along with any alternate audio tracks in the package |

If in doubt, use the FPP Audio Files filter.

> [!CAUTION]
> If you play your show from Falcon Player (FPP), stick to formats FPP plays well; `.mp3` and `.ogg` are the safest. Constant bit rate (CBR) audio works best.

The sequence length is taken from the audio file, and the media's tags (song, artist, album) are copied into the sequence's metadata.

### Animation Sequence

A sequence with no audio. No media file is asked for. The length is the default sequence duration (30 seconds unless you have changed it with **Set Default** in [Sequence Settings](Sequence-Settings#info--media)); change it afterwards in **File › Sequence Settings › Info / Media › Sequence Duration**.

### Effect Sequence

An Effect Sequence is a special sequence type for reusable effect overlays that won't interfere with other models on your controllers. Effect sequences are saved as sparse V2 FSEQ files containing only the channel ranges actually used, which makes them well suited to short effects layered on top of other sequences (for example by FPP).

For an effect sequence the wizard finishes as soon as you pick the frame timing: there is no view step, and the sequence starts with an empty Master View for you to add models to.

## Step 2: Frame Timing

| Choice | Meaning |
|---|---|
| **25 ms** | 40 frames per second |
| **50 ms** | 20 frames per second. The most common choice, and the one to pick if you're not sure |
| **Custom** | Enter any frame time in milliseconds |

This sets the smallest division in the sequence. Higher frame rates give smoother effects but larger files and longer renders.

> [!TIP]
> If you always use the same duration or frame timing, open **File › Sequence Settings** on any sequence and click **Set Default** beside **Sequence Duration:** or **Sequence Timing:**. New sequences then start with those values.

## Step 3: Select a View

Choose which models are added to the sequence's Master View:

| Choice | Meaning |
|---|---|
| **All Models** | Every model in the layout |
| **Empty** | No models; add them yourself in the Display Elements window |
| *A saved view* | The models in that view |

The view picked here starts at **Default View for New Sequences** from [Preferences › Sequences](Preferences-Sequences).

Click **Quick Start** to create the sequence and go straight to the Sequencer tab, or **More Options >>** for the optional steps below.

## Step 4: Import Data (Optional)

Import a sequence from another program as a data layer: Light-O-Rama, HLS, xLights/FSEQ, Vixen, Glediator or Lynx. The imported data plays underneath your xLights effects; see [Data Layers](Sequence-Settings#data-layers). Click **Skip >>** to move on without importing.

## Step 5: Other Optional Tasks

| Button | What it does |
|---|---|
| **Edit Metadata** | Opens the **Meta Data** tab so you can fill in author, song, artist and so on |
| **Import Timings** | Opens the **Timings** tab so you can create timing tracks (beats, bars, notes, metronome and others) or import them |
| **Done >>** | Creates the sequence |

## After the Wizard

The new, empty sequence opens on the Sequencer tab. If you added no timing tracks, xLights adds an empty one called **New Timing** so you have somewhere to put timing marks. You can now:

* add models to the sequence in the Display Elements window,
* create or import timing tracks,
* drop effects on the grid, and
* play the sequence.

> [!TIP]
> Save the sequence (Ctrl+S) as soon as you have created it, so it has a name. xLights also autosaves changes every few minutes (3 by default) to a `.xbkp` file: `<sequence name>.xbkp` beside the sequence, or `__.xbkp` in the show folder for a sequence that has never been saved. See [Preferences › Sequences](Preferences-Sequences) and [Backup and Recovery](Backup-and-Recovery#autosave).

## Metronome Timing Track

A metronome timing track has marks at a fixed interval, for example every second. It is especially useful in animation sequences, where there is no music to time against.

In the **Timings** tab (wizard step 5, or later in **File › Sequence Settings**), click **New** and choose **Metronome**. Enter the interval in milliseconds, for example 1000 for every second. It should be a multiple of the frame timing (50 ms at 20 fps); if it isn't, xLights adjusts it and tells you. **Metronome w/ Tags** also labels the marks with a repeating set of tags. Click **Done** and xLights creates the timing track.

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/sequencer/SeqSettingsDialog.cpp, src-ui-wx/import_export/SeqFileUtilities.cpp, src-ui-wx/settings/XLightsConfigAdapter.cpp); originally from manual chapters/chapter-five-menus/file/new-sequence.md -->
