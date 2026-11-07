# Matrix Model

[Layout Tab](Layout-Tab) › [Models](Layout-Tab-Models) › **Matrix Model**

The Matrix model is a flat rectangular grid of nodes: pixel matrices and panels, mega-matrices, and "curtains" of strings hung side by side. A new Matrix is 16 strings of 50 nodes, horizontal, starting at the top left.

![](images/manual/base648038b4f1a6b4b22f.png)

**Direction** is usually **Horizontal** (strings run across) or **Vertical** (strings run up and down). **# Strings** is the number of strings, typically the number of controller connections; **Nodes/String** is the number of nodes on each string; and **Strands/String** is how many rows (zig-zags) each string makes. For AC (single-colour) lights, **# Strings** is the number of channels and **Lights/String** the lights on each.

**Starting Location** is the corner where the matrix connects to the controller, that is, where node 1 is.

For example, a horizontal matrix of 16 strings x 50 pixels has 16 rows of 50 pixels:

![](images/manual/image-2-1.png)

Setting **Strands/String** to 2 folds each string once, giving 32 rows of 25 pixels:

![](images/manual/image-3-1-1.png)

**Alternate Nodes** hops every other node on the way out and fills the gaps on the way back, so each string starts and ends at the same edge:

![](images/manual/image-5-1.png)

With **Don't Zig Zag** ticked, every strand starts on the same side (bottom or left) and ends on the opposite side, instead of folding back at the ends.

![Properties of a Matrix model](images/layout/model-properties-matrix.png)

## Settings

These are the Matrix-specific settings. Name, start channel, controller connection, string type, dimming and the other settings shared by all models are described in [Model Settings](Model-Settings).

| Setting | Meaning |
| --- | --- |
| **Direction** | **Horizontal** or **Vertical**. |
| **Alternate Nodes** | Hops every other node out and back so a string starts and ends at the same edge. Greyed out when **Don't Zig Zag** is ticked. |
| **Don't Zig Zag** | Every strand runs the same way instead of folding back. Greyed out when **Alternate Nodes** is ticked. |
| **# Strings** | Number of strings, typically the number of controller connections the prop uses. For a horizontal virtual matrix this is also its height. 1-10000. |
| **Nodes/String** | Number of nodes on each string; for a horizontal virtual matrix, also its width. 1-10000. Labelled **Lights/String** for single-colour (single node) string types. |
| **Strands/String** | How many times each string zig-zags (rows per string). 1-2500. Must divide evenly into **Nodes/String**; the field turns red if it does not. |
| **Starting Location** | Where node 1 is: **Top Left**, **Top Right**, **Bottom Left**, **Bottom Right**. |

<!-- maintained-in-wiki: updated for xLights 2026.19 from source (src-ui-wx/modelproperties/adapters/MatrixPropertyAdapter.cpp, src-core/models/MatrixModel.cpp, src-core/models/ModelManager.cpp); originally from manual chapters/chapter-four-tabs/models/matrix-model.md -->
