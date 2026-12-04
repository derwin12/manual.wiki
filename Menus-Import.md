# Import

[Menus](Menus) › **Import**

## Import

| Item | What it does |
|---|---|
| **Import Effects** | Imports effects from another sequence into the open sequence, mapping the other sequence's models onto yours |
| **Open Original File ›** | Lists the sequences this sequence's effects were imported from; choose one to import from it again |

Both need an open sequence. **Import Effects** can also be given a key in **File › Key bindings** (`IMPORT_EFFECTS`) or run from the [Command Palette](Command-Palette).

## Import Effects

Import Effects copies effects from another sequence into the open one. Use it to bring purchased vendor sequences into your own layout, to share effects between your own sequences, or to reuse effects from an older sequence.

An import, in any format, can be undone in one step with **Edit › Undo**, including the timing tracks, models, images and faces it added.

It reads these formats:

| Format | Files |
|---|---|
| xLights sequence | `.xsq`, and older `.xml` sequences |
| xLights sequence package | `.xsqz`, `.zip`, `.piz` |
| Light-O-Rama | S4 music `.lms` and animation `.las`, Pixel Editor `.lpe`, S5/S6 `.loredit` |
| SuperStar | `.sup` |
| Vixen | Vixen 2 `.vix`, Vixen 3 `.tim` (limited) |
| HLS | `.hlsIdata` |
| LSP | LSP 2 `.msq` |
| VSA | `.vsa` |

> [!NOTE]
> Sequences last saved with xLights older than 2020 are no longer directly supported. You are warned when you open one; open and save it with a 2025 version of xLights first to migrate it properly.

### Importing an xLights Sequence

This example imports effects from an xLights sequence or package, from another user or from one of your own older sequences.

First, create or open the sequence you want to import *into*, and make sure the models you want to import onto are in the sequencer (add them in Display Elements, or pick a view; you can also add them during the import with **Edit Display Elements...**). If no models or groups are shown on the Sequencer tab, there is nothing to map to.

#### Step 1 - Study the donor sequence (optional)

It helps to watch the donor sequence first. Unzip it into a new folder (inside your show folder is a good place) - the package should contain `xlights_rgbeffects.xml`, the `.xsq` and any images, shaders and so on - and switch your show folder to it. Copy the music in if it's missing. Open the sequence, **Render All**, and watch it in the House Preview to decide which of its models you want to copy onto which of yours.

> [!TIP]
> Note down the names of the donor models you want. Look for the right number of elements: if you have 4 windows but the donor sequence has 8, pick the 4 you like best.

Then switch the show folder back to your own.

#### Step 2 - Map the models

1. Open (or create) your sequence and make sure your models are in the sequencer.
2. Choose **Import › Import Effects** and select the donor `.xsq`, `.xsqz` or `.zip`.
3. The **Map Channels** window opens.

![Map Channels window](images/menus/import-map-channels.png)

The window has your models on the left and the donor's models, groups and submodels (the **sources**) on the right. Model groups are shown in blue.

- Drag a source onto the **Map To** column of the row you want it on. Or highlight the Map To cell and double-click a source, or highlight a source and double-click the Map To cell.
- Sources that are used turn grey, but can still be used again.
- The number beside each source is how many effects it has, which helps you decide what's worth mapping.
- **Auto Map** maps models whose names (or aliases) match. **AI Map** asks an AI service to suggest mappings (when one is set up on **Preferences › Services**; see [Preferences › Services](Preferences-Services)). Check the suggestions before clicking Ok - automatic matches aren't always right.
- The **Timing Tracks** list at the top left chooses which of the donor's timing tracks to import.
- **Save Map** saves the mapping to a file; **Load Map** loads one. You can load more than one mapping file in turn: if a loaded map would overwrite mappings already in place you are asked whether to **Replace** them or **Add Additional** mappings on top, so several maps can be stacked.
- **Update Aliases w/ Maps** adds each source name as an alias on the model it's mapped to, so next time Auto Map finds it.

Click **Ok** to import.

#### Finding Your Way Around

| Control | What it does |
|---|---|
| **Filter models** / **Filter sources** | Show only the matching rows of your models or of the sources. This only changes what you see: **Ok**, **Save Map**, **Auto Map** and **Clear All** still act on hidden rows |
| **Hide Unmapped** | Shows only the rows that have a mapping |
| **Show Compare** | Shows the vendor's model next to yours, so you can see whether they look alike. Hover over or click one of your models and a source to compare them (only for xLights sequences). Drag to resize the previews, double-click to reset. The preview colours (background, vendor model, your model and the rest of the model) can be changed in [Preferences › Colors](Preferences-Colors#import-compare), for example to see them better in dark mode |
| **Show Timeline** | Shows the timing tracks |

Right-click your models for **Select All**, **Select None**, **Collapse All**, **Expand All**, **Show All Mapped Models**, **Auto Map Selected**, **Sort by Name** / **Sort by Master View**, **Sort Submodels By Name**, **Clear All**, **Clear Selected**, **Add Empty Group** and **Edit Display Elements...**.

**Edit Display Elements...** opens the sequencer's Display Elements window over the import, so you can add models or views to the sequence without leaving it. Click **Update** to bring newly added models into the list, ready to map, and **Done** to close the window.

Right-click the sources for **Auto Map Selected** and **Sort by Name** / **Sort by Master View** (**Sort in File Order** for non-xLights files). Right-click a **group** in the sources and choose **Add Group to Layout and Map** to add that group to your layout and map it in one step. Groups added this way are only kept if you click Ok; **Cancel** removes them again.

#### Import Options

| Option | Meaning |
|---|---|
| **Time Adjust (ms)** | Moves the imported effects later (positive) or earlier (negative) |
| **Map CCR/Strand** | Also map individual strands of CCR-style models |
| **Erase existing effects on imported models** | Clears effects already on a model before importing onto it |
| **Lock effects on import** | Locks the imported effects |
| **Convert Render Style** | When mapping a model to a group, changes the render style to *Per Model* where that makes sense, so the effect lands on each model in the group |
| **Record donor sequence in this sequence's metadata** | Remembers which sequence the effects came from, so it shows under Meta Data in Sequence Settings and can be reopened from **Import › Open Original File** |
| **Import Model Blend Mode** / **Blend Mode** | Imports the donor models' layer blending settings |
| **Import matrix face definitions into the sequence (embedded)** | On by default. Matrix (image) faces on the imported models are stored in this sequence, with their images embedded, instead of being added to your models in the layout. Node and Coro faces are not affected |
| **Import Media** / **View/Change Options** | For packages: copies the package's media (audio, images, videos...) into your show, and chooses where |

If any imported videos are in a format that won't play on every platform (for example AVI), xLights offers to convert them during the import rather than the next time the sequence is opened.

> [!TIP]
> Importing the same donor into many sequences? The **BatchImportSequences** Lua script imports sequences or packages from a folder into a destination show using Auto Map or a mapping file. See [Lua Scripting](Lua-Scripting).

## Open Original File

When **Record donor sequence in this sequence's metadata** was ticked during an import, the donor sequence is listed under **Import › Open Original File**. Choose it to open the Import Effects mapping window on that file again, for example to import a model you missed. The list is also shown, and can be added to, changed or cleared, on the Meta Data tab of [Sequence Settings](Sequence-Settings). If the file has since been moved or deleted you are told so.

## Importing a SuperStar Sequence

Choose **Import › Import Effects**, change the file type to **SuperStar File (\*.sup)** and select the file. In the **SuperStar Import** window:

| Setting | Meaning |
|---|---|
| **Select Model** | The xLights model to import onto. SuperStar import is designed for CCR ribbon trees |
| **Image Resizing** | How SuperStar pictures are resized to the model: **None**, **Exact Width**, **Exact Height**, **Exact Width or Height** or **All** (the default, so pictures scale with the rest of the effects on a model of a different size) |
| **X Size**, **Y Size**, **X Offset**, **Y Offset** | Position and scale. X/Y Size is only used for Visualization sequences |
| **Layer Blend** | The blend used between imported layers |
| **Timing Adjustment (ms)** | Moves the imported effects in time |

xLights turns the SuperStar images into pictures embedded in the sequence (you are asked for a group name / prefix for them), and adds them to the model as Pictures and Morph effects.

## Importing a LOR Sequence

Importing a Light-O-Rama sequence works the same way, but LOR's channels and your xLights models need to line up. For S5/S6 (`.loredit`) sequences:

- Effects on LOR motion-row regions (strands, tiers, columns) land on the matching part of the model, and custom motion rows (bows, outlines, arms, stripes...) are listed as their own sources so you can map them to submodels or groups.
- Most LOR effect types are carried across, including pictures and GIFs, starfield, moving shapes, spin fade and simple shapes; Single Block becomes Morph, and sketches (drawings, singing faces) become SVG pictures. Later LOR rows draw on top, using as few layers as possible.
- Singing faces get lip-sync timing tracks built from their mouth shapes (one per voice), and each face can be mapped onto a model as a Faces effect driven by that track.

See [Coming from LOR](Coming-from-LOR).

<!-- maintained-in-wiki: updated for xLights 2026.22 from source (src-ui-wx/xLightsMain.cpp, src-ui-wx/color/ColorManager.h, src-ui-wx/import_export/ImportEffects.cpp, src-ui-wx/import_export/xLightsImportChannelMapDialog.cpp, src-ui-wx/import_export/SuperStarImportDialog.cpp, src-ui-wx/import_export/SeqFileUtilities.cpp); originally from manual chapters/chapter-five-menus/import.md -->
