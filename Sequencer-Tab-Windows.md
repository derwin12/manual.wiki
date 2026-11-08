# Windows

[Sequencer Tab](Sequencer-Tab) › **Windows**

## Sequencer Windows

The Sequencer tab is made of windows (panels) that you can show, hide, move, float or dock. Floating windows can be moved to a second monitor.

![View > Windows](images/sequencer/view-windows-menu.png)

Open or close a window from **View › Windows** (a check mark shows it is open; choosing it again closes it), from the Windows toolbar, or with its key:

| Window | Key | What it is |
|---|---|---|
| **Display Elements** | Ctrl+F7 | Choose and order the models and timing tracks in each view. See [Views](Sequencer-Tab-Views) |
| **Model Preview** | Ctrl+F5 | Preview of the selected model |
| **House Preview** | Ctrl+F6 | Preview of the whole display |
| **Effect Settings** | Ctrl+F1 | Settings of the selected effect |
| **Colors** | Ctrl+F2 | The Color window. See [Changing Color Settings](Changing-Color-Settings) |
| **Layer Blending** | Ctrl+F4 | See [Layer Blending](Layer-Blending) |
| **Layer Settings** | Ctrl+F3 | See [Layer Settings](Layer-Settings) |
| **Effect Dropper** | Ctrl+F9 | A window of effect icons to drag onto the grid |
| **Value Curves** | Alt+F12 | Saved value curves to drag onto a setting's value curve button. See [Value Curves](Value-Curves) |
| **Color Dropper** | Alt+F11 | Colours used in the sequence, to drag onto palette buttons |
| **Effect Assist** | Ctrl+F8 | Extra editing help for some effects (for example the [Pixel Editor](Pixel-Editor) used by the Pictures effect) |
| **Effect Presets** | Ctrl+F10 | See [Effect Presets](Effect-Presets) |
| **Select Effect** | | Find and select effects by type, render style, model, time and colour |
| **Search Effects** | Ctrl+F11 | Search the sequence's effects |
| **Video Preview** | | Plays the sequence's video, if it has one |
| **Jukebox** | Ctrl+Alt+F8 | Numbered buttons linked to effects, to select and play them |
| **Find Effect Data** | | Lists the effects found by **Find Possible Source Effects** (right-click a node row in the grid); click one to go to it, switching to the Master View if needed |

The keys are the default key bindings (Cmd instead of Ctrl on macOS) and can be changed under **File › Key bindings**. The Windows toolbar has buttons for Effect Settings, Effect Colors, Layer Settings, Layer Blending, Model Preview, House Preview, Display Elements, Effects, Effects Assistant and Select Effects.

See also [View › Windows](View-Windows).

### Other Items on the Windows Menu

| Item | What it does |
|---|---|
| **Suppress Dock › House Preview** / **Model Preview** | When ticked, that preview can't be docked back into the main window, so it stays floating |
| **Perspectives** | Opens the Perspectives window |
| **Dock All** | Docks every floating window back into the main window |
| **Reset to Defaults** | Puts every window (on both the Sequencer and Layout tabs) and the preview panes back to their default positions |

**Dock All** is useful when the layout was saved with a different screen setup - for example two monitors - that you no longer have.

Toolbars are shown or hidden from **View › Toolbars**, which also has **Reset Toolbars** (takes effect when xLights restarts).

### Perspectives

A perspective is a saved arrangement of windows. Perspectives cover both the Sequencer tab and the Layout tab's panels, including windows floated onto a second monitor.

| Where | What it does |
|---|---|
| **View › Perspectives › Save Current** | Saves the current layout into the current perspective |
| **View › Perspectives › Save As New** | Saves it as a new perspective |
| **View › Perspectives › Edit/Load** | Opens the Perspectives window |
| **View › Perspectives › Auto Save** | Saves the current layout between sessions |
| Perspectives window | **+** adds, **-** deletes, **Rename** and **Save**; double-click a perspective to load it |

![The Perspectives window](images/sequencer/perspectives-window.png)

> [!TIP]
> Save the windows you normally use as a perspective and it will be loaded when you start xLights. See [Perspectives](View-Perspectives).

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/xLightsMain.cpp, src-ui-wx/sequencer/tabSequencer.cpp, src-ui-wx/sequencer/PerspectivesPanel.cpp, src-ui-wx/app-shell/KeyBindings.cpp); originally from manual chapters/chapter-four-sequencer/windows.md -->
