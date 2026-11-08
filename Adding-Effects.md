# Adding Effects

[Quick Start Guide](Quick-Start-Guide) › **Adding Effects**

An effect is placed on a model's row in the sequencer and plays for as long as it is stretched across the timeline. You can drop an effect on a model, or on a model group to play it across every model in the group.

![The Sequencer tab with a sequence open](images/sequencer/sequencer-tab-overview.png)

## Models and Groups in the Sequencer

Model groups have a group symbol after their name. Double-click a group's name to show the models in it (here *Arch1* under *Arches Group*); double-click again to hide them.

## Add an Effect to a Model

1. **Pick a timing track.** Click the circle to the left of the timing track's name (for example *Tempo (120 BPM)*). Its marks are drawn down through the grid, and effects snap to them.
2. **Drop an effect.** Drag the **Bars** icon from the **Effects** toolbar and drop it on the *Arch1* row. It fills the space between the two timing marks where you drop it.

   <!-- SCREENSHOT: images/quick-start/drop-bars-effect.png — Sequencer tab with a beat timing track active and a Bars effect just dropped on the Arch1 row between two marks, Effects toolbar visible above the grid (ShowFolderAI show, any song) -->

3. **Stretch it.** Drag either end of the effect to make it longer or shorter.
4. **Change its settings.** The selected effect's settings are in the **Effect Settings** window. For example, drag the Bars **Palette Rep** slider from 1 to 2 for more, thinner bars.

   ![Effect Settings for the Bars effect](images/effect-bars.png)

5. **Change its colours.** Pick different colours in the **Color** window. See [Changing Color Settings](Changing-Color-Settings).
6. **Play it.** Press **Space** to play and pause, or use the play, pause and stop buttons on the toolbar. The effect shows in the **Model Preview** and **House Preview** windows as the song plays.

> [!TIP]
> If a window such as Effect Settings, Color or House Preview is closed, open it again from **View › Windows**. See [Windows](Sequencer-Tab-Windows).

## Add an Effect to a Group

Drop another Bars effect on the *Arches Group* row instead of the model row and play the sequence again. On a group the effect is drawn across all the group's models together, so with several arches one set of bars spans them all instead of each arch getting its own. See [Model Groups](Model-Groups#default-layout-mode).

## Other Ways to Add Effects

- Select cells on a row and press the effect's key (for example **b** for Bars).
- Double-click an empty part of the grid to open the radial effect wheel.

See [Adding An Effect](Adding-An-Effect) and [Changing An Effect](Changing-An-Effect) for more, and [Built-in Effects](Built-in-Effects) for what each effect does.

Next: [Saving the Sequence](Saving-the-Sequence)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/sequencer/EffectsGrid.cpp, src-ui-wx/sequencer/RowHeading.cpp, src-ui-wx/app-shell/KeyBindings.cpp) and the Sequencer-Tab, Sequencer-Tab-Models, Adding-An-Effect, Timing-Tracks and Effect-Bars pages; originally from manual chapters/chapter-two-quick-start-guide/adding-effects.md -->
