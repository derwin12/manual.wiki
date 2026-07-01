# DMX Effect

![Effect-DMX settings](images/effect-dmx.png)


Sends raw DMX channel values (0-255) to a moving-head or other DMX fixture model, one slider per channel.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Channels notebook | custom | 0-255 per channel | Three tabs (channels 1-16, 17-32, 33-48); each of the 48 rows has a channel label, a slider (0-255), a value curve button, a text readout, and an "Inv" (invert) checkbox. Row labels come from the target model's node names (falling back to "Channel N"); rows beyond the model's channel count are disabled. Values serialize as E_SLIDER_DMX\<N\>, value curves as E_VALUECURVE_DMX\<N\>, and the invert flag as E_CHECKBOX_INVDMX\<N\> |
| Buttons row | custom | n/a | Three buttons: **Remap Channels** opens a dialog to reassign a channel's slider/curve/invert settings to a different channel number (right-click for a bulk-edit option applied to all selected effects); **Save As State** stores the current channel values as a SingleNode "CustomColors" state on the target model (disabled if any channel has an active value curve); **Load From State** reads channel values back from an existing SingleNode CustomColors state |

## Tips

Use a [[MovingHead]] (or other DMX-capable) model so channel rows are labeled with the model's actual node names instead of generic "Channel N" labels. Apply a value curve to a channel to animate it over the effect instead of holding a fixed value; note this disables the Save As State button for that effect. Use Save As State / Load From State to reuse a fixture pose (e.g. a "home" position) across multiple effects, and Remap Channels when repointing an effect built for one fixture layout onto a fixture with a different channel order.

## See Also

- [[Built-in-Effects]]

---
*Last updated: 2026-07-01*
