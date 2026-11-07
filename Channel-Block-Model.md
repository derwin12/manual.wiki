# Channel Block Model

[Layout Tab](Layout-Tab) › [Models](Layout-Tab-Models) › **Channel Block Model**

The Channel Block model is a set of individual single channels. Use it for anything that is driven one channel at a time rather than as pixels: AC light strings, relays, smoke or bubble machines, and so on. Each channel shows as one bulb on the layout.

A new Channel Block is created with 16 channels.

![](images/manual/image-293.png)

<!-- SCREENSHOT: Channel Block model selected on Layout > Models, Model Properties grid with Indiv Colors expanded -->

## Settings

These are the Channel Block-specific settings. Name, start channel, controller connection, dimming and the other settings shared by all models are described in [Model Settings](Model-Settings).

| Setting | Meaning |
| --- | --- |
| **# Channels** | Number of channels in the block. 1-128. |
| **Indiv Colors** | Read-only heading for the per-channel colours below it. |
| **ChannelColor1**, **ChannelColor2**, ... | One entry per channel: the colour that channel represents. It decides which part of the sequenced colour drives the channel. With **White**, all three of red, green and blue count towards the channel's level. With **Red**, only the red value is used. New channels default to white. |

> [!NOTE]
> Each channel in a Channel Block is a single-colour node, so **String Type** and **Color** under String Properties are greyed out for this model. Set each channel's colour with the ChannelColor entries instead.

<!-- maintained-in-wiki: updated for xLights 2026.19 from source (src-ui-wx/modelproperties/adapters/ChannelBlockPropertyAdapter.cpp, src-core/models/ChannelBlockModel.cpp, src-core/models/ModelManager.cpp); originally from manual chapters/chapter-four-tabs/models/channel-block-model.md -->
