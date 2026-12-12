# Layer Settings

[Sequencer Tab](Sequencer-Tab) › [Layers](Sequencer-Tab-Layers) › **Layer Settings**

## Layer Settings

The **Layer Settings** window controls the buffer the selected effect is drawn on: its layout, transformation, blur, sub-buffer and rotation/zoom. Open it with the Layer Settings button on the Windows toolbar, **View › Windows › Layer Settings**, or **Ctrl+F3**.

It has a **Reset panel when changing effects** checkbox at the top (ticked by default, and recommended) which puts the panel back to its defaults each time you select or create an effect, and two tabs: **Buffer** and **Roto-Zoom**.

## Buffer

![The Buffer tab of Layer Settings](images/sequencer/layer-settings-buffer.png)

| Setting | Meaning |
|---|---|
| **Render Style** | How the model or group is laid out as a buffer (see below) |
| **Buffer Stagger** | -100 to 0. Only for groups using *Horizontal Stack* or *Vertical Stack*: offsets each model in the stack to give a cascading look |
| **Camera** | For *Per Preview* and *Per Model Per Preview*: *2D* (default) or a saved 3D viewpoint to project the model through |
| **Transformation** | *None*, *Rotate CC 90*, *Rotate CW 90*, *Rotate 180*, *Flip Vertical*, *Flip Horizontal*, *Rotate CC 90 Flip Horizontal*, *Rotate CW 90 Flip Horizontal* |
| **Blur** | 1-15 (1 = no blur), with a value curve button |
| **Persistent** | Doesn't clear the buffer between frames |
| Sub-buffer | The area of the buffer the effect uses |

### Render Style

Every model has a *Default* buffer, which you can see in the model's node layout on the Layout tab. For arches, for example, the default buffer treats each arch as one line and stacks the arches on top of each other; for a star it is a square grid, so effects chase across the face of the star.

![Render Style choices for an Arch model](images/sequencer/render-style-arch.png)

The styles offered depend on the type of model.

![Render Style choices for a model group](images/sequencer/render-style-group.png)

**Models** offer:

| Render Style | Description |
|---|---|
| **Default** | The model's own buffer (or, for a group, the group's **Default Layout Mode**) |
| **Per Preview** | Renders the way the model is laid out in the preview |
| **Single Line** | All the strings end to end on a one-pixel-high line |
| **As Pixel** | The whole model as one pixel |

Some models add their own: Stars have *Layer Star*, Poly Lines have *Line Segments*, Custom and Cube models have stacked, overlaid and per-side styles (for example *Stacked X Horizontally*, *Overlaid Z*, *Unique X and Y X*, *Front Side*), DMX Servo and Servo 3D models have *Per Servo* (one pixel per servo, so pixel effects move the servos; see [DMX Model](DMX-Model#moving-servos-with-pixel-effects-per-servo)), and the DMX Fountain, Cold Spark, Flame, CO2 Jet and Smoke Machine models have *Per Head* (see [Per Head render style](DMX-Effect-Models#per-head-render-style)).

**Model groups** offer the model styles plus:

| Render Style | Description |
|---|---|
| **Horizontal Stack** | Places each model next to the others in a single row, aligned to the bottom |
| **Vertical Stack** | Places each model on top of the others in a single column, aligned to the left |
| **Horizontal Stack - Scaled** / **Vertical Stack - Scaled** | As above, with every model's buffer scaled to the same size |
| **Horizontal Per Model** | Each model's nodes form one row, and the models are stacked vertically |
| **Vertical Per Model** | Each model's nodes form one column, and the models are placed side by side |
| **Horizontal Per Model/Strand** | Each strand of each model forms one row |
| **Vertical Per Model/Strand** | Each strand of each model forms one column |
| **Overlay - Centered** | The models are laid on top of each other, centred |
| **Overlay - Scaled** | The models are laid on top of each other, scaled to the same size |
| **Single Line Model As A Pixel** | Each model is one pixel, placed in a single line |
| **Default Model As A Pixel** | Each model is one pixel, placed where the model is in the preview |
| **Per Model Default** | Renders the effect separately on each model, using each model's Default buffer |
| **Per Model Per Preview** | Renders separately on each model using Per Preview |
| **Per Model Single Line** | Renders separately on each model using Single Line |
| **Per Model Default Deep** | Like Per Model Default, but also goes inside groups within the group, so every individual model gets its own copy |
| **Per Model Vertical Per Strand** / **Per Model Horizontal Per Strand** | Renders separately on each model, one column or row per strand |

> [!TIP]
> A group whose **Default Layout Mode** is *Per Model Default* renders effects using the *Default* style per model automatically. See [Model Groups](Model-Groups#default-layout-mode).

### Transformation

Rotates the effect 90 degrees either way or 180 degrees, flips it horizontally or vertically, or rotates it 90 degrees either way and flips it horizontally (**Rotate CC 90 Flip Horizontal**, **Rotate CW 90 Flip Horizontal**).

![The Transformation choices](images/sequencer/layer-settings-transformation.png)

> [!NOTE]
> Some effects have their own settings to do similar things, but this is the standard way to flip or rotate an effect.

### Blur

Blur makes the colours less distinct, so edges between colours fade into each other. Increase it with the slider, or use a value curve.

![The Blur slider](images/sequencer/layer-settings-blur.png)

### Sub-Buffer

The sub-buffer limits the area of the model or group that the effect uses. This is different from masking: the whole effect is rendered into the smaller area, rather than part of it being covered up.

![The sub-buffer right-click menu](images/sequencer/sub-buffer-menu.png)

Drag the corner handles of the yellow dotted rectangle to change the area; for example, drag the bottom edge up to the middle to use only the top half. Double-click to go back to the full size. When a value curve is in use the handles turn red.

Right-click the box for:

| Item | What it does |
|---|---|
| **Full Buffer** | The whole buffer |
| **Halves** | **Left Half**, **Right Half**, **Top Half**, **Bottom Half** |
| **Thirds** | **Left Third**, **Middle Third**, **Right Third**, **Top Third**, **Center Third**, **Bottom Third** |
| **Quarters** | **Top Left**, **Top Right**, **Bottom Left**, **Bottom Right** |
| **Oversize** | Makes the buffer three times the size of the model (from -100% to 200%), so only the middle of the effect shows |
| **Edit** | Opens **Buffer Size** to type **Top**, **Left**, **Bottom**, **Right**, **X Center** and **Y Center**, each with a value curve, and to save or delete buffer presets |
| **Apply to selected effects** | Copies this sub-buffer to all the selected effects |

For example, drop a Fire effect on a whole-house group and pull the box in to the left side: the fire burns only on the left of the house. Another Fire, in a different colour, on another layer can cover the right side.

### Persistent

With **Persistent** ticked, the buffer is not cleared before each frame, so each frame is drawn on top of the last until overwritten. Drop a Balls or Fan effect on a model, set the blend mode to *Effect 1* and toggle Persistent to see the difference. A Chase looks very different too.

![The Persistent checkbox](images/sequencer/layer-settings-persistent.png)

The name comes from high-persistence oscilloscopes, where each trace stays on top of the earlier ones.

## Roto-Zoom

Roto-Zoom rotates the effect in 3D and zooms it.

![The Roto-Zoom tab of Layer Settings](images/sequencer/layer-settings-rotozoom.png)

| Setting | Meaning |
|---|---|
| **Preset** | Fills in the settings below for a common movement: *None - Reset*, *1 Rev CW*, *1 Rev CCW*, *Explode*, *Collapse*, *Explode + Spin CW*, *Shake*, *Spin CW Accelerate*. The dropdown goes back to blank afterwards |
| **Z Rotation** | Rotation in the plane of the model, 0-100 (100 is a full turn). Value curve available |
| **Z Rotations** | Number of full turns over the effect, 0-20. Value curve available |
| **Z Pivot Point X** / **Z Pivot Point Y** | The point the Z rotation turns around, as a percentage of the buffer (default 50, the centre). Value curves available |
| **Zoom** | 0-3.0x (default 1.0). Value curve available |
| **Zoom Quality** | 1-10 (default 1). Higher values sample more points, giving a smoother zoom at the cost of render time |
| **X Rotation** / **Y Rotation** | Tilts the effect around the X or Y axis, 0-360 degrees. Value curves available |
| **X Pivot Point** / **Y Pivot Point** | Where the X or Y rotation pivots (default 50). Value curves available |
| **Application Order** | The order the X, Y and Z rotations are applied: *X-Y-Z* (default), *X-Z-Y*, *Y-X-Z*, *Y-Z-X*, *Z-X-Y*, *Z-Y-X* |

> [!TIP]
> Choose the *None - Reset* preset to clear the Roto-Zoom settings before trying another combination, or when the rotation or zoom doesn't behave as you expect.

<!-- maintained-in-wiki: updated for xLights 2026.23 from source (src-core/models/DMX/ServoMotion.cpp, src-ui-wx/sequencer/BufferPanel.cpp, src-ui-wx/sequencer/SubBufferPanel.cpp, src-ui-wx/sequencer/BufferSizeDialog.cpp, resources/effectmetadata/shared/Buffer.json, src-core/models/Model.cpp, src-core/models/ModelGroup.cpp, src-core/render/PixelBuffer.cpp); originally from manual chapters/chapter-four-sequencer/layers/layer-settings.md -->
