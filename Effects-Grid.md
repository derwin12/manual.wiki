# Effects Grid

[Menus](Menus) › [File](Menus-File) › [Preferences](File-Preferences) › **Effects Grid**

The **Effects Grid** page controls how the sequencer grid looks and behaves.

| Setting | Meaning |
|---|---|
| **Spacing** | Height of each row in the grid: **Extra Small**, **Small**, **Medium**, **Large** or **Extra Large** |
| **Effect Backgrounds** | Draw a picture of what the effect looks like behind most effects on the grid, instead of only the effect icon (see below) |
| **Node Values** | Show the rendered colours on node rows when a model is expanded down to its nodes (see below) |
| **Group Effect Indicator** | Row headings of models with effects have a bar at their right-hand edge. With this ticked, a model group's heading also gets the bar when one of its models that isn't shown in the current view has effects |
| **Snap to Timing Marks** | When you move or resize an effect, snap its start and end to a nearby timing mark |
| **Double Click Mode** | What double-clicking a timing mark does: **Edit Text** or **Play Timing** (see below) |
| **Small Waveform** | Reduce the height of the waveform, for smaller screens |
| **Display Transition Marks** | Draw bars on effects that have fade in / fade out or other transitions |
| **Hide Color Update Warning** | Don't ask "Are you sure you want to change the colours on all selected effects?" when you change the palette with several effects selected |
| **Show Alternate Timing Format** | Show sequencer times in seconds and milliseconds |
| **Bell on render completion or error** | Play a bell sound when a render finishes or fails |
| **Paste As** | How copied effects are pasted: **Relative** or **Layers** (see below) |

## Effect Backgrounds

When an effect such as Morph or Color Wash spans a few seconds, the grid can show how its colours change over time, rather than just the generic effect icon. Untick **Effect Backgrounds** to show only the icons. Not every effect draws a background.

## Node Values

When you expand a model down to its strands and nodes, **Node Values** fills each node's row with the colours it is actually lit. Turning it off makes the grid faster to draw, which helps on large shows where you sequence mostly at the model level. You can turn it back on whenever you need it.

## Double Click Mode

| Choice | Meaning |
|---|---|
| **Edit Text** | Double-clicking a timing mark opens the label editor, for entering lyrics for singing faces or the states for a State effect |
| **Play Timing** | Double-clicking a timing mark plays the sequence for just that mark's interval |

Hold **Shift** while you double-click to get the other behaviour.

## Paste As

| Choice | Meaning |
|---|---|
| **Relative** | Paste the copied effects at the selected position |
| **Layers** | Paste keeping the layer structure of the copied effects |

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/preferences/EffectsGridSettingsPanel.cpp); originally from manual chapters/chapter-five-menus/file/settings/effects-grid.md -->
