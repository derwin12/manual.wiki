# NULL Controller

[Controllers](Controllers-Tab) › [Controller Settings](Controllers-Settings) › **NULL Controller**

A NULL controller reserves a block of channels with no hardware behind it. Use it when the sequence
output will not be played by xLights itself but by a standalone controller or player, or to give
models channels before you have decided on the hardware.

Add one with **Layout > Controllers > Add > Add NULL** (or right-click > **Insert NULL**).

## Settings

A NULL controller has the [common settings](Controllers-Settings#common-settings), except
*Suppress Duplicate Frames*, plus:

| Setting | Meaning |
|---|---|
| **Auto Layout Models** | Always available for NULL controllers |
| **Auto Size** | Shown when *Auto Layout Models* is on: size the channel block to fit its models |
| **Models** | The models on this controller (read-only) |
| **Channels** | Size of the channel block, 1 to 100,000,000 |

> [!NOTE]
> A NULL controller has no ports, so **Visualise** is not available for it.

<!-- maintained-in-wiki: updated for xLights 2026.19 from source (src-ui-wx/controllerproperties/ControllerNullPropertyAdapter.cpp, src-core/outputs/ControllerNull.h); originally from manual chapters/chapter-four-set-up/lighting-networks/null-controller.md -->
