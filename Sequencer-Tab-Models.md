# Models

[Sequencer Tab](Sequencer-Tab) › **Models**

## Models

Each model or model group in the current [view](Sequencer-Tab-Views) has a row in the sequencer, with its name in the row headings on the left. This page covers what you can do from a model's row heading. For layers, see [Layers](Sequencer-Tab-Layers).

![Row headings with the House Outline group expanded to its models, 21 Garage Left expanded to Strand 1, and the strand expanded to its nodes](images/sequencer/model-row-headings.png)

### Groups, Submodels, Strands and Nodes

Model groups have a symbol after their name so you can tell them from models.

| Action | Result |
|---|---|
| Double-click a group's row heading | Shows or hides the models in the group (same as **Toggle Models**) |
| Double-click a model's row heading | Shows or hides its submodels (and its strands too if any strand has effects) |
| **Shift**+double-click a model's row heading | Shows or hides its submodels and strands (same as **Toggle Strands (Shift+DblClick)**) |
| **Toggle Nodes** on a strand's menu | Shows or hides the individual nodes of the strand |
| Drag a row heading up or down | Moves the row to a new place in the current view |
| Drag the right edge of the row headings | Makes the row headings wider or narrower |

Showing nodes is useful to see exactly how an effect has rendered down to each pixel.

> [!TIP]
> If a model has submodels they are listed above its strands. Drop effects on a submodel row to affect only that part of the model.

> [!TIP]
> Dropping an effect on a model group gives a different result from dropping it on each model in the group: on the group the effect is rendered across the group's whole buffer and then mapped onto the models. Some effects work better at group level than others; see [Model Groups](Model-Groups).

### Row Heading Menu

Right-click a model's row heading to open its menu. The first part acts on the row and its layers:

| Item | What it does |
|---|---|
| **Insert Layer Above** / **Insert Layer Below** / **Insert Multiple Layers Below** | Adds layers (see [Layers](Sequencer-Tab-Layers)) |
| **Delete Layer** / **Delete Multiple Layers** / **Delete Unused Layers** | Removes layers. Shown when the model has more than one layer |
| **Edit Layer Name** | Names the layer |
| **Show All Timing Tracks** | Shows timing tracks that have been hidden. Only shown when one is hidden |
| **Hide Unused Submodels** / **Show All Submodels** | When a model is expanded, hides submodels that have no effects, or shows them all again. The choice is remembered |
| **Toggle Strands (Shift+DblClick)** / **Toggle Models** | Shows or hides strands (models) or the models in a group |
| **Toggle Nodes** | On a strand: shows or hides its nodes |
| **Show All Effects** | Expands every model whose submodels, strands or nodes have effects |
| **Collapse All Models** | Collapses every expanded model |
| **Collapse All Layers** | Collapses the layers of every model and timing track |
| **Convert To Effect** | Turns the row's rendered data (for example from a data layer) into effects |
| **Promote Node Effects** | Replaces matching effects on every node or strand with one effect on the strand or model |
| **Model** › | Actions for the whole model (below) |
| **Row** › | Actions for just this row/layer (below) |
| **Edit Display Elements** | Opens the [Display Elements](Sequencer-Tab-Views) window |

### Model and Row Submenus

| Item | Model › | Row › |
|---|---|---|
| **Enable Render** / **Disable Render** | Turns rendering of the model on or off. A disabled model keeps its effects but outputs nothing | |
| **Enable Render On All Models** | Re-enables every disabled model. Shown when any model is disabled | |
| **Play** | Plays the sequence with the [model preview](Sequencer-Tab-Windows) following this model | |
| **Export** / **Render and Export** | Exports the model's effects (see below) | |
| **Export Selected Model Effects** / **Render and Export Selected Model Effects** | Exports only the time span of the selected effects | |
| **Select Effects** | Selects all the model's effects | Selects the row's effects |
| **Select Effects incl SubModels** | Also selects effects on submodels and strands | |
| **Cut Effects** / **Copy Effects** / **Paste Effects** | Cut, copy or paste every effect on the model | The same, for the row |
| **Copy Effects incl SubModels** | Copies the model's effects including submodels and strands | |
| **Copy Layers/SubModels to Models** | Copies this model's layers and submodel effects onto other models you tick in a **Choose Model(s)** list | |
| **Delete Effects** | Deletes every effect on the model | Deletes the row's effects |
| **Delete SubModel Effects** / **Delete Strand Effects** / **Delete Node Effects** | Deletes effects at that level only | |
| **Create Timing From Effects** | | Creates a timing track with a mark for each effect on the row |
| **Convert Effects to 'Per Model'** | On a group: changes the effects to a Per Model render style | The same, for the row |

On a model group the export items offer only the **xLights/FPP, \*.fseq** format (see below).

### Exporting a Model

Use **Model › Export** or **Model › Render and Export** to send a model's effects to another sequencer, to a video, or to the Falcon Player (FPP).

- **Render and Export** renders the model into a clean buffer, so the file holds *only* the data from the model's own effects.
- **Export** uses the data the model shows in the sequence, which can include output from groups, overlapping models and data layers.

In the **Export Sequence** dialog, under **Select export format:**, choose:

| Format | Use |
|---|---|
| **Lcb, LOR Clipboard \*.lcb** / **Lcb, LOR S5 Clipboard \*.lcb** | Paste into Light-O-Rama |
| **Vir, Vixen Routine file. \*.vir** | Vixen |
| **LSP, Light Show Pro** | Light Show Pro |
| **HLS, Hinkle Lighte Sequencer \*.hlsnc** | HLS |
| **xLights/FPP, \*.fseq** | A sparse `.fseq` holding only the model's (or group's) channels, at their real channel numbers. Exporting the whole sequence also records its audio file. The only format offered for a model group |
| **Compressed Video, \*.mp4**, **High Quality Compressed Video, \*.mp4**, **HD ProRes Video, \*.mov**, **Uncompressed Video, \*.avi** (not on macOS), **ProRes 4444 Video, \*.mov**, **Lossless RGB Video, \*.mov** | A video of the model, for the Video effect or other software |
| **Minleon Network Effects Controller, \*.bin** | Minleon NEC |
| **GIF Image, \*.gif** | An animated GIF of the model |
| **FPP Sub sequence. \*.eseq** / **FPP Compressed Sub sequence. \*.eseq** | An effect sequence for FPP |

Click **Next** and choose where to save the file. Progress is shown in the status bar.

![The Export Sequence dialog from Model > Render and Export, with FPP Sub sequence. *.eseq selected](images/sequencer/export-model-dialog.png)

An `.eseq` file is an FSEQ file holding only the model's channels, starting at channel 1. You set the real start channel when you run the effect on FPP, or in an FPP command or playlist.

> [!TIP]
> Effect sequences can play on FPP at any time, alongside the main sequence, and you can run as many as you like on different parts of your display. This is handy for a continuous background effect such as a "Tune to" sign.

<!-- maintained-in-wiki: updated for xLights 2026.22 from source (src-ui-wx/sequencer/RowHeading.cpp, EffectsGrid.cpp, tabSequencer.cpp, src-ui-wx/import_export/SeqExportDialog.cpp, src-ui-wx/render/RenderUI.cpp, src-core/render/FSEQFileIO.cpp, README.txt); originally from manual chapters/chapter-four-sequencer/models.md -->
