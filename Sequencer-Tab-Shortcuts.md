# Shortcuts

[Sequencer Tab](Sequencer-Tab) › **Shortcuts**

## Shortcuts

Most sequencer commands can be run from the keyboard, and you can drop effects with a single key. These *key bindings* can all be changed. This page lists the defaults for the Sequencer tab; for shortcuts on the other tabs see [Keyboard Shortcuts](Keyboard-Shortcuts).

On macOS, **Ctrl** in the tables below means the **Cmd** key.

> [!WARNING]
> Key bindings are case sensitive. A capital letter means the key is pressed with **Shift**. If a key does not do what you expect, check Caps Lock.

> [!TIP]
> If keys stop working because another window has the keyboard focus, press **F12** to send the keyboard focus back to the effects grid.

### Seeing and Changing Key Bindings

- **Help › Key Bindings** lists every key binding that currently has a key, grouped into those that work everywhere, on the Layout tab, and on the Sequencer tab.
- **File › Key bindings** opens the **Edit Keybindings** dialog, where you can change them (see [File menu](Menus-File#key-bindings)).

<!-- SCREENSHOT: images/sequencer/edit-keybindings-dialog.png — the Edit Keybindings dialog with Scope set to Sequencer, the list showing Type/Key/Control/Alt/Shift columns with the effect bindings (On, Morph, Curtain...) visible, one row selected and its properties shown in the property grid -->

In the **Edit Keybindings** dialog:

| Control | What it does |
|---|---|
| **Scope:** | Shows the bindings for **Layout**, **Sequencer** or **All tabs** |
| Bindings list | Each binding's type, key and modifiers (**Control**, **Alt**, **Shift**; on macOS **Command**, **Option**, **Shift** and **Control**). Click the **Type** or **Key** column heading to sort by it; click again to reverse the order |
| Property grid | Change the selected binding's **Key**, **Control**, **Alt** and **Shift**. For an effect, choose the **Effect** and its **Effect Setting**; for a preset, choose the **Preset** |
| **Add Effect** | Adds a key that drops an effect |
| **Add Preset** | Adds a key that drops one of your [effect presets](Effect-Presets) |
| **Add Apply Setting** | Adds a key that changes a setting on the selected effects |
| **Save** / **Close** | Saves your changes / closes the dialog |

Key bindings are saved in `xlights_keybindings.xml`. A copy is kept both in your show folder and in xLights' application data folder, and kept in step when you save, back up and restore. **Use keybindings from:** in [Preferences › Other](Preferences-Other) chooses which copy is used: **Show Folder** (the default) or **AppData-shared** (the same bindings for every show folder).

> [!WARNING]
> If the key bindings file becomes damaged and keys stop working, close xLights, delete `xlights_keybindings.xml` from your show folder (and from the application data folder if you use AppData-shared), and restart. The default bindings are recreated.

### Timing and Navigation

| Key | Action |
|---|---|
| **t** | Add a timing mark at the play position, or over the selected range ([Timing Tracks](Timing-Tracks#creating-and-editing-marks)) |
| **s** | Split the timing mark at the play position |
| **+** / **-** | Zoom in / out of the effects grid (Ctrl+mouse wheel also zooms) |
| **Space** | Play / stop |
| **Pause** | Pause playback |
| **Home** / **End** | Jump to the start / end of the song |
| **Ctrl+.** | Mark the current spot so you can return to it |
| **Ctrl+/** | Return to the marked spot |
| **Ctrl+F** | Show or hide the sequencer prop filter ([Views](Sequencer-Tab-Views#filtering-the-sequencer-rows)) |
| **F12** | Move keyboard focus to the effects grid |

### Effects and Layers

| Key | Action |
|---|---|
| **Shift+R** | Drop a random effect in the selected cells |
| **F5** | Apply the current effect settings to all the selected effects |
| **Ctrl+L** / **Ctrl+U** | Lock / unlock the selected effects |
| **Ctrl+A** | Select all effects, but not timing marks |
| **Ctrl+Alt+A** | Select all effects and timing marks |
| **Ctrl+Shift+I** | Insert a layer above the current row |
| **Ctrl+Shift+A** | Insert a layer below the current row |
| **Ctrl+Shift+X** | Expand or collapse the current model |
| **Esc** | Cancel rendering |

### Windows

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
| **Ctrl+F11** | Select Effect window |
| **Ctrl+F12** | Perspectives |
| **Alt+F11** | Color Dropper |
| **Alt+F12** | Value Curves |

See [Windows](Sequencer-Tab-Windows) for what each window does.

### Effect Keys

These keys drop an effect into the selected cells (or the range between timing marks), using the effect's default settings unless the binding says otherwise.

| Key | Effect |
|---|---|
| **o** | On |
| **u** | On, fading up (start intensity 0, end 100) |
| **d** | On, fading down (start intensity 100, end 0) |
| **Shift+O** | Off |
| **m** | Morph |
| **c** | Curtain |
| **i** | Circles |
| **b** | Bars |
| **y** | Butterfly |
| **f** | Fire |
| **Shift+F** | Fan |
| **g** | Garlands |
| **p** | Pinwheel |
| **r** | Ripple |
| **x** | Text |
| **Shift+S** | Spirals |
| **w** | Color Wash |
| **n** | Snowflakes |

| Key | Applies to the selected effects |
|---|---|
| **Shift+U** | Fade In of 1.00 second |
| **Shift+D** | Fade Out of 1.00 second |

> [!TIP]
> The **u** and **d** bindings show how an effect key can carry settings: they are the On effect with different start and end intensities. Use **Add Effect** in the Edit Keybindings dialog to make your own, or **Add Preset** to drop one of your presets with a key.

### Commands with No Default Key

Many more commands can be given a key in the Edit Keybindings dialog. They include Render All, Save Sequence, Save As, Sequence Settings, Play, Play Loop, Stop, the audio playback speeds, Paste By Cell / Paste By Time, Zoom to Selection, jumping to the prior or next timeline tag, the Jukebox buttons, Import Effects, FPP Connect, effect alignment, the Video Preview window, enabling or disabling rendering of the selected model or effects, turning selected effects into timing marks, selecting timing track 1 to 9 (or none), and dividing the selected timing marks by **2**, **3**, **4**, **6**, **8**, **12** or **16** (**TIMING_DIVIDE_2** to **TIMING_DIVIDE_16**).

### Command Palette

Press **Ctrl+Shift+K** (**Cmd+Shift+K** on macOS) on any tab to open the [Command Palette](Command-Palette): type a few letters to find and run any menu command, or add any effect to the selected cell.

### Radial Effect Wheel

Double-click an empty cell of the effects grid to pop up a wheel of your effect key bindings around the pointer. Click an effect to drop it into the cell (the range between the active timing track's marks). The wheel shows 18 effects at a time; if you have more effect bindings (up to 72), a four-part selector pages through them. Click the centre (**Exit**) or press **Esc** to close it without dropping anything. The wheel does not appear on timing tracks.

![The radial effect wheel](images/sequencer/radial-effect-wheel.png)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/app-shell/KeyBindings.cpp, KeyBindingEditDialog.cpp, src-ui-wx/sequencer/MainSequencer.cpp, EffectsGrid.cpp, EffectWheelDialog.h, src-ui-wx/xLightsMain.cpp, src-ui-wx/preferences/OtherSettingsPanel.cpp, include/globals.h, README.txt); originally from manual chapters/chapter-four-sequencer/shortcuts.md -->
