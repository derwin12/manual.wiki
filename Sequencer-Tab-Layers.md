# Layers

[Sequencer Tab](Sequencer-Tab) › **Layers**

## Layers

![A model group with six layers of effects](images/sequencer/layers-six-layers.png)

Layering effects lets you create looks that a single effect cannot. Each model can have many layers of effects, and each layer is blended with the layers below it, giving thousands of combinations within a single timing cell.

Layers on a model are like layers on a cake: each one adds something to the final result. Layers are often additive, but they can also be subtractive - masks can reveal only part of a layer. See [Layer Blending](Layer-Blending) for the blending options.

Think of a red Color Wash with a layer of Snowflakes on top. Normally you would get a red model with white snowflakes. Change the blending and you can instead have a black model where the snowflakes show red. Some effects, like Morph, can cover only part of a model, so with layers you can have several Morphs on a Mega Tree that interleave like fingers.

Two Spirals turning in opposite directions on a Mega Tree is another simple, striking combination.

### Adding and Removing Layers

Right-click the model's row heading:

| Item | What it does |
|---|---|
| **Insert Layer Above** | Adds an empty layer above the one you clicked (**Ctrl+Shift+I**) |
| **Insert Layer Below** | Adds an empty layer below it (**Ctrl+Shift+A**) |
| **Insert Multiple Layers Below** | Asks how many layers to add (1-100) |
| **Delete Layer** | Deletes the layer you clicked and its effects |
| **Delete Multiple Layers** | Choose several layers to delete |
| **Delete Unused Layers** | Removes layers with no effects |
| **Edit Layer Name** | Gives the layer a name, shown in the row heading |
| **Collapse All Layers** | Folds every model's layers back to one row, and collapses expanded timing tracks too |

![Layer items on the row heading menu of a model with six layers](images/sequencer/layer-menu.png)

A model with more than one layer shows a small triangle in its row heading; click it (or press **Ctrl+Shift+X**) to expand or collapse its layers.

When you paste multi-layer effects (or apply a multi-layer preset) xLights inserts the layers needed automatically.

### Strand, Node and SubModel Layers

Layers can also be added to strands, nodes and submodels. A Poly Line model, for example, treats each segment as a strand, so each segment can have its own layers.

Right-click the model's row heading and choose **Toggle Strands** (or Shift+double-click the heading) to show its strands, then right-click a strand's name and choose **Insert Layer Above** or **Insert Layer Below**.

![Right-click a strand (here Strand 1 of a Mega Tree) to insert layers on it](images/sequencer/layers-strand-menu.png)

Strand, node and submodel effects are drawn on top of the model-level effects.

### Render Order

Layers render from the bottom up, so the top layer is drawn last. See [Render All](Render-All#rendering-order).

## In This Section

- [Layer Blending](Layer-Blending)
- [Layer Settings](Layer-Settings)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/sequencer/RowHeading.cpp, src-ui-wx/app-shell/KeyBindings.cpp, src-ui-wx/sequencer/EffectsGrid.cpp); originally from manual chapters/chapter-four-sequencer/layers/README.md -->
