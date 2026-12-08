# SubModels

[Layout Tab](Layout-Tab) › **SubModels**

A submodel is a part of a model that can be sequenced as if it were its own model. For example, you could define the horizontal and vertical sections of a window frame, or the arms of a snowflake.

Submodels appear in the sequencer and in groups as *ModelName/SubModelName*.

## Opening the SubModels Editor

Click the **...** on the model's **SubModels** setting (see [Model Settings](Model-Settings#faces-states-and-submodels)). This opens the **Model Definitions - *model name*** dialog, which has three tabs: **Faces**, **States** and **SubModels**. The model is shown on the right and is shared by all three tabs.

You can also double-click the model in the Layout preview (see [Layout › Double-Click on a Model](Layout-Tab-Layout#double-click-on-a-model)), or use the *SubModels* keyboard shortcut (see [Keyboard Shortcuts](Keyboard-Shortcuts)).

Click **OK** to keep your changes. **Cancel** asks before throwing changes away.

> [!NOTE]
> In a [live collaboration](Live-Collaboration#editing-the-layout-and-controllers) session, only one person at a time can have a model's submodels, faces or states open. Anyone else is told who is editing them.

![SubModels tab of the Model Definitions dialog](images/layout/model-definitions-submodels.png)

## The SubModels Tab

### Left Side

| Control | What it does |
|---|---|
| **Output to Lights** | Lights the selected nodes on your real display while you edit |
| **SubModels** list | The model's submodels. Select several with Shift or Ctrl/Cmd |
| Search box | Finds a submodel by name |
| **Add** | Adds a new submodel |
| **Delete** | Deletes the selected submodel(s) |
| **Copy** | Copies the selected submodel |
| **Action...** | Actions on the submodels (see below) |
| **Import...** | Import submodels (see below) |
| **Export...** | Export submodels (see below) |

Right-click the SubModels list for **Sort by Name**. With several submodels selected it also offers **Join** (combine them into a new submodel) and **Join Single Strand** (combine them into a new submodel with a single row). With one selected it offers **Split** (make a new submodel from each row, named *name-01*, *name-02*...).

### Right Side

**Name** is the submodel's name. Submodel names can contain `@`.

There are two kinds of submodel, chosen with the **Node Ranges** and **SubBuffer** tabs.

## Node Range SubModels

On the **Node Ranges** tab you list the nodes that make up the submodel. The model preview highlights the selected nodes.

![The SubModels tab with a singing tree's Big Mouth submodel selected: its node range is in the Node Ranges grid and those nodes are lit white in the model preview](images/layout/submodels-node-ranges.png)

| Control | What it does |
|---|---|
| **Buffer Style** | How the submodel's render buffer is built: *Default*, *Keep XY* or *Stacked Strands* |
| **Vertical Buffer Layout** | Rotates the render buffer 90 degrees |
| Grid | One row per line of the buffer. **Node Ranges** lists the nodes, **Node Count** and **Line Count** show the totals |
| **Reverse Nodes** | Reverses the order of the nodes |
| **Reverse Rows** | Reverses the order of the rows |
| **Add Row** / **Delete Row** | Add or remove a row |
| **^** / **v** | Move the selected row up or down |
| **Reverse Row** | Reverses the nodes in the selected row |
| **Sort Row** | Sorts the nodes in the selected row |
| **Draw Model** | Opens the node grid to draw the whole submodel (see below) |

Click a row header (*Top*, *Line 2*... *Bottom*) to highlight only that row's nodes. Click the **Node Ranges** column header to highlight the nodes of all rows.

The Node Ranges grid is the submodel's render buffer. A grid five rows high with five nodes per row creates a 5x5 render buffer.

![A 5x5 submodel on a 10x10 matrix: five rows of five nodes](images/layout/submodel-5x5-block.png)

Empty entries (commas with nothing between them) create empty spaces in the render buffer. The example below creates a 5x5 outline with a 3x3 "hole" in the middle.

![A 5x5 outline: empty entries leave a 3x3 hole](images/layout/submodel-5x5-outline.png)

### Selecting Nodes in the Preview

- Drag a box over the model preview to add those nodes to the selected row. Hold **Shift** while dragging to remove them instead.
- Double-click a node to add it to, or remove it from, the selected row.
- Click the pencil icon in the preview to choose a pencil size. With a pencil size on, dragging draws a freeform path and selects the nodes it passes over.

The pencil and drag selection are turned off when they cannot apply (nothing selected, or a SubBuffer submodel). Editing node ranges while **Node Animation** is playing stops the animation.

### Node Animation

**Node Animation** plays the submodel's nodes in order on the preview. **Speed** sets how fast it runs and **Trail** how many nodes stay lit behind it. Click **Play** to start and **Stop** to stop.

### Selecting Nodes on a Grid

Double-click a row (or its header) to pick that row's nodes on a grid of the model. **Draw Model** opens the same grid for every row of the submodel at once.

![The Select Nodes grid for the Big Mouth submodel, zoomed out to show the whole singing tree; the submodel's nodes are the shaded cells](images/layout/submodels-select-nodes.png)

| Control | What it does |
|---|---|
| **Select All** / **Select None** / **Invert** | Select all nodes, none, or swap selected and unselected |
| **From Model** | Selects nodes using the shape of a custom model file. For example, import a snowflake model to overlay it on a matrix |
| **Ordered Selection** | Click nodes one at a time in the order the buffer should use. Untick it to click-and-drag select |
| **Zoom +** / **-** | Make the grid bigger or smaller |
| **Output to Lights** | Lights the selected nodes on your display |

Hold **Ctrl**/**Cmd**, highlight cells and press **Ctrl+C** to copy them. **Ctrl+V** pastes. This data can also be copied to and from a spreadsheet.

### Node Grid Right-Click Menu

Right-click the Node Ranges grid for these tools. The first three apply to the row you clicked.

| Item | What it does |
|---|---|
| **Remove Duplicates** / **Suppress Duplicates** | In this row, remove nodes that appear more than once, or blank them |
| **Sort Strand Points Geometrically...** | Re-order this row's nodes by position |
| **Remove Duplicates All Left->Right** / **Top->Bottom** | Remove duplicate nodes across all rows |
| **Suppress Duplicates All Left->Right** / **Top->Bottom** | Blank duplicate nodes across all rows |
| **Uniform Row Length** / **- Pad Front** / **- Pad Rear** | Make all rows the same length |
| **Pivot Rows / Columns** | Swap rows and columns |
| **Geometrically Sort Points All Strands...** | Re-order every row's nodes by position |
| **Symmetrize (Rotational)** | See below |
| **Combine Strands** | Merge the submodel's rows into one. Greyed out unless the submodel has more than one row |
| **Expand All Strands** / **Compress All Strands** | Write ranges out node by node, or shorten them back to ranges |
| **Convert Blanks To Zeros** / **Convert Zeros To Empty** / **Remove Blanks/Zeros** | Tidy up empty entries |

#### Symmetrize (Rotational)

Symmetrize adds rotated copies of the selected submodel's rows, around the model's center, to the same submodel. It is handy for matching segments such as the arms of a snowflake or the points of a star.

It is offered on Custom models (and from xLights 2026.20 also on Circle, Star, Wreath and full-circle Spinner models), and is greyed out until the submodel has nodes. You choose:

* **Degree of Symmetry** - how many copies around the model.
* **Direction** - Clockwise or Counter-Clockwise.
* **Build Order** - *Top to Bottom* adds the new rows after the original; *Bottom to Top* the other way round.

These choices are remembered for next time. xLights may also ask whether to squarify the aspect ratio and whether there is a center node.

## SubBuffer SubModels

The **SubBuffer** tab selects an area of the model's render buffer instead of a list of nodes. This can be used to divide mega trees or matrices into slices for singing faces or separate effects.

![The SubBuffer tab with an area dragged out over the middle of the model; the nodes inside it are lit in the preview](images/layout/submodels-subbuffer.png)

## Action Menu

![SubModels Action menu](images/layout/submodels-action-menu.png)

| Item | What it does |
|---|---|
| **Generate Slices** | Creates a set of submodels automatically (see below) |
| **Add/Edit Aliases** | Edit the selected submodel's aliases |
| **Flip All SubModels Vertical** | Flips the rows of every submodel top to bottom |
| **Flip All SubModels Horizontial** | Flips the nodes in each row of every submodel left to right |
| **Shift All Nodes in All SubModels** | Shifts the node numbers of every submodel by an amount, for example 1->21, 100->120 |
| **Reverse All Nodes in All SubModels** | Reverses the node numbering of every submodel, for example 1->100, 100->1 |
| **Shift All Nodes in Selected SubModel** | Shifts the node numbers of the selected submodel only |

### Generate Slices

Enter a **Base Name**, a **Type** and a **Count**. The types are *Vertical Slices*, *Horizontal Slices*, *Segments 2 Wide*, *Segments 2 High*, *Segments 3 Wide*, *Segments 3 High* and *Nodes*. For example, *Vertical Slices* creates *Count* equal vertical slices.

![The Generate Slices dialog: Base Name, Type and Count](images/layout/submodels-generate-slices.png)

## Import Menu

| Item | What it does |
|---|---|
| **Import SubModels From Model** | Copies the submodels of another model in your layout. For example, if you have several mini trees, create the submodels on one tree and import them into the others. The model picker has a filter box |
| **Import SubModels From File** | Copies the submodels from an `.xmodel` file |
| **Import SubModels From Layout** | Copies submodels from a model in another show's `xlights_rgbeffects.xml` |
| **Import SubModels From Downloads** | Copies the submodels of a vendor model from the download catalog |
| **Import SubModels From State** | Creates submodels from one of this model's states |
| **Import SubModels From Face** | Creates submodels from one of this model's node-range faces |
| **Import Custom Model Overlay** | Matrix models only. Uses a custom model `.xmodel` file to create submodels from the X/Y positions of its nodes. The custom model must be smaller than the matrix. Its faces and states are also imported |
| **Import CSV as SubModel** | Creates a submodel from a CSV file |

If imported submodels have the same names as existing ones, xLights asks whether to override them all.

## Export Menu

| Item | What it does |
|---|---|
| **Export SubModels As CSV** | Saves all submodel definitions as a CSV file for a spreadsheet |
| **Export SubModel As xModel** | Saves the selected submodel as a Custom model `.xmodel` file. Only shown when one submodel is selected |
| **Export SubModels To Other Model(s)** | Copies these submodels to other models you pick |

## Elsewhere

- Expand a model in the Layout tab's Models list to see its submodels. Right-click a submodel in a group for **Add/Edit SubModel Alias**.
- [FPP Connect](FPP-Connect) model upload also sends submodels and model groups, so FPP 10 and later can run overlay effects on them.

> [!TIP]
> Scripts and AI assistants can create, rename and delete submodels, faces and states through [Automation](Automation), after you allow them. Each change is one step on the Layout tab's **Undo**.

<!-- maintained-in-wiki: updated for xLights 2026.22 from source (src-ui-wx/model/SubModelsPanel.cpp, src-ui-wx/layout/LayoutPanel.cpp, src-ui-wx/app-shell/Collaboration.cpp, ModelDefinitionsDialog.cpp, NodeSelectGrid.cpp, SubModelGenerateDialog.cpp, src-core/models/SubModelSymmetrize.cpp); originally from manual chapters/chapter-four-tabs/sub-models.md -->
