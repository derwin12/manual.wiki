# Layout Tab

![The Layout tab](images/layout/layout-tab.png)

The Layout tab is where you define the physical layout of your display.
Each prop in your yard is represented as a **Model** - a named group of pixels or channels.
The layout is saved in `xlights_rgbeffects.xml` in your [show folder](Show-Directory).

## What Is on the Tab

| Area | What it is for |
|---|---|
| **Model buttons** (top of the preview) | Click one, then click and drag on the preview to add that kind of model. Also **Download**, **Import Custom** and **Add Object** |
| **Preview** dropdown | Choose which preview you are editing. See [Layout Preview](Layout-Preview) |
| **Left panel** | Four pages: **Models**, **Groups**, **Controllers** and **3D Objects** (only in 3D mode) |
| **Properties pane** | Settings for whatever is selected. With nothing selected it shows **Background Properties** |
| **Bottom bar** | Show folder (see [Show Directory](Show-Directory)), **Save**, **3D** and **Overlap checks enabled** |

The **Controllers** page is where controllers are set up. It is described on [Controllers](Controllers-Tab).

## Adding a Model

1. Click a model button above the preview (hover over a button to see its name).
2. Click and drag on the preview to draw the model.
3. Set its name, controller and other settings in the properties pane. See [Model Settings](Model-Settings).

See [Models](Layout-Tab-Models) for the details.

## Model Types

| Button | Use case | Page |
|---|---|---|
| Arches | Arches | [Arches Model](Arches-Model) |
| Candy Canes | Candy canes | [Candy Cane Model](Candy-Cane-Model) |
| Channel Block | A block of single channels | [Channel Block Model](Channel-Block-Model) |
| Circle | Rings, wreaths | [Circle Model](Circle-Model) |
| Cube | 3D pixel cubes | [Cube Model](Cube-Model) |
| Custom | Any shape defined by pixel positions | [Custom Model](Custom-Model) |
| DMX | DMX fixtures (general, floods, moving heads, servos, skulls) | [DMX Model](DMX-Model) |
| Icicles | Icicle strings | [Icicles Model](Icicles-Model) |
| Image | A picture shown by the lights | [Image Model](Image-Model) |
| Label | A text label on the layout | [Label Model](Label-Model) |
| Matrix | LED panels, pixel grids | [Matrix Model](Matrix-Model) |
| Poly Line | Rooflines and outlines with several segments | [PolyLine Model](PolyLine-Model) |
| Single Line | Simple straight runs | [Single Line Model](Single-Line-Model) |
| Sphere | Pixel spheres / balls | [Sphere Model](Sphere-Model) |
| Spinner | Spinners | [Spinner Model](Spinner-Model) |
| Star | Stars, star toppers | [Star Model](Star-Model) |
| Tree | Mega trees and mini trees | [Tree Model](Tree-Model) |
| Window Frame | Window and door outlines | [Window Frame Model](Window-Frame-Model) |

## Assigning Channels

Each model needs a place on a controller.

- Set **Controller** to the controller that drives the model, then set its **Port**. xLights works out the start and end channels. This needs *Auto Layout Models* turned on for that controller.
- Or set **Controller** to *Use Start Channel* and type a **Start Channel**.
- The end channel is calculated from the node count.

See [Setting Start Channels](Setting-Start-Channels).

## Preview Window

The preview shows your layout in 2D, or in 3D when the **3D** box in the bottom bar is ticked.
The sequencer's **House Preview** window (**View** › **Windows** › **House Preview**) shows the same layout while you sequence.

## Model Groups

Group related models so you can put effects on the whole group at once.

1. Select the models (on the **Models** page or in the preview).
2. Right-click and choose **Create Group from Selections** (in the list) or **Create Group** (in the preview).

See [Model Groups](Model-Groups).

---

## In This Section

- [Layout](Layout-Tab-Layout)
- [Models](Layout-Tab-Models)
- [Download/Import Models](Download-Import-Models)
- [Model Groups](Model-Groups)
- [Objects](Layout-Tab-Objects)
- [Layout Preview](Layout-Preview)
- [Editing Layout Preview](Editing-Layout-Preview)
- [Moving Model/Objects](Moving-Model-Objects)
- [SubModels](Layout-Tab-SubModels)

## See Also
- [Controllers](Controllers-Tab)
- [Show Directory](Show-Directory)
- [Sequencer](Sequencer-Tab)
- [Arches](Arches)

<!-- maintained-in-wiki: updated for xLights 2026.19 from source (src-ui-wx/layout/LayoutPanel.cpp); originally from manual chapters/chapter-four-tabs/README.md -->
