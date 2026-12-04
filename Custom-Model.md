# Custom Model

[Layout Tab](Layout-Tab) › [Models](Layout-Tab-Models) › **Custom Model**

A Custom model is a grid in which you type the node numbers where the lights sit on the real prop. Use it for anything that does not fit one of the built-in shapes: a snowman or reindeer outline, a singing face, a coro prop, a wire-frame, and so on. Most vendor props you download are custom models.

A new Custom model is created as a 5 x 5 grid. Draw it on the layout, rename it, then click the **...** button on **Model Data** to open the Custom Model editor.

![Properties of a Custom model](images/layout/model-properties-custom.png)

## Settings

These are the Custom-specific settings. Name, start channel, controller connection, string type, dimming and the other settings shared by all models are described in [Model Settings](Model-Settings).

| Setting | Meaning |
| --- | --- |
| **Model Data** | Click **...** to open the Custom Model editor (described below). |
| **# Strings** | Number of strings, typically the number of controller connections the prop uses. 1-100. |
| **Start Nodes** | Shown when **# Strings** is more than 1. One entry per string (**NodeStart1**, **NodeStart2**, ...) giving the node number where that string begins. |
| **Background Image** | An image shown behind the model, both in the editor and on the layout and House Preview. Image files: png, bmp, jpg, gif, jpeg, webp. |
| **Background Image Scale %** | Size of the image relative to the model, 100 = fit the model bounds. 10-500. |
| **Background Image Brightness %** | 0 = black, 100 = full brightness. 0-100. |
| **Background Image Transparency %** | 0 = fully opaque, 100 = invisible. Raise it so props or pixels placed behind the image show through. 0-100. |

## The Custom Model editor

![Custom Model editor](images/layout/custom-model-editor.png)

> [!NOTE]
> In a [live collaboration](Live-Collaboration#editing-the-layout-and-controllers) session, only one person at a time can have a model's Custom Model editor open. Anyone else is told who is editing it.

Set **Width** and **Height** (1-1000 each) to size the grid, then type a node number into each cell that has a light. **Depth** adds layers for a 3D custom model; each layer has its own numbered tab.

For example, a candy cane of 12 nodes fits a grid 4 columns wide and 10 rows high: nodes 1-9 go up the right-hand column, 10 and 11 in the middle of the top row, and 12 in column A, row 2, as shown above.

Editing tips:

* Select a cell and press **Delete** to clear it, or drag over several cells and press **Delete** to clear them all.
* **Ctrl+Z** undoes and **Ctrl+Y** redoes grid edits. **Cancel** closes the editor without saving any changes.
* Use the zoom buttons to zoom the grid in and out. Hold the middle mouse button and drag to pan around a grid larger than the window.
* To bring in a model laid out in a spreadsheet, copy the cells, select column A, row 1 in the grid, and click the paste button. ![](images/manual/paste-icon.jpg)
* **Show Duplicate Nodes** highlights cells that use the same node number.
* **Show wiring in model preview** draws the wiring path over the editor's preview.
* **Output to Lights** turns on the light for the node in the selected cell on your real display, so you can find which physical light a number belongs to.
* **Import From Controller** reads the layout from a discovered Twinkly controller.

Click **OK** to save the model.

### Right-click menu

Right-click in the grid for these tools: **Cut**, **Copy**, **Paste**, **Clear Cells**, **Find Node**, **Find Last Node**, **Horizontal Flip** / **Vertical Flip** (and **... Selected** versions), **Rotate 90**, **Rotate x**, **Reverse**, **Shift** (and **Shift Selected**), **Insert Prior**, **Compress**, **Trim Unused Space**, **Shrink Space - Max 10%** / **50%** / **99%**, **Expand to use Space** and **Convert to Single Node**. With a block of cells selected, **Number Selected** numbers them left to right, right to left, top to bottom or bottom to top. You can also create submodels straight from a row, column or layer (**Create SubModel From Row**, **Create Minimal SubModel From Row**, and the column/layer and "All" variants). On a model with depth, **Copy Layer Forward 1/All** and **Copy Layer Backward 1/All** copy the current layer to the next layer or to all following/preceding layers.

### Wiring View

Click **Wiring View** to see the nodes and wires as they would be installed. By default the view is drawn from the back of the prop, as if you are pushing the pixels in from behind. Right-click the wiring view to switch between **Front** and **Rear**, change the background (**Dark**, **Gray**, **Light**), change the font size, **Rotate 90**, and **Print** or **Export** the diagram. The **Text Size** slider sets the size of the node numbers, the **3D (drag to rotate)** box shows 3D models at their real depth, and the header shows **Total Nodes**. The dialog remembers its size and position.

![](images/manual/custom-candy-cane-wiring.jpg)

The following image is an example of a singing face custom model: a singing tree on a 76 x 78 grid, with the model drawn in the preview under the grid.

![The Custom Model editor open on a singing tree face model, 76 wide by 78 high](images/layout/custom-model-singing-tree.png)

## Building a model over a picture

Pick an image with **Background Image** in the property grid, or with **Browse** in the editor. The editor shows it behind the grid so you can type the node numbers where the pixels sit.

![The Custom Model editor with a picture of a candy cane as the Background Image](images/layout/custom-model-background-image.png)

The slider under **Background Image** dims the picture so the numbers stay readable, and the magnifier button next to it turns the picture on and off. The arrow buttons beside **Image offset (cells):** nudge the picture by whole cells, and the reset button sets the offset back to zero.

With **Auto Numbering** **Active**, clicking a cell fills it with the number in the **Channel** box. With **Auto Increment** also ticked, the number goes up by one after each click, which suits strings of pixels. You can change the **Channel** number at any time, for example to redo a cell you clicked by mistake.

![Auto Numbering: cells clicked along the cane are numbered 1 to 19](images/layout/custom-model-auto-numbering.png)

> [!TIP]
> Run **Check Sequence** to find custom models with skipped node numbers.

## Export and import

To share a custom model, or reuse it in another layout, right-click it on the layout and choose **Export xLights Model**. Custom models are saved as `.xmodel` files, and the export includes the model's faces, states and submodels, so they do not need to be redefined after importing.

To bring an `.xmodel` file into your layout, click the **Import Custom** button in the model bar, then click the layout where the model should go. You are asked for the file; `.xmodel`, LOR prop files (`.lff`, `.lpf`) and `.gdtf` fixture files are accepted. The model is placed where you clicked and can be moved and sized like any other model.

Other models can be converted to a custom model with right-click **Export as Custom xLights Model** (or **Export as 3D Custom xLights Model**) where the model type supports it.

> [!NOTE]
> [Generate Custom Model](Generate-Custom-Model) (Tools menu) can build a custom model for you by lighting each node in turn and filming the prop, including from a USB webcam.

<!-- maintained-in-wiki: updated for xLights 2026.22 from source (src-ui-wx/modelproperties/adapters/CustomPropertyAdapter.cpp, src-ui-wx/app-shell/Collaboration.cpp, src-ui-wx/model/CustomModelDialog.cpp, src-ui-wx/model/WiringDialog.cpp, src-core/models/CustomModel.cpp, src-ui-wx/layout/LayoutPanel.cpp); originally from manual chapters/chapter-four-tabs/models/custom-model.md -->
