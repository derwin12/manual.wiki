# Render All

[Sequencer Tab](Sequencer-Tab) › **Render All**

## Render All

**Render All** re-renders every effect in the sequence - effects created in xLights, effects brought in with **Import › Import Effects**, and data layers. Click the **Render All** button on the main toolbar. It has no default key, but you can bind the **RENDER_ALL** key binding under **File › Key bindings**.

![The Render All button on the main toolbar](images/sequencer/render-all-toolbar.png)

While Render All runs, a progress bar in the status bar shows how far it has got. Renders triggered by edits jump ahead of a running Render All, so the grid and preview still update promptly. Press **Escape** (the **CANCEL_RENDER** key binding) to cancel a render.

xLights renders in the background as you work, so you rarely need Render All. Use it after importing effects, changing models or groups on the Layout tab, or whenever the previews look out of date. Rendering a range of the song only: select it on the waveform, right-click and choose **Render Selected Region**. For several sequences use **Tools › Batch Render**. See [Rendering](Sequencer-Tab-Rendering).

### Rendering Order

Data layers render from the bottom up: the top layer is done last, like painting, where the last brush strokes end up on top.

![](images/manual/xlights-render-order.jpg)

Effect layers on a model also render from the bottom up: the bottom layer first, then the layer above it, until the top layer is rendered last.

The models themselves render top to bottom in the order of the **Master View**: the top model first, then the next one down, and so on.

This matters when several models or groups share the same channels, such as a whole-house group and the individual models in it. Unless **Allow Blending Between Models** is ticked in [Sequence Settings](Sequence-Settings), the last model to render wins on those channels.

> [!TIP]
> You can change the order of data layers, of the layers within a model, and of the models in the Master View.

> [!TIP]
> Put your large groups at the top of the Master View. Only the Master View sets the render order; your other views are for display only, so set the order in the Master View (with Display Elements) and use your other views for sequencing. See [Views](Sequencer-Tab-Views).

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/app-shell/TabSequence.cpp, src-ui-wx/xLightsMain.cpp, src-ui-wx/app-shell/KeyBindings.cpp, src-ui-wx/sequencer/Waveform.cpp, src-ui-wx/sequencer/SeqSettingsDialog.cpp); originally from manual chapters/chapter-four-sequencer/render-all.md -->
