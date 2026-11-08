# Adding An Effect

[Sequencer Tab](Sequencer-Tab) › **Adding An Effect**

## Adding an Effect

Drag an effect icon from the **Effects** toolbar and drop it on the row of the model you want it to play on. With a timing track active, the effect fills the space between the two timing marks where you drop it. Then drag either end of the effect to make it longer or shorter.

<!-- SCREENSHOT: images/sequencer/drag-effect-from-toolbar.png — the Effects toolbar above the grid with an effect icon (e.g. Bars) being dragged onto a model row between two timing marks of an active timing track -->

If no timing track is active you can still drop an effect; it is one second long.

Other ways to add effects:

- **Select cells and press a key.** Select one or more cells and press the effect's key binding (for example **b** for Bars, **f** for Fire, **o** for On). Key bindings are listed and edited under **File › Key bindings**. See [Keyboard Shortcuts](Keyboard-Shortcuts).
- **Create Random Effects.** Select cells, right-click and choose **Create Random Effects** (or press **Shift+R**). See [Changing An Effect](Changing-An-Effect#create-random-effects).
- **Effect Presets.** Apply a saved effect. See [Effect Presets](Effect-Presets).
- **Command Palette.** **Ctrl+Shift+K** (Cmd+Shift+K on macOS) can add any effect by name. See [Command Palette](Command-Palette).

Whatever effect is selected is shown in the **Effect Settings**, **Color**, **Layer Blending** and **Layer Settings** windows.

> [!TIP]
> If a window is closed, open it from **View › Windows** or the Windows toolbar. See [Windows](Sequencer-Tab-Windows).

### Radial Effect Wheel

Double-click an empty area of the grid and a wheel of effects appears around the cursor, built from your effect key bindings. Move out to the effect you want and click to drop it there. The centre of the wheel shows **Exit**; it turns red when you hover over it, and clicking it closes the wheel. The wheel is not shown when you double-click on a timing track.

![The radial effect wheel](images/sequencer/radial-effect-wheel.png)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/sequencer/EffectsGrid.cpp, src-ui-wx/sequencer/EffectWheelDialog.cpp, src-ui-wx/app-shell/KeyBindings.cpp, src-ui-wx/xLightsMain.cpp); originally from manual chapters/chapter-four-sequencer/adding-an-effect.md -->
