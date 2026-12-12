# Layout

[Layout Tab](Layout-Tab) › **Layout**

## Layout

![The Layout tab in 2D: the Mega Tree is selected in the Models list and the preview, and its Model Properties show below the list](images/layout/layout-tab-model-selected.png)

The Layout tab displays a full preview of your show and shows how all the models will appear. You can:

* Add new models or change existing ones.
* Create model groups and change them.
* Choose which preview (Default, All Models, Unassigned or your own) is shown.
* Set the background image.
* Move, size and rotate models and 3D objects.
* Check whether any models have overlapping channels.
* Review or change every setting of a model.
* Create extra previews and assign models to them.
* Connect models to controller ports and set start channels.
* Set up controllers on the **Controllers** page (see [Controllers](Controllers-Tab)).

## Parts of the Tab

### Left Panel Pages

| Page | What it shows |
|---|---|
| **Models** | Every model in the current preview, with a filter box. Expand a model to see its submodels |
| **Groups** | Every model group in the current preview, with its own filter box. Selecting a group opens the group editor below. See [Model Groups](Model-Groups) |
| **Controllers** | Your controllers and their ports. See [Controllers](Controllers-Tab) |
| **3D Objects** | Images, meshes, grids, terrain and the ruler. Only shown when **3D** is ticked. See [Objects](Layout-Tab-Objects) |

> [!NOTE]
> Before xLights 2026.14 models and groups shared one list, and controllers had their own tab.

### Model List Columns

The Models and Groups lists have **Start Chan**, **End Chan** and **Ctrlr Conn** (controller connection) columns.

- Click a column header to sort by it. Drag a header to change the column order.
- Right-click a column header to show or hide columns.
- Each model shows a tag color, and hovering over a selected model shows its controller mapping and node count.

### Bottom Bar

| Control | What it does |
|---|---|
| Folder button / **Show:** label | Opens the **Directories** dialog. See [Show Directory](Show-Directory) |
| **Save** | Saves the layout and the controllers. It turns red when there are unsaved changes |
| **3D** | Switches the preview between 2D and 3D |
| **Overlap checks enabled** | When ticked, selecting a model colors any model whose channels overlap it (red by default) |

> [!NOTE]
> In a show folder shared with other people or computers, **Save** asks before replacing layout or controller changes someone else saved, and can merge them with yours; their saved changes are also brought into the open layout while you work. A sequence saved before models were renamed here opens with its rows renamed to match. See [Shared Show Folders](Shared-Show-Folders).

The colors used in the preview (selected, overlap, not on controller, *Model Picked In Visualiser*) are set in [Preferences › Colors](Preferences-Colors).

## Filter the Model List

The filter box above the Models list (and the one above the Groups list) narrows a long list.

- Words can be in any order and separators are optional.
- `*` and `?` are wildcards.
- `/pattern/` is a regular expression.

![Models page filtered to one model](images/layout/filtered-models.png)

## Docking and Floating Panels

The model list and the properties pane are dockable panels. Drag a panel's title bar to float it as its own window, for example on a second monitor. The list can be docked above or below the properties pane.

[Perspectives](View-Perspectives) also save the Layout tab's panel arrangement, including panels floated onto a second monitor.

## Preview Right-Click Menu

Right-click an empty part of the preview for these items. With models selected, model items are added - see [Models](Layout-Tab-Models) and [Moving Model/Objects](Moving-Model-Objects).

| Item | What it does |
|---|---|
| **Delete this Preview** / **Rename this Preview** | Only for previews you created. See [Editing Layout Preview](Editing-Layout-Preview) |
| **Save Layout Image** | Saves the preview as a JPG or PNG file |
| **Print Layout Image...** | Opens the **Print Layout** dialog (below) |
| **Import Previews/Models/Groups/Viewpoints** | Imports previews, models, groups and viewpoints from another show's `xlights_rgbeffects.xml`. See [Download/Import Models](Download-Import-Models) |
| **Import LOR S5 Models/Groups** | Imports models and groups from a Light-O-Rama S5 preview |
| **Export Layout As DXF** | Saves the layout as a DXF drawing |
| **Reset** | Resets the view |
| **Set Current ViewPoint as Default** / **Restore Default ViewPoint** | Store or go back to the default camera position |
| **Save Current ViewPoint** | Saves the camera position under a name. Saved 2D and 3D viewpoints appear under **Load ViewPoint** and **Delete ViewPoint** |
| **Show Models Not On Controller** | Controllers page only. Highlights every model with no controller |

### Print Layout

**Print Layout Image...** opens a print preview.

![Print Layout dialog](images/layout/print-layout.png)

| Setting | Meaning |
|---|---|
| **Preview** | A single preview, or *All Models* for the whole layout |
| **Resolution** / **Width** / **Height** | Size of the image that is rendered for printing. Choose *Custom* to type a size |
| **Show Names** | Print each model's name on it |
| **Show Start Channel** | Print each model's start channel or controller connection |
| **Label Size** / **Label Color** | Size and color of those labels |
| **Invert Colors For Printing** | Inverts the image's colors before printing |

Click **Print...** to print.

> [!NOTE]
> Since 2026.16 the **Show Names** and **Show Start Channel** options are only in this dialog. Earlier versions had them as checkboxes on the Layout tab.

## Replace Model

Right-click a model and choose **Replace Model(s) With This Model...** to replace other models with a copy of this one. The copies take the old models' names, so groups and sequences keep working.

![Replace Model(s) With dialog](images/layout/replace-models.png)

| Option | Meaning |
|---|---|
| **Filter** / model checkboxes | Tick the models to replace. The header box selects or clears all visible models. Models linked from the base show folder cannot be replaced |
| **Keep each target's start channel and controller settings** | On by default |
| **Keep each target's submodels** | Keep the replaced models' submodels |
| **Keep each target's position and size** | On by default |
| **Model Groups** | *Do not change* the groups, *Replace* the replaced model's direct groups with this model's groups, or *Merge* this model's groups into them. Groups inherited through a subgroup, and groups from the base show folder, are left alone |

## Base Show Folder

When a base show folder is set (see [Show Directory](Show-Directory)), right-click menus on models, groups, 3D objects and controllers have:

- **Promote to Base Show Folder** - copies the item (and what it depends on) into the base show folder and links it.
- **Unlink from base show folder** - makes a linked item a normal item of this show.

Items from the base show folder cannot be edited in the properties pane.

## Double-Click on a Model

By default, double-clicking a model in the preview opens the **Model Definitions** dialog (Faces, States and SubModels). The **Double-click on layout opens** setting in **Preferences** › **Other** can change this to *Unassigned* (do nothing).

## Moving Around in 3D

In 3D mode, **Shift** + scroll wheel, or a two-finger touchpad drag, pans the view.

> [!TIP]
> Scripts and AI assistants can place, size and rotate models and view objects, and take pictures of the layout from the front, a 3D camera or any angle, through [Automation](Automation). Each change is one step on the Layout tab's **Undo**.

> [!NOTE]
> During a [live collaboration](Live-Collaboration#editing-the-layout-and-controllers) session, everyone who is an editor (on a computer or iPad) can change the layout as well as the sequence. Changes reach everyone as they are made, and only the host can save them.

<!-- maintained-in-wiki: updated for xLights 2026.23 from source (README.txt, src-ui-wx/layout/LayoutPanel.cpp, app-shell/TabSequence.cpp, LayoutPrintPreviewDialog.cpp, ReplaceModelDialog.h, shared/utils/TreeListColumnVisibility.cpp); originally from manual chapters/chapter-four-tabs/layout.md -->
