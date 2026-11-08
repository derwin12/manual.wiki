# Windows

[Menus](Menus) › [View](Menus-View) › **Windows**

## Windows

The Sequencer tab is made up of windows (panels) that can be shown or hidden, moved, docked to a different edge, or floated - including onto a second monitor. When xLights first starts, a default set is open. **View › Windows** lists every window with a check mark beside the ones that are open; choose a window to open it, and choose it again to close it. Most windows also have a button on the Windows toolbar and a key.

![View > Windows](images/sequencer/view-windows-menu.png)

| Window | Key | What it is |
|---|---|---|
| **Display Elements** | Ctrl+F7 | Chooses and orders the models and timing tracks in each view |
| **Model Preview** | Ctrl+F5 | Preview of the selected model |
| **House Preview** | Ctrl+F6 | Preview of the whole display |
| **Effect Settings** | Ctrl+F1 | Settings of the selected effect |
| **Colors** | Ctrl+F2 | Color palette of the selected effect |
| **Layer Blending** | Ctrl+F4 | How the effect's layer mixes with the layers below |
| **Layer Settings** | Ctrl+F3 | Buffer, transformation, blur and roto-zoom settings |
| **Effect Dropper** | Ctrl+F9 | Effect icons to drag onto the grid |
| **Value Curves** | Alt+F12 | Saved value curves to drag onto settings |
| **Color Dropper** | Alt+F11 | Saved colors and color curves to drag onto the palette |
| **Effect Assist** | Ctrl+F8 | Extra editing help for some effects |
| **Effect Presets** | Ctrl+F10 | Saved effect presets |
| **Select Effect** | | Selects effects by type, render style, model, time and color |
| **Search Effects** | Ctrl+F11 | Searches the effects' settings |
| **Video Preview** | | Plays the sequence's video |
| **Jukebox** | Ctrl+Alt+F8 | Buttons linked to effects, for live playback |
| **Find Effect Data** | | Lists the effects found by **Find Possible Source Effects** |

The keys are the default key bindings (Cmd instead of Ctrl on macOS) and can be changed in **File › Key bindings**. See also [Sequencer Windows](Sequencer-Tab-Windows).

### Display Elements

Defines the views and chooses which models and timing tracks are shown in each, and in what order. See [Views](Sequencer-Tab-Views).

### Model Preview

Shows the effects on the selected model as the sequence plays. With the window open, right-click a model name on the Sequencer tab and choose to play that model.

### House Preview

Shows your whole display, as laid out in the selected preview on the Layout tab (see [Layout Preview](Layout-Preview) for multiple previews). When the House Preview is floated in its own window, right-click it and tick **Keep on Top** to keep it above other programs, which is handy when previewing alongside another program.

Use **Suppress Dock › House Preview** (or **Model Preview**) at the bottom of the Windows menu to stop that preview docking back into the main window when you drag it, so it stays floating.

### Effect Settings

Shows the settings of the selected effect, or of the effect last dropped on the grid. Change a setting and the result shows in the Model Preview straight away, and in the House Preview when the sequence plays. See [Changing An Effect](Changing-An-Effect) and [Value Curves](Value-Curves).

> [!TIP]
> To change several effects of the same type at once - for example to set **Number of Circles** to 10 on five Circles effects - select them all (hold Ctrl while you click), then right-click the setting and use **Bulk Edit**. See [Bulk Edit](Changing-An-Effect#bulk-edit).

### Colors

Sets the color palette of the selected effect. Click a color button to choose any color, or a color curve. See [Changing Color Settings](Changing-Color-Settings).

### Layer Blending

Controls how the effect mixes with the layers beneath it (Morph, Mask, Add, and so on) and its transitions. See [Layer Blending](Layer-Blending).

### Layer Settings

Has two tabs: **Buffer**, which sets how the effect is laid out on the model or group (render style, transformation, blur, sub-buffer), and **Roto-Zoom**, which rotates and zooms the effect. See [Layer Settings](Layer-Settings).

### Effect Dropper

Shows every effect as an icon; drag one onto the grid to add it. The same icons are on the Effects toolbar. Which effects the toolbar shows, and their order, is set on the **Toolbars** page of Preferences; the icon size is **Effect Icon Size** on the **View** page.

### Value Curves

Your saved value curves. Drag one onto the value curve button of an effect setting to use it. See [Value Curves](Value-Curves).

### Color Dropper

Your saved colors and color curves. Drag one onto a palette color button.

### Effect Assist

An extra window that helps with some effects. For example, for the Morph effect it shows a grid of the buffer: move a Morph slider and the window shows where the point moves to, or drag a corner in the window and the sliders update. Left-click to set a start point and right-click to set an end point for single-line morphs; for areas, drag with either button or drag the handles. The Pictures effect uses it for the [Pixel Editor](Pixel-Editor).

### Effect Presets

Saved effect settings you can apply to effects. See [Effect Presets](Effect-Presets).

### Select Effect

Selects effects by **Effect Type**, **Render Style**, **Model**, **Color** (with a **Sensitivity of Color Match**) and **Time** (**Start** and **End**). The **Effects by Time** list shows the matching effects; highlight the ones you want and they are selected on the grid. You can then use Bulk Edit to change them all, for example every Pinwheel on your mini trees.

### Search Effects

Searches the settings of the sequence's effects for some text (tick **Regex** for a regular expression), optionally limited to one **Model**. Click **Find**, then select the results to go to them, or **Select All**.

### Video Preview

Plays the sequence's video, if you are sequencing to a video file, so you can watch it while you sequence.

### Jukebox

Has 50 numbered buttons, each of which can be linked to an effect (or several). Click a button to play its effects - for live playback, for example as a DJ or in a theatre. The buttons can also be triggered from xFade and, for the first few, from key bindings.

### Find Effect Data

Lists the effects found by **Find Possible Source Effects** (right-click a node row in the grid). Click one to go to it, switching to the Master View if needed.

## Other Items on the Windows Menu

| Item | What it does |
|---|---|
| **Suppress Dock › House Preview** / **Model Preview** | When ticked, that preview can't be docked back into the main window |
| **Perspectives** | Opens the Perspectives window. See [Perspectives](View-Perspectives) |
| **Dock All** | Docks every floating window back into the main window |
| **Reset to Defaults** | Puts every window (Sequencer and Layout tabs) and the preview panes back in their default positions. Use it if a window has gone missing |

**Dock All** helps when the windows were arranged for a screen setup you no longer have, for example a second monitor that isn't connected. Toolbars are shown, hidden and reset from [View › Toolbars](Menus-View#toolbars).

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/xLightsMain.cpp, src-ui-wx/sequencer/SelectPanel.cpp, src-ui-wx/diagnostics/SearchPanel.cpp, src-ui-wx/media/JukeboxPanel.cpp, src-ui-wx/layout/ModelPreview.cpp, src-ui-wx/app-shell/KeyBindings.cpp); originally from manual chapters/chapter-five-menus/view/windows.md -->
