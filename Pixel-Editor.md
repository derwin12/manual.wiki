# Pixel Editor

[Sequencer Tab](Sequencer-Tab) › **Pixel Editor**

## Pixel Editor (Matrix Drawing Tool)

The Pixel Editor lets you touch up a picture, or draw your own, one pixel at a time at the exact size of your model. It is part of the [Pictures](Effect-Pictures) effect.

Select a Pictures effect in the grid and open the **Effect Assist** window if it is not showing (**View › Windows › Effect Assist**, default key **Ctrl+F8**). The effect's picture is shown as a grid, one cell per pixel of the model.

![The Pixel Editor in the Effect Assist window for a Pictures effect on a 40 x 30 matrix after New Image: the pixel grid, the color area and swatches, the pencil, eraser, eyedropper and select tools, New/Load/Save Image, and the image and model sizes](images/sequencer/pixel-editor.png)

The right-hand side shows **Current Image:**, **Image Size:** and **Model Size:**.

To start from a blank picture, click **New Image**. The first time, xLights asks for a folder to store the sequence's image files (**Select Directory for storing image files for this sequence**); the new picture is the size of the model.

> [!NOTE]
> You can only draw on a single picture that fits the model. If the image is bigger than the model, or is an animated picture with several frames, use **Resize Image** first (or pick a smaller picture).

### Colors

Pick the drawing color with the color picker: click in the color area, or type values into the **H:**, **S:**, **B:** (hue, saturation, brightness) or **R:**, **G:**, **B:** (red, green, blue) boxes. The radio button beside each box chooses which value the color area controls.

The palette drop-down below loads saved palettes (choose **(Load)** to list them). The buttons beside it save the current colors as a palette, or delete a saved palette.

### Tools

| Tool | What it does |
|---|---|
| Pencil | Left-click or drag to paint pixels in the current color |
| Eraser | Click or drag to clear pixels |
| Eyedropper | Click a pixel to pick up its color |
| Select | Drag to select a rectangle of pixels, for copy and paste |

With the pencil, the right mouse button erases, so you can draw and erase without changing tools.

### Copy and Paste

1. Choose the select tool and drag a rectangle over the pixels you want.
2. Press **Ctrl+C** (**Cmd+C** on macOS) to copy them.
3. Drag the selection rectangle to where you want the copy.
4. Press **Ctrl+V** (**Cmd+V**) to paste.

Press **Esc**, or right-click the selection, to clear it. On Windows, **Ctrl+Insert** and **Shift+Insert** also copy and paste.

### Image Buttons

| Button | What it does |
|---|---|
| **New Image** | Starts a blank picture the size of the model |
| **Load Image** | Picks another picture for the effect from the sequence's media |
| **Save Image** | Saves your changes. A new picture is saved as Save As |
| **Save As Image** | Saves the picture under a new name |
| **Resize Image** | Resizes the picture: set **Width**, **Height** and a **Scaling Type** of **Normal**, **Bilinear**, **Bicubic**, **Box Average** or **Crop/Border** |

Pictures you draw are stored in the sequence as embedded images. When you save a new picture you are asked for a name; use `group/name` to organise images into groups. You can see and manage embedded images on the **Media** tab of [Sequence Settings](Sequence-Settings). Saving over a picture asks for confirmation if it would overwrite a file.

The house and model previews update when the picture is saved.

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/effectpanels/assist/PicturesAssistPanel.cpp, xlGridCanvasPictures.cpp, AssistPanel.cpp, src-ui-wx/media/ResizeImageDialog.cpp, src-ui-wx/color/xlColorPickerFields.cpp, app-shell/KeyBindings.cpp); originally from manual chapters/chapter-four-sequencer/pixel-editor.md -->
