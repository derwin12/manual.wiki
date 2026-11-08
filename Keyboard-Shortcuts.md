# Keyboard Shortcuts

[Home](Home) › **Keyboard Shortcuts**

This page lists the keys that work in xLights out of the box. Most of them are *key bindings*, which you can change; a few (the arrow keys, Delete, clipboard keys and so on) are built in. For the sequencer keys explained in context, see [Sequencer Tab › Shortcuts](Sequencer-Tab-Shortcuts).

> [!NOTE]
> On macOS, **Ctrl** in the tables below means the **Cmd** key, and **Alt** means **Option**. A few bindings (such as **Ctrl+.** and **Ctrl+/**) also work with the Mac's **Control** key.

> [!WARNING]
> Key bindings are case sensitive. A capital letter means the key is pressed with **Shift**: **Shift+O** drops an Off effect, **o** drops an On effect. If a key does not do what you expect, check Caps Lock.

## Seeing and Changing the Keys

| Where | What it does |
|---|---|
| **Help › Key Bindings** | Lists every key binding that currently has a key, grouped into those that work everywhere, on the Layout tab, and on the Sequencer tab |
| **File › Key bindings** | Opens the **Edit Keybindings** dialog to change keys, add effect keys (**Add Effect**), preset keys (**Add Preset**) and setting keys (**Add Apply Setting**). See [Seeing and Changing Key Bindings](Sequencer-Tab-Shortcuts#seeing-and-changing-key-bindings) |
| **Ctrl+Shift+K** | Opens the [Command Palette](Command-Palette): type a few letters to find and run any menu command or add any effect, without needing to remember a key |

<!-- SCREENSHOT: images/reference/help-key-bindings.png — the Help › Key Bindings window listing the bindings in three blocks (everywhere, Layout, Sequencer) -->

### Where Key Bindings Are Stored

Key bindings are saved in `xlights_keybindings.xml`. Since xLights 2026.14 a copy is kept both in your show folder and in xLights' application data folder, and the two are kept in step every time you save, back up or restore. **Use keybindings from:** in [Preferences › Other](Preferences-Other) chooses which copy xLights uses:

| Choice | Meaning |
|---|---|
| **Show Folder** (default) | Each show folder has its own key bindings |
| **AppData-shared** | The same key bindings for every show folder |

A backup takes whichever copy is in use. See [Key Bindings and Backups](Backup-and-Recovery#key-bindings-and-backups).

> [!WARNING]
> If the key bindings file becomes damaged and keys stop working: close xLights, delete `xlights_keybindings.xml` from your show folder (and from the application data folder if you use **AppData-shared**), then restart. xLights recreates the default bindings.

> [!TIP]
> If keys in the sequencer stop responding because another window has the keyboard focus, press **F12** to send the focus back to the effects grid.

## Everywhere

These work on every tab.

| Key | Action |
|---|---|
| **F1** | **Help › Content**: a short description of the tab you are on |
| **Ctrl+N** | New sequence |
| **Ctrl+O** | Open sequence |
| **Ctrl+W** | Close the open sequence |
| **Ctrl+S** | Save the current tab (the sequence on the Sequencer tab, the layout on the Layout tab) |
| **Ctrl+,** | Preferences |
| **Ctrl+Shift+K** | [Command Palette](Command-Palette) |
| **Ctrl+Z** / **Ctrl+Y** | Undo / redo (**Ctrl+Shift+Z** also redoes in the sequencer) |
| **Ctrl+X** / **Ctrl+C** / **Ctrl+V** | Cut / copy / paste |
| **F9** | Select show folder |
| **F10** | Backup ([Backup and Recovery](Backup-and-Recovery)) |
| **F11** | Alternate backup |
| **Space** | Play / stop |
| **Pause** | Pause playback (press again to carry on) |
| **Home** / **End** | Jump to the start / end of the song |
| **F12** | Move keyboard focus to the effects grid |
| **Alt+F4** | Quit (**Cmd+Q** on macOS) |

## Layout Tab

| Key | Action |
|---|---|
| **Arrow keys** | Nudge the selected models or objects. Holding a key down moves them faster; turn this off with **Disable key acceleration when held down** in [Preferences › View](Preferences-View) |
| **Ctrl+A** | Select all models |
| **Ctrl+G** | Make a new group from the selected models |
| **Ctrl+L** / **Ctrl+U** | Lock / unlock the selected models |
| **Delete** / **Backspace** | Delete the selected models, groups or objects |
| **Shift+Delete** | Cut (Windows and Linux) |
| **Ctrl+Insert** / **Shift+Insert** | Copy / paste (Windows and Linux) |
| **Enter** / **Esc** | Finish drawing a polyline. In 3D, **Esc** also clears the selection |

Mouse shortcuts on the Layout tab, such as **Ctrl**+click to select several models, **Alt**+drag to pan and **Shift**+drag to box-select, are on [Moving Model/Objects](Moving-Model-Objects).

## Sequencer Tab

### Playing and Moving Around

| Key | Action |
|---|---|
| **Space** | Play / stop from the selected position |
| **Pause** | Pause / resume |
| **Home** / **End** | Jump to the start / end of the song |
| **+** / **-** | Zoom in / out of the effects grid |
| **Ctrl+0** to **Ctrl+9** | Scroll to [timeline tag](Timeline-and-Waveform#timeline-tags) 0 to 9 |
| **Ctrl+Shift+0** to **Ctrl+Shift+9** | Scroll to 0%, 10% ... 90% of the way through the song |
| **Ctrl+.** | Mark the current spot |
| **Ctrl+/** | Return to the marked spot |
| **Page Up** / **Page Down** | Scroll the rows up / down a page |
| **Ctrl+Page Up** / **Ctrl+Page Down** | Scroll to the first / last row |
| **Ctrl+F** | Show or hide the prop filter box, to jump to a model ([Views](Sequencer-Tab-Views#filtering-the-sequencer-rows)) |

### Timing Marks

| Key | Action |
|---|---|
| **t** | Add a timing mark at the play position, or over the selected range ([Timing Tracks](Timing-Tracks#creating-and-editing-marks)) |
| **s** | Split the timing mark at the play position |

### Selecting, Moving and Editing Effects

| Key | Action |
|---|---|
| **Ctrl+A** | Select all effects, but not timing marks |
| **Ctrl+Alt+A** | Select all effects and timing marks |
| **Left** / **Right** | Move the selected effects one frame (with a range of cells selected, move the selection one cell; **Shift** extends it) |
| **Ctrl+Left** / **Ctrl+Right** | Move the selected effects to the previous / next timing mark of the active timing track, or up against the neighbouring effect |
| **Ctrl+Shift+Left** / **Ctrl+Shift+Right** | Stretch the selected effects the same way |
| **Up** / **Down** | Move the selected effect to the row above / below (with a range of cells selected, move the selection; **Shift** extends it) |
| **Delete** / **Backspace** | Delete the selected effects |
| **Shift+Delete** | Cut (Windows) |
| **Ctrl+Insert** / **Shift+Insert** | Copy / paste (Windows) |
| **F5** | Apply the current effect settings to all the selected effects |
| **Ctrl+L** / **Ctrl+U** | Lock / unlock the selected effects |
| **Shift+R** | Drop a random effect in the selected cells |
| **Shift+U** | Give the selected effects a 1.00 second fade in |
| **Shift+D** | Give the selected effects a 1.00 second fade out |
| **Esc** | Cancel rendering |

See [Moving and Stretching Effects](Changing-An-Effect#moving-and-stretching-effects) for how these keys behave with timing tracks.

### Layers and Rows

| Key | Action |
|---|---|
| **Ctrl+Shift+I** | Insert a layer above the current row |
| **Ctrl+Shift+A** | Insert a layer below the current row |
| **Ctrl+Shift+X** | Expand or collapse the current model (show its submodels, strands and nodes) |

### Windows

These show or hide the sequencer windows (see [Windows](View-Windows)).

| Key | Window |
|---|---|
| **Ctrl+F1** | Effect Settings |
| **Ctrl+F2** | Colors |
| **Ctrl+F3** | Layer Settings |
| **Ctrl+F4** | Layer Blending |
| **Ctrl+F5** | Model Preview |
| **Ctrl+F6** | House Preview |
| **Ctrl+F7** | Display Elements |
| **Ctrl+F8** | Effect Assist |
| **Ctrl+Alt+F8** | Jukebox |
| **Ctrl+F9** | Effect Dropper |
| **Ctrl+F10** | Effect Presets |
| **Ctrl+F11** | Select Effect |
| **Ctrl+F12** | Perspectives |
| **Alt+F11** | Color Dropper |
| **Alt+F12** | Value Curves |

### Effect Keys

A single key drops an effect into the selected cells (or the range between the active timing track's marks), using the effect's default settings unless the binding says otherwise.

| Key | Effect | | Key | Effect |
|---|---|---|---|---|
| **o** | On | | **g** | Garlands |
| **u** | On, fading up (0 to 100) | | **i** | Circles |
| **d** | On, fading down (100 to 0) | | **m** | Morph |
| **Shift+O** | Off | | **n** | Snowflakes |
| **b** | Bars | | **p** | Pinwheel |
| **c** | Curtain | | **r** | Ripple |
| **f** | Fire | | **Shift+S** | Spirals |
| **Shift+F** | Fan | | **w** | Color Wash |
| **y** | Butterfly | | **x** | Text |

> [!TIP]
> Double-click an empty cell to pop up the [radial effect wheel](Sequencer-Tab-Shortcuts#radial-effect-wheel) of your effect keys and click one to drop it.

### AC Mode Keys

When the [AC toolbar](Menus-View#ac-toolbar) is active and a range of cells is selected, these keys apply that AC button to the selected cells straight away, instead of dropping effects:

| Key | Button | | Key | Button |
|---|---|---|---|---|
| **L** | Select | | **U** | Ramp Up |
| **Delete** | Off | | **D** | Ramp Down |
| **N** | On | | **A** | Ramp Up/Down |
| **S** | Shimmer | | **F** | Fill |
| **K** | Twinkle | | **H** | Cascade |
| **I** | Intensity | | **G** / **B** | Foreground / Background |

> [!NOTE]
> The On button's tooltip says **O**, but the key that selects it is **N**.

## Commands with No Default Key

Many more commands can be given a key in **File › Key bindings**. They include Render All, Save Sequence, Save As, Sequence Settings, Play, Play Loop, Stop, Output to Lights, the audio playback speeds, increasing and decreasing playback speed, Paste By Cell / Paste By Time and the alternate paste mode, Zoom to Selection, jumping to or playing from the prior or next timeline tag, the Jukebox buttons 1 to 5, Import Effects, FPP Connect, the Effect Description dialog, aligning effect start and end times, applying the current colors to the selected effects, the Video Preview window, enabling or disabling rendering of the selected model or effects, toggling background rendering, turning selected effects into timing marks, selecting timing track 1 to 9 (or none), and dividing timing marks by 2, 3, 4, 6, 8, 12 or 16.

On the Layout tab: the wiring view, node layout, exporting a model (DXF, STL or VRML) or the layout (DXF), saving the layout, aligning, distributing and flipping the selected models, and editing a model's submodels, faces, states or custom model data.

## See Also

- [Sequencer Tab › Shortcuts](Sequencer-Tab-Shortcuts)
- [Command Palette](Command-Palette)
- [File menu](Menus-File)
- [Menus](Menus)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/app-shell/KeyBindings.cpp, src-ui-wx/xLightsMain.cpp, src-ui-wx/sequencer/MainSequencer.cpp, src-ui-wx/sequencer/EffectsGrid.cpp, src-ui-wx/layout/LayoutPanel.cpp, src-ui-wx/preferences/OtherSettingsPanel.cpp, src-ui-wx/preferences/ViewSettingsPanel.cpp, README.txt); originally from manual appendicies/keyboard-shortcuts.md -->
