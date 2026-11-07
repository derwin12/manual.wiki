# Moving Model/Objects

[Layout Tab](Layout-Tab) › **Moving Model/Objects**

## Moving Objects Around

For a single object, click it (it turns yellow) and, with the mouse button still held down, drag it.

![](images/manual/model.gif)

To move several objects together:

1. Hold **Ctrl** and click each object you want to move.
2. Drag one of the selected objects. All selected objects move together.

You can also hold **Shift** and drag a box around the objects to select them. In 3D mode a lasso (selection box) is shown while you Shift-drag, so you can see which models will be included.

Other ways to move and size:

| Action | How |
|---|---|
| Nudge | Arrow keys move the selected objects. Holding a key down moves them faster |
| Keep aspect ratio | Hold **Shift** while dragging a corner handle to resize in proportion |
| Move one member of a set | Hold **Alt** (Option on macOS) while dragging. See *Linking Models into Sets* below |
| Pan the view | **Alt**+drag on an empty part of the 2D preview. In 3D, **Shift** + scroll wheel or a two-finger touchpad drag |
| Undo | **Ctrl+Z** |

Locked models (red handles) cannot be moved. Use **Unlock** on the right-click menu first.

## Linking Models into Sets

Models can be linked into a **set** so they move as one. Once linked, dragging any member of the set moves all of its models together and keeps their positions relative to each other. This is useful for props made of several models, such as the parts of one physical prop.

<!-- SCREENSHOT: right-click menu on two selected models showing "Link as Set...", and the "Set" submenu on a member of a set -->

- Select two or more models, right-click and choose **Link as Set...**, then enter a name.
- Right-click a member of a set for the **Set** submenu:

| Item | What it does |
|---|---|
| **Add Selected to Set** | Adds the other selected models to this set |
| **Remove from Set** | Takes the selected model(s) out of the set |
| **Rename...** | Renames the set |
| **Manage...** | Opens **Manage Set**: the set's name and a filterable list where checked models are members |
| **Delete** | Removes the set (the models stay) |

The model's properties show **In Model Set** with the set's name.

> [!NOTE]
> A set that contains a locked model, or a model from the base show folder, cannot be moved, aligned or grounded as a whole. Unlock the model (or remove the base model from the set) first. Alt+drag still moves a single model.

## Bulk Edit Rotate

Select several models, right-click and choose **Bulk Edit** › **Rotate X**, **Rotate Y** or **Rotate Z** to rotate all of them around that axis. Models whose type cannot rotate around that axis are skipped, and xLights tells you which ones.

## Aligning Objects

Select several objects, right-click and choose **Align**. The other objects are lined up with the **primary** selected object - the one you selected first. Ctrl+click an already selected object to make it the primary one.

<!-- SCREENSHOT: Align submenu on several selected models in the 2D preview -->

| Menu | Items |
|---|---|
| **Align** | Top, Bottom, Left, Right, Horizontal Center, Vertical Center. In 3D also Front, Back, With Ground and Depth Center |
| **Distribute** | Horizontal, Vertical, and in 3D Depth - spaces the objects evenly |
| **Resize** | Match Width, Match Height, Match Size, and in 3D Match Depth - sizes the objects like the primary one |

You can also Shift-drag a box around the objects to select them before aligning.

Align, Distribute and Resize can be undone with **Ctrl+Z**. Models in a set move together with their set.

<!-- maintained-in-wiki: updated for xLights 2026.19 from source (src-ui-wx/layout/LayoutPanel.cpp); originally from manual chapters/chapter-four-tabs/moving-model-objects.md -->
