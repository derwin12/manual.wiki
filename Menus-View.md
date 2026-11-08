# View

[Menus](Menus) › **View**

## View

The View menu zooms the sequencer, shows and hides toolbars and windows, and saves and loads Perspectives (arrangements of windows).

| Item | What it does |
|---|---|
| **Zoom In** | Zooms in on the sequencer grid |
| **Zoom Out** | Zooms out of the sequencer grid |
| **Previews ›** | Shows or hides each extra layout preview (only when your layout has previews other than the default) |
| **Toolbars ›** | Shows or hides each toolbar, the AC toolbar and AC ramps, and resets the toolbars |
| **Perspectives ›** | Saves and loads arrangements of windows. See [Perspectives](View-Perspectives) |
| **Windows ›** | Shows or hides each window, and docks or resets them. See [Windows](View-Windows) |

<!-- SCREENSHOT: images/menus/view-toolbars-menu.png — View > Toolbars submenu opened, showing the toolbar list, AC Toolbar, Show AC Ramps and Reset Toolbars -->

### Zoom In and Zoom Out

Zoom in on the sequencer grid to fine-tune timing marks and effects, and zoom out to see more of the sequence. You can zoom with:

- **View › Zoom In** / **View › Zoom Out**;
- the **Zoom In** and **Zoom Out** buttons on the View toolbar;
- the **+** (plus) and **-** (minus) keys.

See [Timeline and Waveform](Timeline-and-Waveform) for more ways to zoom and scroll.

### Previews

If you have created extra previews on the Layout tab (for example one for a mega tree or for the back yard), each one is listed here; tick it to open that preview in its own window. With more than one, **Show All** opens or closes them all together. See [Layout Preview](Layout-Preview).

### Toolbars

**View › Toolbars** shows or hides each toolbar independently. Which toolbars are visible is remembered when you restart xLights.

| Item | Toolbar |
|---|---|
| **Main Toolbar** | Open Show Directory, New Sequence, Open Sequence, Save, Save As and Render All |
| **Play Toolbar** | Play, Pause, Stop, first/last frame, replay section, and **Output To Lights** |
| **Windows Toolbar** | Buttons that open the main windows (Effect Settings, Effect Colors, Layer Settings, Layer Blending, Model Preview, House Preview, Display Elements, Effects, Effects Assistant, Select Effects) |
| **Paste Toolbar** | **Paste By Time** and **Paste By Cell** |
| **View Toolbar** | **Zoom In**, **Zoom Out** and **Sequence Settings** |
| **Effects Toolbar** | An icon for each effect, to drag onto the grid |
| **Tools Toolbar** | Test, Check Sequence, Package Sequence, Batch Render, FPP Connect, Bulk Controller Upload and View Log |
| **AC Toolbar** | The AC Lights toolbar (see below) |
| **Show AC Ramps** | Draws On and Twinkle effects as ramps (see below) |
| **Reset Toolbars** | Puts every toolbar back in its default place the next time xLights starts |

> [!TIP]
> Once the Effects toolbar no longer fits on a smaller screen, choose which effects it shows, and their order, on the **Toolbars** page of [Preferences](File-Preferences). Right-click the Effects toolbar to jump straight there. The size of the effect icons is set with **Effect Icon Size** on the **View** page of Preferences.

#### AC Toolbar

![AC Lights Toolbar, disabled](images/manual/image-102.png)

The AC Lights toolbar lets you add On, Off, Shimmer, Twinkle and ramp effects in bulk by dragging across the grid, in a way similar to LOR. Its buttons are **Disable**, **Select**, **Off**, **On**, **Shimmer**, **Twinkle**, **Intensity**, **Ramp Up**, **Ramp Down**, **Ramp Up/Down**, **Fill**, **Cascade**, **Foreground** and **Background**.

![AC Lights Toolbar, enabled](images/manual/image-682.png)

Choose an effect (On in this example), then click and drag across the rows and time you want to fill.

![](images/manual/image-814.png)

The effects are placed in the selected area.

![](images/manual/image-917.png)

Hiding the AC toolbar also takes the sequencer out of AC mode.

#### Show AC Ramps

Shows the start and end intensity of On and Twinkle effects as ramps on the grid, similar to LOR.

![](images/manual/image-153.png)

### Perspectives

A perspective saves the position and size of your windows, so you can switch quickly between, say, a single-monitor and a dual-monitor arrangement. Perspectives cover both the Sequencer tab and the Layout tab's panels.

| Item | What it does |
|---|---|
| **Save Current** | Saves the current arrangement into the current perspective |
| **Save As New** | Saves it as a new perspective, asking for a name |
| **Edit/Load** | Opens the Perspectives window to load, add, rename or delete perspectives |
| **Auto Save** | Keeps the Sequencer tab's arrangement between sessions on this computer, independent of the show folder |
| *(perspective names)* | Your saved perspectives (up to ten are listed); the current one is ticked. Choose one to load it |

See [Perspectives](View-Perspectives).

### Windows

Shows or hides each of the Sequencer tab's windows (Display Elements, Model Preview, House Preview, Effect Settings, Colors and so on), and has **Suppress Dock**, **Perspectives**, **Dock All** and **Reset to Defaults**. See [Windows](View-Windows).

## In This Section

- [Windows](View-Windows)
- [Perspectives](View-Perspectives)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/xLightsMain.cpp, src-ui-wx/app-shell/TabSequence.cpp, src-ui-wx/sequencer/tabSequencer.cpp, src-ui-wx/app-shell/KeyBindings.cpp); originally from manual chapters/chapter-five-menus/view/README.md -->
