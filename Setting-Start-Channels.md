# Setting Start Channels

[Layout Tab](Layout-Tab) › [Models](Layout-Tab-Models) › [Model Settings](Model-Settings) › **Setting Start Channels**

## Automatic Start Channels

If **Auto Layout Models** is turned on for a controller (see [Controller Settings](Controllers-Settings)), xLights calculates the start and end channels of the models on it from their controller port.

<!-- SCREENSHOT: model properties pane with Controller set to a controller name, and Port, Protocol and Model Chain filled in -->

1. Set **Controller** to the controller the model connects to.
2. In **Controller Connection**, set the **Port** and **Protocol**.
3. If several models share one port, set **Model Chain** on each model to set their order on the port: *Beginning* for the first model, then each other model chained after the one before it.

> [!TIP]
> Right-click a model and choose **Wire to Closest Controller with Open Port** to have xLights pick the nearest controller with enough free pixel ports in a row for all the model's strings.

The **Controllers** page of the Layout tab and the [Visualizer](Controller-Visualizer) show which models are on each port.

## Manually Changing the Start Channel

1. Set **Controller** to *Use Start Channel*.
2. Click in the **Start Channel** cell, then click the **...** button to open the **Start Channel** dialog.

<!-- SCREENSHOT: Start Channel dialog with the Offset From options (None (Absolute), Universe Number, End of Model, Start of Model, Controller) -->

**Start Channel** is the channel number, counted from the place chosen under **Offset From**.

| Offset From | How the start channel is worked out | Stored as |
|---|---|---|
| **None (Absolute)** | The start channel is the absolute channel number | `1201` |
| **Universe Number** | Counted from the start of a universe. Choose an IP address and universe | `#11:1` or `#192.168.1.50:11:1` |
| **End of Model** | Counted from the end of another model | `>Arches:1` |
| **Start of Model** | Counted from the start of another model | `@Arches:1` |
| **Controller** | Counted from the start of a controller's channels | `!MyController:1` |

### Universe Number

The start channel is counted from the first channel of the chosen universe.

For example, if one controller has universes 10 through 14, each with 510 channels, a model with Start Channel *1* and universe *11* starts at absolute channel 511 (the first channel of universe 11).

The IP address *ANY* means the universe is found on whichever controller has it. This is the recommended setting. Choose a specific IP address only if the same universe number is used on more than one controller.

### End of Model / Start of Model

Choose the other model from the list. **From this preview only** (ticked by default) limits the list to models in the same preview.

This works well if your models do not change much, as the channel numbers are worked out automatically. If you delete a model that others are chained to, the chain breaks. xLights warns you about this.

### Controller

The start channel is counted from the first channel of the chosen controller on the Controllers page. This option works well for P5 or P10 panels running on an FPP controller.

> [!TIP]
> The Models list right-click menu has **Make Start Channel Valid**, **Make Start Channel Not Overlapping** and the "All" versions when a model's start channel is invalid or overlaps another model.

<!-- maintained-in-wiki: updated for xLights 2026.19 from source (src-ui-wx/model/StartChannelDialog.cpp, src-ui-wx/modelproperties/ModelPropertyAdapter.cpp); originally from manual chapters/chapter-four-tabs/models/model-attribute/changing-start-chanel.md -->
