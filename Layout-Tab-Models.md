# Models

[Layout Tab](Layout-Tab) › **Models**

## Models

A model in xLights describes a single physical element of your display. Typically it is a common item such as an arch, a matrix, a straight line or a flood light, but it can also be a custom-made item such as a singing tree, a candy cane or a snowman.

It defines the type of lights (RGB, single channel, etc.), the number of channels, and the other details needed to render sequence data. Models are saved in the `xlights_rgbeffects.xml` file in the show directory and are used by every sequence.

> [!NOTE]
> A model is made up of one or more strands, and each strand is made up of one or more nodes.

### Adding Models

Above the preview is a row of model buttons. Hover over a button to see its name.

![Model buttons above the Layout preview](images/layout/add-model-toolbar.png)

| Button | What it does |
|---|---|
| Arches, Candy Canes, Channel Block, Circle, Cube, Custom, Icicles, Image, Label, Matrix, Poly Line, Single Line, Sphere, Spinner, Star, Tree, Window Frame | Draw a new model of that type |
| **DMX** | Opens a menu: General, Floodlight, Area Flood, Moving Head Adv, Moving Head, Servo, Servo 3D (3D mode only) and Skull |
| **Download** | Download a vendor model. See [Download/Import Models](Download-Import-Models) |
| **Import Custom** | Import an `.xmodel` file. See [Download/Import Models](Download-Import-Models) |
| **Add Object** | Add a 3D object. Only enabled in 3D mode on the Default preview. See [Objects](Layout-Tab-Objects) |

To add a model:

1. Click the model button once. It shows as pressed.
2. Click on the preview and drag. The model is drawn as you drag.
3. Release the mouse. The model is added to the Models list and its settings appear in the properties pane.

Click a model button twice to keep it selected, so you can draw several models of that type one after another. Press **Esc** to leave the drawing tool (for example after picking **Single Line** by mistake) without drawing anything.

Depending on the type of model, it has four, three or two handles.

In this image the candy canes have three handles. The bottom left (green) marks the start of the model, the bottom right (blue) marks the end, and the top center is used to rotate the model.

![Candy Canes with start, end and rotate handles](images/layout/candy-canes-handles.png)

If you cannot find a model after creating it, click its name in the Models list and it is highlighted in the preview.

A new model is added to the preview that is currently selected in the **Preview** dropdown (*All Models* adds it to *Default*).

Drag the middle of the model to move it. Drag the handles to size it.

When a two-point model (such as a Single Line) is level, a red line is drawn between its handles.

![](images/manual/base64553463e2a95197ce.png)

When it is exactly vertical, the line is drawn in the handle color.

![A vertical Single Line drawn in the handle color](images/layout/single-line-vertical.png)

In this image the Single Line model has two handles. The left one (green) marks the start of the model, the right one (blue) marks the end. The red line shows it is level.

![](images/manual/base649c5b2715ff00d1fb.png)

### Adding Several Models in a Row

Click a model button **twice**. It stays selected after each model is drawn, so you can draw one model after another (for example several roofline segments or several arches). Click the button again to stop.

> [!TIP]
> There are other ways to do both of these: use a **Poly Line** model for a roofline, or the **# Arches** setting of the Arches model.

### Model Settings

The properties pane on the left shows the new model's settings. These are default values. Change them to suit your prop (name, controller, number of nodes etc.).

See [Model Settings](Model-Settings).

Use the **Preview** setting to show the model in a different preview, or set it to *Unassigned* if it should not appear in any preview.

You can collapse or expand each section of the settings.

> [!NOTE]
> When you select a model in the list, its tooltip shows the controller and channel it maps to and its node count.

### Deleting Models

Select the model and press **Delete**. You can Shift-drag a box in the preview to select several models first.

You can also right-click the model in the Models list and choose **Delete Model** (or **Delete Models** when several are selected). Locked models cannot be deleted this way.

### Undo

**Ctrl+Z** undoes the last change, such as adding or moving a model. It can be repeated.

### Copy, Cut and Paste

Select a model, press **Ctrl+C** to copy it and **Ctrl+V** to paste. xLights picks a spot for the copy and only the new copy is selected. **Ctrl+X** cuts.

### Rename a Model

Click the **Name** in the properties pane and type a new name. Model groups that contain the model are updated to the new name.

> [!NOTE]
> The `@` character is removed from model names, because `@` is used for start channel references. Submodel, face and state names can contain `@`.

### Overlap Checks

When **Overlap checks enabled** (bottom of the preview) is ticked, selecting a model colors any other model whose channels overlap it. The overlap color is red by default and can be changed in [Preferences › Colors](Preferences-Colors).

## Right-Click Menu

Right-click a model in the preview or in the Models list. Some items only appear for certain model types or in 3D mode.

![Right-click menu on a model in the preview](images/layout/preview-model-right-click.png)

| Item | What it does |
|---|---|
| **Enter Segment Size** / **Add Point** / **Define Curve** / **Remove Curve** / **Delete Point** | Editing the points and segments of Poly Line and other multi-point models |
| **Correct Aspect Ratio** | Matrix models only. Resizes the model so its nodes are evenly spaced across and down |
| **Align With Ground** | 3D mode. Moves the model so its bottom sits on the ground |
| **Lock** / **Unlock** | Lock a model so it cannot be moved. Locked models have red handles |
| **Unlink from base show folder** / **Promote to Base Show Folder** | See [Layout › Base Show Folder](Layout-Tab-Layout#base-show-folder) |
| **Node Layout** | Shows the model's nodes with their string (s1, s2...) and node (n1, n2...) numbers. The grid can be zoomed from 10% to 300% or fitted to the window |
| **Wiring View** | Shows how to wire the model (see below) |
| **Wire to Closest Controller with Open Port** | Assigns the model to the nearest controller that has enough free pixel ports in a row for all its strings |
| **Export as Custom xLights Model** | Saves a built-in model type as a Custom model `.xmodel`. Use it if you wired a prop in a way the built-in type does not support |
| **Export as 3D Custom xLights Model** | Same, keeping depth, for models that support it |
| **Export xLights Model** | Saves the model as an `.xmodel` file. With several models selected, saves them all in one multi-model `.xmodel` (for example a servo prop and the pixels that follow it; see [Download/Import Models](Download-Import-Models#import-custom)) |
| **Export Faces/States/SubModels** | Copies this model's faces, states and submodels to other models you pick. It replaces what those models had and cannot be undone |
| **Add to Existing Groups** / **Remove from Existing Groups** / **Create Group** | Group membership. In the Models list these are **Add Selections to Existing Groups** and **Create Group from Selections** |
| **Flip Horizontal** / **Flip Vertical** | Mirror the model |
| **Swap Start/End** | Single Line and Poly Line. Swaps the start and end points |
| **Replace Model(s) With This Model...** | See [Layout › Replace Model](Layout-Tab-Layout#replace-model) |
| **Link as Set...** / **Set** | See [Moving Model/Objects](Moving-Model-Objects#linking-models-into-sets) |
| **Delete Model** | Models list only |
| **Make Start Channel Valid** / **Make Start Channel Not Overlapping** | Models list only. Shown when the model's start channel is invalid or overlaps another model |
| **Make All Start Channels Valid** / **Make All Start Channels Not Overlapping** | Models list only. Shown when any model has that problem |
| **Delete All Aliases** | Models list only. Removes aliases from all models, groups and submodels |

With more than one model selected the menu also has **Bulk Edit**, **Align**, **Distribute** and **Resize**. See [Moving Model/Objects](Moving-Model-Objects).

### Wiring View

Shows how to wire the model, based on its settings. Right-click the dialog to print it, export it (also as DXF), change the theme (Dark, Gray, Light), change the font size, rotate it, or switch between **Front** and **Rear** views.

![Wiring View of a candy cane with its right-click menu](images/layout/wiring-view-menu.png)

> [!WARNING]
> By default the Wiring View shows the **rear** of the model. Choose **Front** from the right-click menu to see the front.

## Bulk Edit

With several models selected, **Bulk Edit** sets one value on all of them:

| Item | Sets |
|---|---|
| **Active** / **Inactive** | Whether the models are active |
| **Controller Name** | The controller (only controllers with *Auto Layout Models* on are offered) |
| **Tag Color**, **Pixel Size**, **Pixel Style**, **Transparency**, **Black Transparency** | Appearance settings |
| **Shadow Model For** | The shadow model setting |
| **Edit Properties...** | The settings of the model type itself (for example **# Arches** and **Nodes Per Arch**). Only offered when two or more models of the same type are selected. See [Edit Properties](#edit-properties) |
| **Rotate X** / **Rotate Y** / **Rotate Z** | Rotation around one axis. Models that cannot rotate on that axis are skipped and listed |
| **Controller Port**, **Controller Port and Increment**, **Controller Protocol** | Controller connection |
| **Controller Smart Remote**, **Controller Smart Remote Type**, **Controller Direction**, **Controller Brightness**, **Controller Gamma**, **Controller Colour Order**, **Controller Start Null Nodes**, **Controller End Null Nodes**, **Controller Group Count** | Only when every selected model uses a pixel protocol |
| **Preview** | Which preview the models are in |
| **Dimming Curves** | Dimming curve |

### Edit Properties

Select two or more models of the same type (all Arches, or all Matrices, say), right-click and choose **Bulk Edit › Edit Properties...**. The **Edit Properties - *N* *type* Models** window lists the settings of that model type, filled in from one of the selected models.

Change the settings you want and click **OK**: each setting you changed is copied to every selected model. Settings you didn't touch keep each model's own value, so the models don't all become copies of one another. While the window is open, the layout shows the change on one model only. **Cancel** puts that model back.

> [!TIP]
> To change a common setting such as **Pixel Size** or **Controller Port** on models of different types, use the matching **Bulk Edit** item instead. **Edit Properties** only appears when every selected model is the same type.

## In This Section

- [Model Settings](Model-Settings)
- [Arches Model](Arches-Model)
- [Channel Block Model](Channel-Block-Model)
- [Candy Cane Model](Candy-Cane-Model)
- [Circle Model](Circle-Model)
- [Cube Model](Cube-Model)
- [Custom Model](Custom-Model)
- [DMX Model](DMX-Model)
- [DMX Fountain, Cold Spark, Flame, CO2 and Smoke Models](DMX-Effect-Models)
- [Image Model](Image-Model)
- [Icicles Model](Icicles-Model)
- [Label Model](Label-Model)
- [Matrix Model](Matrix-Model)
- [PolyLine Model](PolyLine-Model)
- [Single Line Model](Single-Line-Model)
- [Sphere Model](Sphere-Model)
- [Spinner Model](Spinner-Model)
- [Star Model](Star-Model)
- [Tree Model](Tree-Model)
- [Window Frame Model](Window-Frame-Model)
- [Wreath Model](Wreath-Model)

<!-- maintained-in-wiki: updated for xLights 2026.22 from source (src-ui-wx/layout/LayoutPanel.cpp, src-ui-wx/model/WiringDialog.cpp, src-ui-wx/modelproperties/BulkEditModelPropertiesDialog.cpp); originally from manual chapters/chapter-four-tabs/models/README.md -->
