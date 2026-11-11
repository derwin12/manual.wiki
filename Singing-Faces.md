# Singing Faces

[Sequencer Tab](Sequencer-Tab) › **Singing Faces**

## Singing Faces

xLights can make a face sing: it turns the words of a song (or anything spoken) into mouth shapes and plays them on a coro singing face, on a pixel face, or on images shown on a matrix or tree. Everything is done inside xLights; you do not need Papagayo.

The steps are:

1. Define the face on the model (which nodes or images make each mouth shape).
2. Create a lyric timing track: phrases, broken down into words, broken down into phonemes.
3. Add a [Faces effect](Effect-Faces) to the model, driven by that timing track.

### Mouth Shapes (Phonemes)

xLights uses the ten Preston Blair mouth shapes: **AI**, **E**, **etc**, **FV**, **L**, **MBP**, **O**, **rest**, **U** and **WQ**. Each word in a lyric track is broken down into these phonemes, and the face shows the matching mouth for each.

## Face Definition

Face definitions belong to the model. On the [Layout tab](Layout-Tab), select the model and click the **Faces** property (it shows the number of faces, e.g. *Faces (1)*) in the model's properties, or double-click the model in the layout preview. The **Model Definitions** dialog opens on its **Faces** tab.

<!-- SCREENSHOT: images/sequencer/face-definition-dialog.png — the Model Definitions dialog on the Faces tab for a pixel singing-face model, Name drop-down showing a face, type set to Node Ranges, the grid of Face Outline / Mouth - AI ... / Eyes rows with node ranges filled in, and the model preview on the right -->

| Control | What it does |
|---|---|
| **Name:** | The face definition being edited. Empty if the model has none |
| **Add** | Creates a new face definition |
| **...** | **Copy**, **Rename** or **Delete** the current face; **Import From Model** (the model picker has a filter box) or **Import From File**; **Export Faces To Other Model(s)**; **Shift Nodes** and **Reverse Nodes** |
| Type | **Single Nodes**, **Node Ranges** or **Matrix** (see below) |

| Type | Use for |
|---|---|
| **Single Nodes** | Coro faces lit by dumb lights or a few channels, such as 7 or 8 channel LOR faces |
| **Node Ranges** | Coro faces with smart RGB pixels, such as Boscoyo singing faces |
| **Matrix** | Pictures of a face on a pixel matrix, P5/P10 panel or tree |

### Single Nodes

For each row (**Face Outline**, **Mouth - AI** to **Mouth - WQ**, **Eyes - Open**, **Eyes - Closed**) choose the nodes (channels) to turn on. Hold **Ctrl** to pick more than one.

Tick **Force Custom Colors** to give each row its own color; double-click the **Color** cell to choose it.

### Node Ranges

For each row, type the node numbers to turn on, for example `1-12,24-30`. Double-click the **Nodes** cell or the row name to open a node picker where you can drag over the nodes on the model instead.

As well as the single-node rows, Node Ranges faces have **Face Outline 2**, **Eyes - Open 2** / **3**, **Eyes - Closed 2** / **3** and a second set of mouths (**Mouth - AI 2** and so on).

| Option | What it does |
|---|---|
| **Force Custom Colors** | Lets each row have its own color (double-click the **Color** cell) |
| **Output to Lights** | Lights the selected nodes on your display while you edit |
| **Use States as Outline:** | Uses a state definition from the model as the outline |
| **Outline:** / **Eyes:** / **Mouth:** | Quick preview: pick an outline (**All**, **Outline**, **Outline2**), eyes (for example **Open** or **Closed**) and a mouth shape, and that combination of rows lights on the model preview so you can see the whole face. Leave them blank to preview just the selected row |

Right-click the grid to **Import SubModel** node ranges into a row, or for **Bulk Color Change...**.

### Matrix

For each mouth row, double-click the **Eyes Open** cell and pick the picture for that mouth shape. You can pick different pictures for **Eyes Closed**; otherwise the eyes-open picture is copied across. Click a cell to show its picture on the model preview.

| Option | What it does |
|---|---|
| **Image Placement:** | **Centered** (shown in the middle; larger images are scaled down to fit), **Scaled** (stretched to the matrix in both directions), **Scale Keep Aspect Ratio**, or **Scale Keep Aspect Ratio Crop** |
| **Download Images** | Opens a catalogue of user-submitted face images. Click **Insert Face** to download a set into a **DownloadedFaces** folder in your show folder and fill in the face definition |

> [!WARNING]
> Watch the image resolution against the matrix resolution. High resolution pictures do not scale down well onto small matrices.

> [!CAUTION]
> Pictures are found using the location you picked. If you move them, xLights tries to find them again, which works reliably when they are in your show folder or a folder inside it.

### Faces Stored in the Sequence

Matrix faces can also be defined in the sequence instead of on a model. The **Faces** tab of [Sequence Settings](Sequence-Settings) has the same matrix grid (**Face:**, **Add**, **Delete**, **Rename**, **Import from Model**, **Download Images**, **Image Placement:**). These faces are saved in the `.xsq` with their images embedded, and any matrix, group or submodel in that sequence can use them, so the face does not have to be copied onto every model. When you [import effects](Menus-Import#import-effects), the option **Import matrix face definitions into the sequence (embedded)** (on by default) stores the source models' matrix faces this way.

![The Faces tab of Sequence Settings](images/sequencer/sequence-faces-tab.png)

## Lyric Timing Tracks

Right-click in the timing track area and choose **Add Timing Track**, then pick **Empty** and give it a meaningful name, such as *Lyrics* or *Lead Vocal*. Add one track for each voice (see [Timing Tracks](Timing-Tracks#adding-a-timing-track)).

## Importing Phrases

Select the lyric track (and, for clarity, untick the others). There are several ways to fill it with phrases:

- **Import Lyrics**: right-click the track and choose **Import Lyrics**. Type or paste the lyrics into the **Type or Paste Lyrics** window, one phrase per line. Each line becomes a phrase, spread evenly between **Start Time (sec)** and **End Time (sec)** (or across the whole song if these are left at 0). Everything already on the track is replaced.
- **Search for Lyrics Online...**: finds lyrics on LRCLIB. Synced lyrics come in already timed to the song (see [Online Lyric Search](Timing-Tracks#online-lyric-search)).
- **AI Speech 2 Lyrics**: builds the lyrics from the audio, when a speech-to-text AI service is configured (see [Timing Tracks](Timing-Tracks#adding-a-timing-track)).
- **Tools › Download Sequences/Lyrics** has links to ready-made lyric tracks from the Singing Faces Project (membership required; see [Tools](Menus-Tools#download-sequenceslyrics)).
- **Import Timing Track** with an `.xtiming` file that someone else exported brings in phrases, words and phonemes in one go.

<!-- SCREENSHOT: images/sequencer/import-lyrics-dialog.png — the "Type or Paste Lyrics" dialog with four lines of lyrics pasted, Start Time (sec) and End Time (sec) filled in, and the "Caution: All timings/labels on this track will be replaced." message visible -->

#### Timing Phrases by Hand

Play the song (at normal or reduced speed) and press **t** at the start of each phrase to add marks. Then hold **Shift** and double-click between two marks to open **Edit Label**, and type or paste the words for that phrase. (Whether you need Shift depends on the **Double Click Mode** in [Preferences › Effects Grid](Effects-Grid#double-click-mode).)

### Breakdown Phrases

Right-click the lyric track name and choose **Breakdown Phrases** to split every phrase into words. A word row is added below the phrases. Any existing words and phonemes are deleted, so you are asked to confirm.

To work on part of the song, right-click a phrase and choose **Breakdown Phrase**, or select several phrases and choose **Breakdown Selected Phrases**.

![A lyric track: phrase, word and phoneme rows](images/sequencer/lyric-track-words.png)

### Breakdown Words

Right-click the track name and choose **Breakdown Words** to split every word into phonemes, in a third row. Any existing phonemes are deleted, so you are asked to confirm.

To redo part of the track, right-click a word and choose **Breakdown Word**, or select several words and choose **Breakdown Selected Words**. If **Breakdown Selected Words** is not on the menu, make sure the pointer is not over a single word when you right-click.

> [!NOTE]
> The phoneme dictionaries are loaded the first time you break down words in a session, which can take a few seconds.

Zoom in to see the words and phonemes clearly and drag them to line up with the singing. Words and phonemes are moved separately.

![A lyric track zoomed in so the words and phonemes are readable](images/sequencer/lyric-track-phonemes.png)

To start again, use **Remove Words**, **Remove Phonemes** or **Remove Words and Phonemes** on the track menu.

On the phoneme row, right-click and choose **Add "-shimmer"** to make the selected mouths shimmer, or **Remove "-shimmer"** to stop them.

### Adding the Faces Effect

Drop a **Faces** effect onto your singing face model. In its settings, under **Mouth Movements**, pick **Timing Track** and choose your lyric track. **Face Definition** defaults to the model's face. Set the eyes under **Eyes**: **Auto** blinks every few seconds while the mouth is at rest. See the [Faces effect](Effect-Faces) for every setting.

> [!TIP]
> Check the color on the [Color panel](Changing-Color-Settings) suits the face definition. White is the most common choice for coro faces.

### A Second Voice

Repeat for each extra voice: another model, another lyric track, and a Faces effect on that model using that track.

> [!TIP]
> To have the second face sing along with the first in a chorus, drop a Faces effect on the second face over the chorus and pick the first voice's lyric track.

### Words Missing from the Dictionary

If a word is not in xLights' dictionaries, no phonemes appear under it when you break it down. Add the word with **Tools › User Lyric Dictionary** (see [Tools](Menus-Tools#user-lyric-dictionary)), then right-click the word and choose **Breakdown Word**. For details, and for editing the dictionary file by hand, see [Adding Word to User Dictionary](Adding-Word-to-User-Dictionary).

## Importing Papagayo Files

You can bring in Papagayo (`.pgo`) lip-sync files as timing tracks and keep editing them in xLights.

Right-click a timing track name, choose **Import Timing Track**, and pick the `.pgo` file. You are asked for the number of frames to offset the data by. Long songs used to be split into several Papagayo files; for the first file enter 0, and for each later file enter the number of frames in the earlier ones.

A timing track with phrases, words and phonemes is created for each voice in the file, and can be edited like one made in xLights.

The picture below shows the start of a `.pgo` file. The 4th line holds the total number of frames and the 5th the number of voices, followed by the details of each voice.

![](images/manual/base64a0221d1404e750b6.png)

You can also export a lyric track to `.pgo` with **Export Timing Track** (see [Timing Tracks](Timing-Tracks#exporting-timing-tracks)).

## Importing Singing Faces from LOR S5 or S6

When you import a Light-O-Rama S5/S6 sequence with [Import Effects](Menus-Import#import-effects), each singing face gets a lip-sync timing track built from its mouth shapes (one per voice). Tick these in the mapping dialog's timing track list, and map the face onto a model to get a Faces effect driven by that track. LOR sketch effects (singing face drawings and other sketches) are imported as SVG pictures.

## Generating Lyrics from Old Channel Data

**Tools › Generate Lyrics From Data** reads an older 7 or 8 channel singing face from rendered data (typically a data layer) and creates a phoneme timing track from it. See [Tools](Menus-Tools#generate-lyrics-from-data).

## In This Section

- [Adding Word to User Dictionary](Adding-Word-to-User-Dictionary)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/model/ModelFacesPanel.cpp, src-ui-wx/shared/dialogs/CheckboxSelectDialog.cpp, ModelDefinitionsDialog.cpp, src-ui-wx/sequencer/SequenceFacesPanel.cpp, RowHeading.cpp, EffectsGrid.cpp, LyricsDialog.cpp, LRCLIBSearchDialog.cpp, GenerateLyricsDialog.cpp, src-ui-wx/modelproperties/ModelPropertyAdapter.cpp, src-ui-wx/import_export/ImportEffects.cpp, src-core/render/SequenceFile.cpp, resources/effectmetadata/Faces.json, README.txt); originally from manual chapters/chapter-four-sequencer/singing-faces/README.md -->
