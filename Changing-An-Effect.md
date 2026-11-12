# Changing An Effect

[Sequencer Tab](Sequencer-Tab) › **Changing An Effect**

## Changing an Effect

### Changing Effect Settings

Select the effect in the grid. Its settings appear in the **Effect Settings** window (open it with the Effect Settings button on the Windows toolbar, **View › Windows › Effect Settings**, or **Ctrl+F1**).

![Effect Settings showing a Spirals effect](images/sequencer/effect-settings-panel.png)

Each effect type has its own settings. Changes apply to the selected effect straight away. If several effects are selected, the window shows the settings of the one you clicked; the **Update** button (or **F5**) copies **all** the current settings to every selected effect of that type. To change just one setting across several effects, use [Bulk Edit](#bulk-edit).

The randomize button beside the effect icon randomizes the colour and effect settings that are not locked. Click the small padlock next to a setting to lock it, so randomizing and **Create Random Effects** leave it alone.

See [Built-in Effects](Built-in-Effects) for the settings of each effect.

### Changing Color Settings

The **Color** window holds the effect's palette, sparkles, brightness, contrast and colour adjustments. See [Changing Color Settings](Changing-Color-Settings).

### Moving and Stretching Effects

**With the mouse** - drag an effect left or right to move it in time, or onto another row to move it to another model or layer. A ghost outline shows where it will land.

- An effect that runs into a neighbour stops against it, so effects butt together neatly.
- When dragging several effects, only the ghosts that would collide turn red.
- Hold **Shift** to keep the timing fixed and only change rows; hold **Alt** to copy instead of move; hold **Ctrl** to reverse the **Snap to Timing Marks** setting.
- The dragged effects stay selected after you drop them.
- Drag an edge to change the start or end. A single click on an effect only selects it; it never resizes it.

**With the keyboard** - select one or more effects and use the arrow keys.

| Keys | What happens |
|---|---|
| **Left** / **Right** | Moves the selection one frame. It stops against a neighbouring effect |
| **Ctrl+Left** / **Ctrl+Right** | Moves the selection to the next timing mark of the active timing track, or butts it up against the next effect |
| **Ctrl+Shift+Left** / **Ctrl+Shift+Right** | Stretches the selection in the same way |
| **Up** / **Down** | Moves the effect to the row above or below, skipping rows where it would overlap another effect |

On macOS use Cmd instead of Ctrl.

> [!TIP]
> A quick way to make a chase is to select a block of cells and press **d** for a ramp down or **u** for a ramp up (an On effect that fades). Drag the end to adjust it.

### Fade In and Fade Out

Hold **Shift** and drag the left edge of an effect inwards to create a fade in, or the right edge inwards to create a fade out. The fades are drawn as ramps on the effect. They set the in and out transition **Time (s)** values shown in the [Layer Blending](Layer-Blending#transitions) window.

### Aligning Effects

Select several effects, then hold **Shift** and click the effect to use as the reference. Right-click and open **Alignment**:

| Item | What it does |
|---|---|
| **Align Start Times** / **Align End Times** / **Align Both Times** | Gives the selected effects the reference's start, end, or both |
| **Align Centerpoints** | Lines up the centres |
| **Align Match Duration** | Gives them the reference's duration |
| **Shift Align Start Times** / **Shift Align End Times** | Moves each effect (keeping its length) so its start or end matches |
| **Align To Closest Timing Mark** | Snaps the selected effects to the nearest marks of the active timing track |
| **Close Gap** | Stretches effects on a row so each one meets the next with no gap |

You can also pick a timing mark as the reference.

![The Alignment submenu for three selected effects](images/sequencer/effects-alignment-menu.png)

![After Align Start Times: all three start with the reference effect on Arch 4](images/sequencer/effects-aligned-start.png)

### Copy, Paste and Delete

Select an effect (or a range of cells) and use **Ctrl+C** / **Ctrl+V**, **Ctrl+X** to cut, or **Delete**. These are also on the right-click menu and the **Edit** menu. You can paste the same copy in as many places as you like.

There are two paste modes, chosen on the Paste toolbar (clipboard with a clock = **Paste By Time**, clipboard with a grid = **Paste By Cell**):

![The Paste toolbar, with Paste By Time selected](images/sequencer/paste-toolbar.png)

- **Paste By Time** (the usual mode) - effects keep their original durations. No timing track is needed.
- **Paste By Cell** - uses the active timing track. Effects are fitted to the target cells in the same proportion as the source: a full source cell fills the target cell, a half-filled source cell fills half the target.


When the copy spans several layers, **Paste As** in **Preferences › Effects Grid** decides how it lands: *Relative* pastes at the selected position, *Layers* keeps the copied layer structure and inserts the layers it needs. The **ALTERNATE_PASTE** key binding pastes using the other mode.

> [!TIP]
> **Model › Copy Effects** and **Model › Paste Effects** on the row heading copy a whole model's effects and paste them back at the same times on another model, even in another sequence. See [Right-Click Options](#right-click-options).

### Undo

**Ctrl+Z** undoes the last change, and can be repeated. **Ctrl+Y** redoes. The right-click menu shows what will be undone or redone.

### Selecting Multiple Effects

Drag across the grid to select a range of effects. **Ctrl**+click adds or removes single effects. Selected effects are highlighted.

![Three effects selected with Ctrl+click](images/sequencer/effects-multi-select.png)

The **Select Effects** window (**View › Windows › Select Effect**) finds effects by type, render style, model, time and colour.

### Bulk Edit

With several effects selected, right-click a setting in the Effect Settings, Color, Layer Blending or Layer Settings window and choose **Bulk Edit**. Enter the new value and click OK; every selected effect gets it.

![Three Bars effects selected in the grid and the Bulk Edit dialog for the Cycles slider](images/sequencer/bulk-edit.png)

> [!NOTE]
> If effects of different types are selected, Bulk Edit only changes effects of the type shown in Effect Settings.

## Right-Click Menu

Right-click in the grid on a model row:

| Item | What it does |
|---|---|
| **Cut** / **Copy** / **Paste** / **Delete** | As above |
| **Split** | Splits the effect in two at the point you right-clicked (several selected effects are split in the middle) |
| **Create Timing** | Adds timing marks matching the selected effects to the active timing track |
| **Duplicate** | Repeats the effect: set **Count**, **Gap** and **Retain Duration** |
| **Fill Region from Timing Marks** | Fills the song structure region the effect is in with copies, one per mark of the active timing track. See [Song Structure Regions](Song-Structure-Regions) |
| Undo / Redo | Undoes or redoes the last action |
| **Alignment** | See [Aligning Effects](#aligning-effects) |
| **Effect Presets** | Opens the [Effect Presets](Effect-Presets) window |
| **Create Random Effects** | See below |
| **Reset Effect** | Puts the effect's settings back to their defaults |
| **Description** | Adds a text description to the selected effects |
| **Lock** / **Unlock** | Locked effects cannot be moved, resized or changed |
| **Disable Render** / **Enable Render** | Leaves the effect out of the render, or puts it back |
| **Find Possible Source Effects** | When right-clicking a node row, finds the effects that could have set that node |
| **Create Symbol from Effect...**, **Link to Symbol**, **Unlink from Symbol** | See [Effect Symbols](#effect-symbols) |
| **Timing** | Opens **Effect Timing** to type the **Start Time (MS)**, **Duration (MS)** and **End Time (MS)** |

![The effects grid right-click menu](images/sequencer/grid-right-click-menu.png)

### Create Random Effects

Select an area of the grid, right-click and choose **Create Random Effects**, or press **Shift+R**. Random effects (with random colours and settings) are created in the area, one between each pair of timing marks; with no active timing track a default length is used. Which effects can be chosen is set on **Preferences › Random Effects**.

![Top: an area selected with the Bars timing track active. Bottom: after Create Random Effects, one effect per bar on each row](images/sequencer/create-random-effects.png)

### Effect Symbols

An Effect Symbol is a reusable effect: define it once and link any number of effects to it. Changing one linked effect changes them all.

- **Create Symbol from Effect...** makes a symbol from the selected effect.
- **Link to Symbol** links the selected effects to an existing symbol.
- **Unlink from Symbol** makes the effects independent again.
- **Edit › Effect Symbol Library...** lists the symbols (name, effect type and number of linked effects) so you can rename or delete them.
- **Edit › Convert All Symbols to Effects** unlinks everything, for sharing a sequence with older xLights versions.

## Right-Click Options

Right-click a row heading for the **Model** and **Row** submenus. **Model** acts on the whole model (all its layers); **Row** acts on the one layer you clicked.

| Item | What it does |
|---|---|
| **Model › Copy Effects** / **Copy Effects incl SubModels** | Copies all the model's effects (and its submodels' effects) |
| **Model › Paste Effects** | Pastes them onto another model, in this or another sequence, adding the layers needed. The copy stays on the clipboard |
| **Model › Copy Layers/SubModels to Models** | Pastes the model's layers and submodel effects onto several models at once |
| **Model › Select Effects** / **Select Effects incl SubModels** | Selects all the model's effects |
| **Model › Cut Effects** / **Delete Effects** / **Delete SubModel Effects** / **Delete Strand Effects** / **Delete Node Effects** | Cuts or deletes those effects |
| **Model › Convert Effects to 'Per Model'** | On a group, changes the effects to the matching *Per Model* render style |
| **Row › Copy Effects** / **Paste Effects** / **Cut Effects** / **Delete Effects** / **Select Effects** | The same for one layer |
| **Row › Create Timing From Effects** | Makes timing marks from the layer's effects |

![Row heading menu with the Model submenu open](images/sequencer/row-heading-model-menu.png)

See [Models](Sequencer-Tab-Models) for the rest of the row heading menu.

## In This Section

- [Changing Color Settings](Changing-Color-Settings)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/sequencer/EffectsGrid.cpp, src-ui-wx/sequencer/RowHeading.cpp, src-ui-wx/sequencer/TopEffectsPanel.cpp, src-ui-wx/sequencer/DuplicateDialog.cpp, src-ui-wx/sequencer/EffectTimingDialog.cpp, src-ui-wx/EffectSymbolDialog.cpp, src-ui-wx/shared/controls/BulkEditControls.cpp, src-ui-wx/app-shell/KeyBindings.cpp, src-ui-wx/preferences/EffectsGridSettingsPanel.cpp); originally from manual chapters/chapter-four-sequencer/changing-an-effect/README.md -->
