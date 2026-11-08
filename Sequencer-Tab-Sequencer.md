# Sequencer

[Sequencer Tab](Sequencer-Tab) › **Sequencer**

## Sequencer

The sequencer is where most of your time is spent. Its main areas are:

![Timeline, waveform, row headings, timing tracks and the effects grid](images/sequencer/sequencer-main-areas.png)

| Area | What it is |
|---|---|
| **Timeline** | The time scale. Click or drag here to play from a point or a range. See [Timeline and Waveform](Timeline-and-Waveform) |
| **Waveform** | The audio. Select a range to play it; right-click for display filters |
| **Row headings** | Timing tracks first, then the models, groups, submodels and strands of the current view. Right-click for the layer, model, row and timing-track menus |
| **Effects grid** | One row per layer. Effects are drawn as bars with the effect's icon; transitions and fades show as coloured ramps |

Which models appear, and in what order, is set by the current view. See [Views](Sequencer-Tab-Views).

### Working in the Grid

| Action | Result |
|---|---|
| Click an effect | Selects it (a single click never resizes it) |
| Drag an effect's body | Moves it in time, or to another row. A ghost outline shows where it will land |
| Drag an effect's edge | Changes its start or end |
| **Shift** + drag an edge | Sets the fade in (left edge) or fade out (right edge) instead of resizing |
| **Shift** while moving | Holds the timing in place, so the effect only changes rows |
| **Alt** while moving | Copies instead of moving |
| **Ctrl** while dragging | Reverses the **Snap to Timing Marks** setting for this drag |
| Drag across empty cells | Selects a range of cells, or lassoes effects |
| Double-click an empty area | Opens the radial effect wheel (see [Adding An Effect](Adding-An-Effect#radial-effect-wheel)) and moves the play position there |
| Right-click | The grid menu (see [Changing An Effect](Changing-An-Effect#right-click-menu)) |

When a moved effect runs into another effect it stops against it, butting the two together, instead of jumping past. When several effects are dragged at once, only the ghosts that would collide turn red.

Snapping to timing marks is controlled by **Snap to Timing Marks** in **Preferences › Effects Grid**, and needs an active (ticked) timing track.

> [!TIP]
> Selecting an effect in the **Select Effects** window (**View › Windows › Select Effect**) scrolls the grid to show it. The results list there is sorted by time.

### Reordering Rows

Models and timing tracks can be reordered by dragging their row heading up or down to the position you want.

### Song Structure Regions

Song Structure Regions divide the timeline into named, coloured sections such as Intro, Verse and Chorus, with bulk actions per region. See [Song Structure Regions](Song-Structure-Regions).

### Graphics

The grid, waveform, previews and colour canvases are drawn with OpenGL by default. On Windows and Linux, **Preferences › Other › Preview graphics** can switch to the Vulkan backend (restart required); **Auto** picks Vulkan only when OpenGL would not be hardware accelerated.

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/sequencer/EffectsGrid.cpp, src-ui-wx/sequencer/RowHeading.cpp, src-ui-wx/sequencer/SelectPanel.cpp, src-ui-wx/preferences/EffectsGridSettingsPanel.cpp, src-ui-wx/preferences/OtherSettingsPanel.cpp); originally from manual chapters/chapter-four-sequencer/sequencer.md -->
