# DMX Effect

[Built-in Effects](Built-in-Effects) › **DMX**

![Effect-DMX settings](images/effect-dmx.png)


Sends raw DMX channel values (0-255) to a moving-head or other DMX fixture model, one slider per channel.

## Parameters

The DMX panel is a custom panel rather than a list of named settings. It has two parts:

- **Channel tabs** - three tabs (channels 1-16, 17-32 and 33-48). Each of the 48 rows has a channel label, a slider (0-255), a value curve button, a text box showing the value, and an **Inv** (invert) checkbox. Row labels come from the target model's node names (falling back to "Channel N"), and rows beyond the model's channel count are disabled.
- **Buttons** - **Remap Channels** opens a dialog that moves a channel's slider, value curve and invert settings to a different channel number (right-click it to apply a remap to all selected DMX effects). **Save As State** stores the current channel values as a SingleNode "CustomColors" state on the target model; it is disabled while any channel has an active value curve. **Load From State** reads channel values back from an existing SingleNode CustomColors state.

## Tips

Use a [DMX model](DMX-Model) (moving head or other DMX-capable fixture) so channel rows are labelled with the model's actual node names instead of generic "Channel N" labels. Apply a value curve to a channel to animate it over the effect instead of holding a fixed value; note this disables the Save As State button for that effect. Use Save As State / Load From State to reuse a fixture pose (e.g. a "home" position) across multiple effects, and Remap Channels when repointing an effect built for one fixture layout onto a fixture with a different channel order.

For moving heads, the [Moving Head effect](Effect-MovingHead) gives higher-level pan/tilt/colour controls instead of raw channel values.

> [!NOTE]
> The DMX effect is the way to fire DMX Flame, Cold Spark and CO2 Jet models: pixel effects (Per Head, or effects on a group) don't fire them unless the model's **Allow Pixel Effects To Fire** is on. By default the arm or safety channel is held at its on value for the whole sequence, which overrides any value the DMX effect sets on that channel; set the model's **Arm Mode** / **Safety Mode** to **DMX Effect Only** to drive it from this effect instead. See [Fire machines and pixel effects](DMX-Effect-Models#fire-machines-and-pixel-effects).

## See Also

- [Built-in Effects](Built-in-Effects)
- [Moving Head Effect](Effect-MovingHead)
- [Servo Effect](Effect-Servo)
- [DMX Model](DMX-Model)
- [DMX Fountain, Cold Spark, Flame, CO2 and Smoke Models](DMX-Effect-Models)
- [Value Curves](Value-Curves)

<!-- maintained-in-wiki: updated for xLights 2026.23 from source (resources/effectmetadata/DMX.json, src-core/effects/DMXEffect.cpp, src-ui-wx/effectpanels/DMXPanel.cpp, src-core/models/DMX/DmxEmitter.cpp, src-core/render/RenderEngine.cpp); originally generated from effectmetadata -->
