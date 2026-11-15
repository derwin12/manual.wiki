# Objects

[Layout Tab](Layout-Tab) › **Objects**

## 2D Background Image

The background of the layout (a photo of your house and yard, for example) is set in **Background Properties**. This pane shows when nothing is selected.

![Background Properties](images/layout/background-properties.png)

| Setting | Meaning |
|---|---|
| **Background Image** | Click to browse for the image file |
| **Fill** | Stretch the image to fill the preview |
| **Width** / **Height** | Size of the layout canvas (0 to 16384). Only shown on the *Default*, *All Models* and *Unassigned* previews |
| **Brightness** | Brightness of the image (0 to 100) |
| **Transparency** | How see-through the image is (0 to 100) |
| **2D Bounding Box** | Draw a green outline around the 2D layout canvas (see below) |
| **2D Grid** / **2D Grid Spacing** | Show a grid in 2D, and its spacing (5 to 200). See below |
| **X0 Is Center** | Put X = 0 in the middle of the layout instead of at the left |

The **2D Bounding Box** is a translucent green rectangle the size of the layout canvas (**Width** × **Height**). It starts at X = 0, or is centred on X = 0 when **X0 Is Center** is ticked. Use it to see where the edges of the 2D scene are, for example when lining models up with the background image. It is only a guide: it is drawn only in the Layout tab preview (not the House Preview), and models outside it still render normally.

The **2D Grid** draws evenly spaced lines across the whole preview window, behind the models, to help line them up by eye. Its colour is the **Gridlines** colour in [Preferences › Colors](Preferences-Colors). Models do not snap to it. It is not the same as the **Gridlines** 3D object described below, which has its own size, spacing and colour.

Each preview you create has its own background image, fill, brightness and transparency. See [Editing Layout Preview](Editing-Layout-Preview).

Click **Save** to save the layout.

## 3D Objects

3D objects are added with the **Add Object** button at the end of the model buttons. It is only enabled in 3D mode (tick **3D** at the bottom of the preview) on the *Default* preview. The objects are listed on the **3D Objects** page of the left panel, which is only shown in 3D mode.

![The Add Object menu](images/layout/add-object-menu.png)

| Object | Use |
|---|---|
| **Image** | A picture placed in 3D, for example on the ground or as the house backdrop |
| **Gridlines** | A grid to help align models |
| **Terrain** | A ground surface with an image and a grid, whose height can be shaped |
| **Mesh** | A 3D model of your house or other object, from an OBJ file |
| **Ruler** | Gives the layout real-world units. Only one ruler is allowed, so it leaves the menu once added |

Every object has an **Active** box and **Size/Location** settings like a model. Right-click an object on the 3D Objects page for **Delete**, and the base show folder options (see [Layout › Base Show Folder](Layout-Tab-Layout#base-show-folder)).

### Mesh

Meshes of your house or other objects can be added in 3D mode. OBJ files are supported. An OBJ file normally needs an MTL materials file next to it. It is best to put both files in your show folder.

| Setting | Meaning |
|---|---|
| **ObjFile** | The `.obj` file. Click the **...** button to choose it |
| **Brightness** | Brightness of the mesh (0 to 100) |
| **Mesh Only** | Draw the mesh as a wireframe instead of solid |

> [!NOTE]
> Material file names with spaces stop the materials working. When you pick an OBJ file that refers to such files, xLights offers to fix the OBJ file.

![](images/manual/image-1048.png)

### Gridlines

Grids help line up models. They can be moved and rotated like any object.

| Setting | Meaning |
|---|---|
| **Line Spacing** | Distance between grid lines |
| **Grid Width** / **Grid Height** | Size of the grid |
| **Grid Color** | Color of the lines |
| **Axis Lines** | Draw the center lines in axis colors |
| **Point To Front** | Draw an arrow in the middle of the grid pointing to the front |
| **Grid Spacing** | Read-only. The line spacing in real-world units, when the layout has a ruler |

![A Gridlines object selected in 3D mode, with its properties](images/layout/gridlines-object-3d.png)

### Image

Pictures can be placed in the 3D layout, for example on the ground or as the house backdrop. Set **Image** to the picture file, then set **Transparency** and **Brightness**.

![](images/manual/image-852.png)

### Terrain

| Setting | Meaning |
|---|---|
| **Image** / **Transparency** / **Brightness** | A picture drawn on the terrain |
| **Line Spacing** | Spacing of the terrain grid |
| **Terrain Width** / **Terrain depth** | Size of the terrain |
| **Grid Color**, **Hide Grid**, **Hide Image** | How the terrain is drawn |
| **Edit Terrain** / **Brush Size** | Tick **Edit Terrain** to raise and lower the terrain in the preview. **Brush Size** sets how many points around the one you drag are changed |
| **Terrain Spacing** | Read-only. The grid spacing in real-world units, when the layout has a ruler |

### Ruler

Add a ruler and set its length to a known real-world size. Models then show a **Dimensions** section with their real size (see [Model Settings](Model-Settings#dimensions)).

| Setting | Meaning |
|---|---|
| **Units** | Meters, Centimeters, Millimeters, Yards, Feet or Inches |
| **Real Length** | The real-world length of the ruler |

## FPP

The 3D object files are uploaded to FPP 10 and later for its 3D virtual display. See [FPP Connect](FPP-Connect).

<!-- maintained-in-wiki: updated for xLights 2026.19 from source (src-ui-wx/layout/LayoutPanel.cpp, src-ui-wx/layout/ViewObjectPanel.cpp, src-ui-wx/modelproperties/adapters/*ObjectPropertyAdapter.cpp, src-core/models/MeshObject.cpp, GridlinesObject.cpp); originally from manual chapters/chapter-four-tabs/objects.md -->
