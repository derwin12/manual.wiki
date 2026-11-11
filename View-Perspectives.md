# Perspectives

[Menus](Menus) › [View](Menus-View) › **Perspectives**

## Perspectives

A perspective is a saved arrangement of windows, so you can keep one set of windows for a single monitor, a different set for two monitors, another for timing work, and switch between them in one click.

A perspective records:

- which Sequencer tab windows are open, and their position and size, including windows floated onto a second monitor;
- the arrangement of the Layout tab's panels, including any floated onto a second monitor;
- the grid spacing and effect icon size of the sequencer.

Perspectives are saved with the show (in the show folder). If you have no perspectives yet, xLights creates one called **Default Perspective** from your current arrangement.

### The Perspectives Menu

| Item | What it does |
|---|---|
| **View › Perspectives › Save Current** | Saves the current arrangement into the current perspective, after asking you to confirm |
| **View › Perspectives › Save As New** | Asks for a name and saves the current arrangement as a new perspective |
| **View › Perspectives › Edit/Load** | Opens the Perspectives window |
| **View › Perspectives › Auto Save** | When ticked, xLights saves the Sequencer tab's arrangement on this computer each time you close a sequence and restores it next time, whichever show folder you open |
| *(perspective names)* | Your saved perspectives (the first ten); the current one has a check mark. Choose one to load it |

**View › Windows › Perspectives** also opens the Perspectives window.

### The Perspectives Window

![The Perspectives window](images/sequencer/perspectives-window.png)

The window lists your perspectives; the current one is marked. Double-click a perspective to load it.

| Button | What it does |
|---|---|
| **+** | Adds a new perspective from the current arrangement |
| **-** | Deletes the selected perspective |
| **Rename** | Renames the selected perspective |
| **Save** | Saves the current arrangement into the selected perspective |

## Setting Up a Perspective

By default there are windows on the left of the sequencer grid (such as Model Preview, House Preview and Effect Settings) and along the top (such as Effects, Colors, Layer Blending and Layer Settings).

If you have a single monitor, close the windows you don't use often. If you have more than one display, drag windows onto the other screen and resize them; for example moving the House Preview and Colors windows away gives the sequencer grid much more room.

The next image shows one such arrangement: Layer Blending, Color and Layer Settings docked along the top, the Effect settings on the left beside the grid, and the Model Preview and House Preview windows closed to give the grid more room.

![A sequencer arrangement with Layer Blending, Color and Layer Settings along the top, Effect settings on the left and the preview windows closed](images/sequencer/perspective-example.png)

You can arrange the windows any way you like. When you are happy, save the arrangement with **View › Perspectives › Save Current** (or **Save As New** to keep it alongside your other perspectives). The perspective that was in use when you last saved the show is the one loaded the next time you open xLights.

> [!TIP]
> To open or close windows, use **View › Windows**. See [Windows](View-Windows).

> [!NOTE]
> If a perspective was saved with a second monitor that is no longer connected, use **View › Windows › Dock All** to bring floating windows back, or **Reset to Defaults** to start again from the default arrangement.

## See Also

- [Sequencer Windows](Sequencer-Tab-Windows)
- [View](Menus-View)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/sequencer/tabSequencer.cpp, src-ui-wx/sequencer/PerspectivesPanel.cpp, src-ui-wx/app-shell/TabSequence.cpp, src-ui-wx/xLightsMain.cpp); originally from manual chapters/chapter-five-menus/view/perspective-definition.md -->
