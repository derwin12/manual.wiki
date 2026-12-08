# Layer Blending

[Sequencer Tab](Sequencer-Tab) › [Layers](Sequencer-Tab-Layers) › **Layer Blending**

## Layer Blending

The **Layer Blending** window sets how the selected effect's layer is mixed with the layers below it, and the effect's in and out transitions. Open it with the Layer Blending button on the Windows toolbar, **View › Windows › Layer Blending**, or **Ctrl+F4**.

![The Layer Blending window](images/sequencer/layer-blending-panel.png)

| Setting | Meaning |
|---|---|
| **Reset panel when changing effects** | When ticked (the default, and recommended), the panel goes back to its defaults each time you select or create an effect |
| **Suppress Effect Until Frame** | Hides the effect until this frame of the effect. Use it to "warm up" an effect and hide its first frames (default 0) |
| **Freeze Effect At Frame** | Stops the effect at this frame and holds it to the end of the effect (default 999999, never) |
| **Morph** | Cross-fades from this effect to the effect on the layer below over the length of the effect (see [Morph](#morph)) |
| Mix slider | 0-100. How much of the other layer is mixed in (see [Mix Slider](#mix-slider)) |
| Blend mode | How this layer combines with the layer below. The **?** button shows a summary of every mode |
| **Canvas** / **Layers ...** | See [Canvas](#canvas) |
| **In Transition** / **Out Transition** tabs | See [Transitions](#transitions) |

When setting a blend mode, the current layer is **Effect 1** and the layer below it is **Effect 2**.

> [!TIP]
> Put two effects on a model and step through the blend modes to see what they do. Seeing it is much easier than reading about it.

### Blend Modes

| Mode | Result |
|---|---|
| **Normal** | The same as *1 reveals 2* |
| **Effect 1** | Shows only Effect 1. Move the mix slider right to blend in some of Effect 2 |
| **Effect 2** | Shows only Effect 2. Move the mix slider right to blend in some of Effect 1 |
| **1 is Mask** | (Shadow) Effect 1 casts a shadow onto Effect 2 wherever an Effect 1 pixel is not black |
| **2 is Mask** | (Shadow) Effect 2 casts a shadow onto Effect 1 wherever an Effect 2 pixel is not black |
| **1 is Unmask** | Like *1 is True Unmask*, but colours are revealed with no fade; black becomes white |
| **2 is Unmask** | Like *2 is True Unmask*, but colours are revealed with no fade; black becomes white |
| **1 is True Unmask** | (Mask) Effect 2 only shows through where Effect 1 has a non-black pixel |
| **2 is True Unmask** | (Mask) Effect 1 only shows through where Effect 2 has a non-black pixel |
| **1 reveals 2** | (Superimpose) Effect 1 reveals Effect 2 |
| **2 reveals 1** | (Superimpose) Effect 2 reveals Effect 1 |
| **Shadow 1 on 2** | Takes brightness and saturation from Effect 1 and hue from Effect 2 |
| **Shadow 2 on 1** | Takes brightness and saturation from Effect 2 and hue from Effect 1 |
| **Layered** | Effect 1 only shows in the black areas of Effect 2 |
| **Average** | Adds the two effects and averages the sum |
| **Bottom-Top** | Split screen: Effect 1 on the bottom half of the model, Effect 2 on the top |
| **Left-Right** | Split screen: Effect 1 on the left half, Effect 2 on the right |
| **Highlight** | Shows Effect 1's colour where it has colour and Effect 2's colour elsewhere |
| **Highlight Vibrant** | Intensifies Effect 2's colour where Effect 1 has content, without affecting black or dark areas |
| **Additive** | Adds Effect 1's value to Effect 2's |
| **Subtractive** | Subtracts Effect 1's value from Effect 2's |
| **Brightness** | Multiplies each colour channel of the two layers and divides by 255 |
| **Max** | Takes the higher value of each channel from the two effects |
| **Min** | Takes the lower value of each channel from the two effects |

These images show some of the modes:

| ![](images/manual/pasted-image-0-7.png) | ![](images/manual/pasted-image-0-8.png) |
| --- | --- |
| ![](images/manual/pasted-image-0-9.png) | ![](images/manual/pasted-image-0-10.png) |
| ![](images/manual/pasted-image-0-38.png) | ![](images/manual/pasted-image-0-39.png) |
| ![](images/manual/pasted-image-0-13.png) | ![](images/manual/pasted-image-0-14.png) |
| ![](images/manual/pasted-image-0-17.png) | ![](images/manual/pasted-image-0-18.png) |
| ![](images/manual/pasted-image-0-16.png) | ![](images/manual/pasted-image-0-15.png) |

### Morph

This is not the Morph effect: it is a blending option that works with any two effects.

![The Morph checkbox on the Layer Blending panel](images/sequencer/layer-blending-morph.png)

With **Morph** ticked, Effect 1 gradually turns into Effect 2 over the length of the effect. At the start you see only Effect 1 and at the end only Effect 2; somewhere around the middle one morphs into the other.

### Mix Slider

The slider sets how much of each effect is in the combined result. Use it to add just a hint (or more) of one effect to another. Its padlock stops **Create Random Effects** from changing it.

![The Morph slider](images/sequencer/layer-blending-morph-slider.png)

## Transitions

Transitions smooth the change into and out of an effect - for example between song sections. Choose a transition on the **In Transition** tab (how the effect appears) and the **Out Transition** tab (how it disappears). A transition happens inside the effect's own time; it does not cross into the next effect.

| Setting | Meaning |
|---|---|
| Transition type | One of the 22 transitions below (default *Fade*) |
| **Time (s)** | How long the transition lasts, in seconds (type a value or pick 0.00-2.00). 0 means no transition |
| **Adjustment** | 0-100 (default 50), with a value curve button. What it does depends on the transition |
| **Reverse** | Reverses the direction, for transitions that have one |
| **Blur** | 0-25. Softens the edge of the transition |

**Adjustment**, **Reverse** and **Blur** are only enabled when the time is above 0 and the chosen transition uses them.

![Layer Blending scrolled to the Out Transition tab](images/sequencer/layer-blending-transition-tab.png)

> [!TIP]
> Transition settings carry over to the next effects you add while **Reset panel when changing effects** is unticked. Set the times back to 0 if you don't want every new effect to have them.

These transitions are common in video editing, and will look familiar to anyone who has watched TV in the past 20 years.

| Transition | Description |
|---|---|
| Blend | Fills the model with random square blocks until it is full (or removes them on the way out). **Adjustment** sets the block size |
| Blinds | Like turning the wand of vertical blinds. **Adjustment** sets how many blinds; **Reverse** sets the side they fill from |
| Blobs | The effect appears or disappears as random rounded shapes |
| Bow Tie | A wipe in a bow-tie shape. **Adjustment** sets the starting point (50 is the middle); **Reverse** flips the direction |
| Circle Explode | Like Square Explode, but with a circular edge |
| Circles | The effect appears or disappears through a grid of growing circles. **Adjustment** sets the grid size (2 to 8 circles across) |
| Circular Swirl | The effect appears or disappears with a rotating swirl |
| Clock | A clock hand sweeps around the centre of the model. **Adjustment** sets the start position; **Reverse** sweeps anticlockwise |
| Dissolve | The effect appears or disappears by adding or removing random pixels |
| Doorway | The effect starts or ends as a small box that grows or shrinks to fill the frame |
| Fade | The effect fades in or out |
| Fold | The effect folds onto itself like a piece of paper |
| From Middle | A curtain that opens from (or, with **Reverse**, closes to) the middle. **Adjustment** changes the angle |
| Pinwheel | Blades like a fan sweep the effect in or out. **Adjustment** sets the number of blades |
| Shatter | The image breaks into shards that fly apart |
| Slide Bars | 1-24 horizontal slices (set by **Adjustment**) fill in from opposite sides, interlacing until the model is full |
| Slide Checks | A checkerboard mask whose squares fill in. **Adjustment** sets the size; **Reverse** sets the direction |
| Square Explode | The effect is drawn from the middle outwards with square edges until the model is filled. **Reverse** starts from the outer edges |
| Star | A wipe in a star shape. **Adjustment** sets the number of points (40 for a four-pointed star, 50 for five ...) |
| Swap | The effect swings in or out in perspective, as if swapping places with the effect before it |
| Wipe | A line crosses the model. **Adjustment** sets the direction: 0 from the top, 25 from the left, 50 from the bottom, 75 from the right |
| Zoom | The effect starts large and shrinks into place |

**Blur** is available on Blend, Blinds, Blobs, Circle Explode, Clock, From Middle, Slide Bars, Slide Checks, Square Explode and Wipe.

An effect with an in transition shows a green bar on the grid, and one with an out transition a red bar. Where the two overlap the bar is yellow.

![](images/manual/image-1170.png)

## Canvas

![Canvas ticked, which enables the Layers... button](images/sequencer/layer-blending-canvas.png)

Normally each layer is drawn on its own blank buffer. With **Canvas** ticked, the effect draws on top of the layers below instead of on a blank buffer, so it can work with what they produced. Effects such as Warp and Kaleidoscope use this to change the layers beneath them.

### Canvas Layers

With Canvas ticked, click **Layers ...** to open **Choose canvas layers ...** and tick which layers (and, on a sequence with model blending, the **Model Blending** entry) are used as the canvas. Right-click the list for **Select All**, **Deselect All** and **Select Layers With Effects**. The first time you open it for an effect, every layer below is ticked.

![The Choose canvas layers ... dialog for a Warp effect on a six-layer group, with Layer 2 and Layer 3 ticked](images/sequencer/canvas-layers-dialog.png)

> [!TIP]
> Scripts and AI assistants can insert, delete and name layers and edit effects on them through [Automation](Automation).

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/sequencer/BlendingPanel.cpp, resources/effectmetadata/shared/Blending.json, src-ui-wx/sequencer/LayerSelectDialog.cpp, src-core/render/PixelBuffer.cpp); originally from manual chapters/chapter-four-sequencer/layers/layer-blending.md -->
