# Colors

[Menus](Menus) › [File](Menus-File) › [Preferences](File-Preferences) › **Colors**

The **Colors** page sets the colours xLights uses to draw the sequencer and the Layout tab. Click a colour button to change it. The colours are grouped into three boxes: **Timing Tracks**, **Effect Grid** and **Layout Tab**. Colour sets can be saved and shared as theme files.

<!-- SCREENSHOT: images/menus/preferences-colors.png — File > Preferences > Colors on Windows, showing the Timing Tracks, Effect Grid and Layout Tab boxes and the Import/Export/Reset Defaults buttons -->

## Timing Tracks

| Setting | Meaning |
|---|---|
| **Timing 1** to **Timing 5** | Colours used for timing tracks in the sequencer. Each timing track takes the next colour in turn |

## Effect Grid

| Setting | Meaning |
|---|---|
| **Timings** | Timing mark lines |
| **Effects** | The outline of effects on the grid |
| **Effect Selected** | Selected effects |
| **Reference Effect** | The effect currently shown in the Effect Settings panel |
| **RowHeader** | Row heading background |
| **RowHeader Text** | Row heading text |
| **Row Header Selected** | The selected row's heading |
| **Dashed Select** | The selection rectangle you drag with the mouse |
| **Gridlines** | Lines between rows and columns |
| **Labels** | Timing mark label background |
| **Label Outline** | Timing mark label outline |
| **Phrases** | Singing face phrase background |
| **Words** | Singing face word background |
| **Phonemes** | Singing face phoneme background |
| **Fixed Timings** | Timing tracks that can't be edited (fixed interval tracks) |
| **Locked Effects** | Locked effects |
| **Selected Locked Effects** | Locked effects that are selected |
| **Locked Reference Effect** | A locked effect shown in the Effect Settings panel |
| **Disabled Effects** | Effects whose rendering is disabled |
| **Selected Disabled Effects** | Disabled effects that are selected |
| **Disabled Reference Effect** | A disabled effect shown in the Effect Settings panel |
| **Waveform** | The audio waveform |
| **Waveform Background** | Behind the waveform |
| **Waveform Selected** | The selected time range on the waveform |
| **Waveform Selected Effect** | Markers on the waveform showing the selected effect's start and end |
| **Waveform Mouse Marker** | The line on the waveform following the mouse |

## Layout Tab

| Setting | Meaning |
|---|---|
| **Model Default** | Models in the Layout preview |
| **Model Selected** | Selected models |
| **Model Overlap** | Other models whose channels overlap the selected model's (shown when overlap checking is on) |
| **Model Not On Controller** | Models not assigned to a controller |
| **Model Picked In Visualiser** | The model picked in the [Controller Visualiser](Controller-Visualizer), highlighted in the Layout preview |
| **Dashed Select** | The selection rectangle you drag with the mouse |
| **Unselected Text** | In the Import Effects mapping lists, the text of sources that are already mapped. Black means use the built-in grey |
| **Highlighted Text** | In the Import Effects mapping lists, the text of model groups. Black means use the built-in blue |

## Buttons

| Button | What it does |
|---|---|
| **Suppress Dark Mode** | *Windows only.* Use light colours even when Windows is set to dark mode |
| **Import** | Load colours from a theme file (`.xtheme`) |
| **Export** | Save the current colours as a theme file (`.xtheme`) to share or use on another computer |
| **Reset Defaults** | Put every colour back to the xLights default |

Click **OK** to keep your changes or **Cancel** to discard them.

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/preferences/ColorManagerSettingsPanel.cpp, src-ui-wx/color/ColorManager.h); originally from manual chapters/chapter-five-menus/file/settings/color-manager.md -->
