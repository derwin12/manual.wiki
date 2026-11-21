# Effect Presets

[Sequencer Tab](Sequencer-Tab) › **Effect Presets**

## Effect Presets

Presets save an effect - or a whole block of effects across layers and models - so you can apply it again later and speed up sequencing. You can also share presets with other people as `.xpreset` files, and use presets they give you, without importing a whole sequence.

Open the **Effect Presets** window by right-clicking the grid and choosing **Effect Presets**, from **View › Windows › Effect Presets**, or with **Ctrl+F10** (Cmd+F10 on macOS). The window can float or be docked into the main window like the other panels, so it can stay open beside the grid.

![The Effect Presets window: a "Whole House Effects" group holding a Butterfly preset (1 row, saved Relative, 7150 ms), with its animated preview top right](images/sequencer/effect-presets-window.png)

Presets are listed in a tree under **Effect Presets**, organised in groups. After each preset's name is a summary in brackets: the number of rows (layers) it covers and its length, for example `Red and White Spirals [2, 4000ms]`.

- An **R** after the row count (`[1R, ...]`) means the preset was saved as *Relative*.
- A count like `2+3` means the saved selection started 2 blank rows above its first effect row, followed by 3 rows with effects. This shows a mis-drawn selection that would otherwise drop a layer when the preset is applied *Using Layers*.
- `- AC` marks an AC-mode preset.

Selecting a preset shows an animated preview of it (up to 250 frames). It is generated the first time and saved in the show folder's `presets` folder. **Hide Preset Previews** in **Preferences › View** turns the preview off.

| Button | What it does |
|---|---|
| **Apply Preset** | Applies the selected preset at the selected place in the grid. Double-clicking a preset does the same |
| **Add Group** | Adds a group under the selected group |
| **Update Preset** | Replaces the selected preset with the effects currently selected in the grid |
| **Delete** | Deletes the selected preset or group |
| **New Preset** | Saves the effects selected in the grid as a new preset in the selected group |
| **Import** | Imports presets from an `.xpreset` file, or from another show's `xlights_rgbeffects.xml` |
| **Rename** | Renames the selected preset or group |
| **Export** | Saves the selected preset as an `.xpreset` file |
| **Search** | Finds the next preset matching the text in the search box, starting after the selected one; click again for the next match |
| **^^** / **^** / **v** / **vv** | Move the selected item to the top, up, down or to the bottom |

Right-click the tree for **Sort Group** and **Sort All**. You can also drag presets from one group to another.

### New Preset

1. In the grid, select the effects you want to save. They can span several layers and models.
2. In the Effect Presets window, select a group, or click **Add Group** to make one that describes the effect (*Spirals*, *Bars* ...).
3. Click **New Preset**, give it a name (*Red and White Spirals*) and press OK.

### Applying a Preset

Select where the preset should go in the grid (a model row and time), select the preset and click **Apply Preset**, or double-click it.

**Apply preset as:** chooses how multi-row presets are placed:

| Option | Meaning |
|---|---|
| **Relative** | Pastes the effects at the drop row, ignoring the saved layer structure |
| **Using Layers** | Keeps the layer structure, inserting the layers needed on the target model |

The option is set automatically from how the preset was saved when you select it, and you can change it before applying. Presets can also be pasted with **Ctrl+V** (Cmd+V on macOS), which inserts the layers they need.

### Updating a Preset

Select the effects in the grid, select the preset and click **Update Preset**.

### Export and Import

To share a preset, select it and click **Export**. Choose a file name and click Save; an `.xpreset` file is created.

To import, select the group to import into, click **Import**, choose an `.xpreset` file (or a show folder's `xlights_rgbeffects.xml`) and click Open. `.xpreset` files also move presets between the desktop and the iPad version of xLights in either direction.

### Where Presets Are Stored

Presets are kept in `xlights_effectpresets.json` in the show folder. (Older versions stored them inside `xlights_rgbeffects.xml`; they are moved over automatically.) Preset changes are tracked on their own: they are saved along with the layout, and if you quit with unsaved preset changes xLights asks **Save Effect Preset changes?**. Presets are included in show folder backups and can be brought back with **File › Restore Backup**.

> [!NOTE]
> In a show folder shared with other people or computers, preset changes someone else saves are brought into the open show and merged with yours, and saving asks before replacing them. A conflicted copy of `xlights_effectpresets.json` left by a sync client is offered for merging. See [Shared Show Folders](Shared-Show-Folders).

### Base Show Folder Presets

If your show folder uses a base show folder, the base folder's presets are listed under a bold **From Base** branch at the top of the tree, and can be applied like your own. When you change them, xLights asks whether to save the changes back to the base show folder.

<!-- maintained-in-wiki: updated for xLights 2026.21 from source (src-ui-wx/sequencer/EffectTreeDialog.cpp, src-ui-wx/app-shell/ShowFileWatch.cpp, src-ui-wx/sequencer/EffectsGrid.cpp, src-ui-wx/sequencer/tabSequencer.cpp, src-ui-wx/app-shell/TabSequence.cpp, src-ui-wx/app-shell/TabConvert.cpp, src-ui-wx/xLightsMain.cpp, src-ui-wx/app-shell/KeyBindings.cpp); originally from manual chapters/chapter-four-sequencer/effect-presets.md -->
