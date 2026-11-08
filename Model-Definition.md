# Model Definition

[Quick Start Guide](Quick-Start-Guide) › **Model Definition**

A **model** describes one prop in your display: what shape it is, how many pixels (nodes) it has, and which controller port it is plugged into. Models and model groups are defined once, on the Layout tab, and can then be used in all your sequences.

In this example we add an arch called *Arch1*. It is about 2.5 metres long and has 25 RGB pixels.

## Draw the Model

1. Click the **Layout** tab, and make sure the **Models** page is selected in the left panel.
2. Click the **Arches** button in the row of model buttons above the preview. Hover over a button to see its name.

   ![Model buttons above the Layout preview](images/layout/add-model-toolbar.png)

3. Click on the preview and drag. An arch is drawn as you drag. Release the mouse: a model called *Arches* is added to the Models list with default settings, and its settings appear in the **Model Properties** pane below.

## Set It Up

In **Model Properties**, click in the value column to change a setting, then press **Tab** or **Enter** to confirm it.

1. **Name**: type `Arch1`.
2. **Nodes Per Arch**: type `25`.
3. **Controller**: choose the controller you added (for example *Main Controller*). If you skipped the Controllers step, leave it as *No Controller* for now.
4. Under **Controller Connection**:
   1. **Port**: the controller output the arch is plugged into, for example `1`.
   2. **Protocol**: the pixel type, for example `ws2811`.
5. xLights works out the start and end channels from the controller and port. They are shown in the **Start Chan** and **End Chan** columns of the Models list.

![Model Properties of an Arches model](images/layout/model-properties-arches.png)

> [!TIP]
> If you plug a second model into the same port, set its **Model Chain** to the model it follows on that port (the first one stays at *Beginning*).

> [!NOTE]
> Only controllers with **Auto Layout Models** turned on appear in the **Controller** list. New controllers have it on.

## Place It on the Layout

- Drag the middle of the arch to move it, for example to where your arch stands in the background photo.
- Drag the handles to size and rotate it. The **green** handle marks the start of the model (where the data goes in) and the **blue** handle the end. When the two ends are level a red line is drawn between them.
- **Starting Location** (**Green Square** or **Blue Square**) chooses which end the wiring starts from.

## Save

Click **Save** at the bottom of the Layout tab. This saves the model and its position on the layout. The button is red while there are unsaved changes.

See [Models](Layout-Tab-Models), [Model Settings](Model-Settings) and [Arches Model](Arches-Model) for more, and [Layout Tab › Model Types](Layout-Tab#model-types) for the other kinds of model.

Next: [Model Group Definition](Model-Group-Definition)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/layout/LayoutPanel.cpp, src-ui-wx/modelproperties/adapters/ArchesPropertyAdapter.cpp, src-core/models/ModelManager.cpp, src-ui-wx/app-shell/TabSetup.cpp) and the Layout-Tab, Layout-Tab-Models, Model-Settings and Arches-Model pages; originally from manual chapters/chapter-two-quick-start-guide/model-definition.md -->
