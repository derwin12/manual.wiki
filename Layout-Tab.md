# Layout Tab

![Layout Tab](images/xlights-layout-tab.png)

The Layout tab is where you define the physical layout of your display.
Each prop in your yard is represented as a **Model** — a named group of pixels or channels.

## Adding a Model

1. Click the **Add Model** button (or right-click the canvas)
2. Choose a model type: Matrix, Arch, Star, Single Line, Custom, etc.
3. Draw the model on the canvas by clicking and dragging
4. Set its name, channel start, and controller in the properties panel on the left

## Model Types

| Model | Use Case |
|---|---|
| Single Line | Roofline, gutters, simple runs |
| Matrix | LED panels, pixel grids |
| Arch | Arches (see [[Arches]]) |
| Star | Star toppers, snowflakes |
| Spinner | Spinning props |
| Sphere | Pixel spheres / balls |
| Custom | Any shape defined by pixel coordinates |
| Model Group | Multiple models treated as one |

## Assigning Channels

Each model needs a **Start Channel** — the first DMX/pixel channel it uses.

- Set **Controller** to the controller that drives this model
- Set **Start Channel** (or use **Auto** to assign sequentially)
- The **End Channel** is calculated automatically from node count

## Preview Window

The canvas shows a 2D bird-eye view of your layout.
Use **View > House Preview** for a 3D rendered preview of your full yard.

## Model Groups

Group related models together so you can apply effects to the whole group at once.

1. Right-click the model list > **Add Group**
2. Drag models into the group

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
- [[Controllers-Tab]]
- [[Sequencer-Tab]]
- [[Arches]]

---
*Last updated: 2026-06-30*

<!-- manual-source: chapters/chapter-four-tabs/README.md @ 72771a0 (wiki text kept, sub-page list added) -->
