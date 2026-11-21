# Sequence Settings

[Menus](Menus) › [File](Menus-File) › **Sequence Settings**

The **Sequence Settings** dialog holds the settings stored in the open sequence. Open it with **File › Sequence Settings** or the Sequence Settings button on the toolbar. It has seven tabs:

| Tab | What it holds |
|---|---|
| [Info / Media](#info--media) | Sequence type, media file, duration, frame timing, model blending |
| [Meta Data](#meta-data) | Author, song details, comments, and the sequences effects were imported from |
| [Timings](#timings) | Create and import timing tracks |
| [Media](#media) | Images, videos, shaders and other files the sequence uses, embedded or external |
| [Faces](#faces) | Matrix face definitions stored in the sequence |
| [Data Layers](#data-layers) | Imported data from other sequencers, and the render mode |
| [Audio Tracks](#audio-tracks) | The main audio and any alternate audio tracks |

The same dialog, with an extra **Wizard** tab, is used by the [new sequence wizard](New-Sequence); the Media, Faces and Audio Tracks tabs only appear when editing an existing sequence.

![Sequence Settings, Info / Media tab](images/menus/sequence-settings-info.png)

## Info / Media

| Setting | Meaning |
|---|---|
| **Filename:**, **XML Version:**, **# Models:** | Read-only details of the sequence file: its name, the xLights version that last saved it and how many models it contains |
| **Sequence Type:** | **Media**, **Animation** or **Effect** (see [New Sequence](New-Sequence)) |
| **Media:** | The audio (or video) file for a Media sequence. Click the button beside it to choose another; you can also pick a sequence package (`.zip`, `.piz`, `.xsqz`) and xLights extracts its audio |
| **Hash:** | A fingerprint of the audio file |
| **Download Sequence and Lyrics** | Look for sequences and lyrics matching this song |
| **Pre:** / **Post:** and **Adjust Milliseconds** | Add silence to (or, with a negative value, trim time from) the start and end of the audio, then click **Adjust Milliseconds** to create an adjusted copy of the audio file (see below) |
| **Sequence Duration:** | Length of the sequence in seconds. For a Media sequence this comes from the audio file and can't be changed. **Set Default** saves it as the duration for new animation and effect sequences |
| **Overwrite Media Tags** | Copy the song, artist and album from the audio file's tags into **Meta Data**, replacing what is there |
| **Sequence Timing:** | The frame time (see below). **Set Default** saves it as the timing for new sequences |
| **Allow Blending Between Models** | Whether effects on model groups blend with effects on the models in them (see below) |

### Sequence Timing

Sequence Timing is the length of each frame, which sets the playback frame rate: frames per second = 1000 ÷ sequence timing in ms. 50 ms is 20 fps; 25 ms is 40 fps. Click the button beside it to change the timing.

### Allow Blending Between Models

When on, an effect on a model group blends with the effects on the individual models in it. When off, models lower in the render order override those higher up.

> [!NOTE]
> After changing the duration, sequence timing or **Allow Blending Between Models**, use **Render All** so the open sequence picks up the change.

### Trimming or Padding the Audio

Use **Pre:** and **Post:** to add silence before or after the song, in milliseconds (for example to give the show a lead-in), or a negative number to cut time off. The fields accept long values, so you can trim whole minutes if needed. When you click **Adjust Milliseconds**, xLights writes a new audio file next to the original, named with the values used (for example `song_2000_0.m4a`; MP3 files are written as `.m4a`), and asks you to choose it as the sequence's media. Existing effects and timing marks are not moved, so adjust the audio before you start sequencing.

## Meta Data

| Setting | Meaning |
|---|---|
| **Author:** | Who made the sequence |
| **Email:** | The author's email. **Send** starts an email to it |
| **Website:** | The author's website. **Open** opens it |
| **Song:**, **Artist:**, **Album:** | The song details. Filled in from the audio file's tags when the sequence is created, or when **Overwrite Media Tags** is ticked |
| **Music URL:** | Where to get the song. **Open** opens it |
| **Comment:** | Any notes |
| **Imported From:** | The sequences effects were imported from, most recent first (see below) |

These details don't change how the sequence plays, but they travel with it. If you share a sequence without its audio, fill in the song, artist and music URL so the recipient can find the right track.

### Imported From

When you import effects with **Import › Import Effects**, xLights can record the source sequence here, so you can reopen it later with **Import › Open Original File** (see [Import](Menus-Import)). You can also manage the list yourself:

| Button | What it does |
|---|---|
| **Add** | Add a sequence to the list |
| **Remove** | Remove the selected entry |
| **Change File** | Point the selected entry at a different file, for example after the original was moved |

## Timings

The **Timings** tab creates or imports timing tracks for the sequence. It is part of the new sequence wizard, and you can come back to it at any time to add more tracks.

### New

Click **New** and choose **Empty**, a fixed interval (**25ms**, **50ms** or **100ms**, whichever suit the sequence timing), **Metronome**, **Metronome w/ Tags**, **FPP Commands**, **FPP Effects**, or one of the audio analysis options (beats, bars, notes and others, provided by Vamp plug-ins). Most options then let you name the track and change the analysis settings. Click **OK** and the track is created; repeat for more tracks.

> [!NOTE]
> The audio analysis options use Vamp plug-ins. If they aren't installed, xLights offers to download the Queen Mary Vamp plug-ins.

### Import

Import timing marks made elsewhere, for example in Audacity, by hand, or in another sequencer. Supported files include text (`.txt`), Light-O-Rama (`.lms`, `.las`), Papagayo (`.pgo`), LSP, and xLights (`.xml`, `.xsq`, `.xtiming`) files. Repeat to import more.

## Media

The **Media** tab lists every image, SVG, shader, video, audio and other file the sequence uses, grouped by type (**Images**, **SVGs**, **Shaders**, **Text Files**, **Other Files**, **Videos**, **Audio**). Each file is either **Embedded** (stored inside the `.xsq`) or **External** (referenced by its path on disk). Embedding makes a sequence self-contained and easier to share. Imports that create many images, such as SuperStar imports, embed them automatically. Media is loaded when the sequence opens and cached for rendering.

![Sequence Settings, Media tab](images/menus/sequence-settings-media.png)

| Button | What it does |
|---|---|
| **Add...** | Add a media file to the sequence |
| **AI Generate...** | Generate an image with an AI service (see [Services](Preferences-Services)) and add it |
| **Rename...** | Rename the selected embedded image and update every effect that uses it |
| **Embed** | Store the selected file inside the sequence |
| **Extract** | Save the selected embedded file to disk and reference it from there instead |
| **Embed All** / **Extract All** | Embed or extract every file at once |
| **Remove** | Remove the selected embedded file from the sequence |
| **Check Media...** | Check the sequence's audio and video files for formats that won't play on upcoming xLights versions, and offer to convert them |

Right-click a file in the list for more:

| Item | What it does |
|---|---|
| **Reload from Disk** | External files: reads the file again after you have changed it on disk |
| **Re-embed from Disk** | Embedded text, SVG, shader or other files: replaces the embedded copy with the current file on disk |
| **Re-select Image...** / **Re-select *type*...** | Shown for a file that can't be found: pick its new location. Every effect that used it is updated |
| **Bulk Find Images...** / **Bulk Find *type*...** | Pick a folder and xLights points all the external files of that type at the files of the same name in it. It works for files that are missing and for files that still work, so you can move a whole set to a new folder (for example a show copied to a new year). If the folder is outside your show and media folders you are asked whether to embed the files, copy them into the sequence's imported media folder, or copy them elsewhere |
| **Bulk Copy External Images...** / **Bulk Copy External *type*...** | Copies the files that are outside your show and media folders into one of them and updates the references |

Each of these media changes is one step that **Edit › Undo** reverses (a file written to disk by **Extract** stays on disk). Changes on the **Faces** tab can be undone too.

### Media Compatibility Warning

After a sequence opens, xLights checks its audio and video files. If any use a format that won't render in upcoming xLights versions, a **Media Compatibility Warning** lists them with the reason, and suggests re-encoding them (for example with Handbrake to H.264/H.265 video or AAC/MP3 audio). For videos it offers **Convert Video Now...** (or **Convert *n* Videos Now...**): each file is converted to a `.mov` next to the original (`*_converted.mov` if the original is already a `.mov`), high-quality sources are kept lossless or near-lossless, and the Video effects in the sequence are switched to the new files. Animated GIFs used in Video effects are not converted; those effects are changed to Pictures effects instead. Tick **Don't show this warning again for xLights *version*** to skip the automatic check until the next release; **Check Media...** always runs it.


## Faces

The **Faces** tab defines matrix (image) faces that are stored in the sequence rather than on a model. Any matrix, group or submodel in the sequence can use them with the Faces effect, so a face doesn't have to be set up on every model. Face images are embedded through the **Media** tab, so the sequence carries everything it needs; Package Sequence, Import Effects and Check Sequence all understand sequence faces.

| Control | What it does |
|---|---|
| **Face:** | The face being edited |
| **Add** / **Delete** / **Rename** | Create, remove or rename a face |
| **Import from Model** | Copy matrix face definitions from models in your layout into the sequence |
| **Download Images** | Download a set of face images |
| **Image Placement:** | **Centered**, **Scaled**, **Scale Keep Aspect Ratio** or **Scale Keep Aspect Ratio Crop** |
| Image grid | One row per mouth shape (**Mouth - AI**, **Mouth - E** and so on), with **Eyes Open** and **Eyes Closed** columns. Click a cell to choose its image |

When you import effects, the **Import matrix face definitions into the sequence** option (on by default) stores imported models' matrix faces here, with their images embedded, instead of adding them to your layout. See [Faces effect](Effect-Faces) and [Singing Faces](Singing-Faces).

## Data Layers

### Render Mode

| Choice | Meaning |
|---|---|
| **Erase** | The default. The sequence data is cleared before every render |
| **Canvas** | The existing data isn't cleared, and rendering draws over it |

> [!NOTE]
> In Canvas mode a deleted effect still shows when played, until something renders over it. Think of a six-foot painting where you paint over four feet: the other two feet of the original are still visible.

### When to Use Data Layers

Data layers bring in sequences from other sequencers (such as Light-O-Rama, LSP, Vixen or HLS) as channel data rather than as individual effects. After importing you can:

* save it (an `.fseq` file is created) and play it from xLights or Falcon Player,
* add xLights effects on other models, and
* override some of the imported models with xLights effects.

You can't edit the imported effects themselves; to get editable effects use **Import › Import Effects** instead. The imported file is converted to an `.iseq` file, which is used when you **Render All**.

> [!NOTE]
> If the original file changes, select its layer and click **Re-Import**; Render All on its own keeps using the `.iseq` converted earlier.

### Import

With a sequence open, click **Import**, choose the file type and the file. When the import finishes, the layer and the number of channels imported are shown, and the data is stored in an `.iseq` file.

By default the **Nutcracker** layer (your xLights effects) is on top and imported layers are below it. Layers render from the bottom up, so xLights effects are drawn last, on top.

> [!TIP]
> The imported data isn't rendered automatically. Click **Render All**, or save the sequence, after importing.

> [!TIP]
> To see the imported data, expand a model's row in the sequencer down to its strands and nodes; data layers work at the node level.

### Delete

Select a layer and click **Delete** to remove it.

### Move Up / Move Down

You can have several data layers, for example two purchased sequences for a mega tree, or an imported layer that should override effects on a whole-house model. **Move Up** and **Move Down** set the order: the highest layer renders last, on top of the others.

### Re-Import

Re-imports the selected layer from its source file, overwriting the earlier import without affecting your xLights effects. Use it when the source sequence has been changed.

## Audio Tracks

The **Audio Tracks** tab lists the sequence's audio. The first row is the main track (the **Media:** file); any further rows are alternate tracks. Alternate tracks can be shown in the waveform and used by audio-driven features such as the VU Meter effect and value curves.

| Button | What it does |
|---|---|
| **Add** | Add one or more audio files as alternate tracks (you can select several at once) |
| **Remove** | Remove the selected alternate track |
| **Change File** | Point the selected alternate track at a different file |
| **Edit Name** | Give the selected track a short name (leave it empty for an automatic name) |

Stems split from the main audio with the waveform's stem separation (drums, bass, vocals and so on) are saved here as alternate tracks, so they survive closing the sequence and don't need to be separated again. See [Audio](Menus-Audio) and [Timeline and Waveform](Timeline-and-Waveform).

When you use a sequence package as the media, any alternate tracks in the package are added here too. Tracks that the sequence refers to but that are missing appear with no file, so you can point them at the right file with **Change File**.

<!-- maintained-in-wiki: updated for xLights 2026.21 from source (src-core/render/SequenceMediaCommands.h, src-ui-wx/import_export/SeqFileUtilities.cpp, src-core/render/SeqMediaMigration.cpp, src-ui-wx/sequencer/SeqSettingsDialog.cpp, src-ui-wx/sequencer/SequenceFacesPanel.cpp, src-ui-wx/media/ManageMediaPanel.cpp); originally from manual chapters/chapter-five-menus/file/sequence-settings.md -->
