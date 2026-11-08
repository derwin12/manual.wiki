# Test

[Menus](Menus) › [Tools](Menus-Tools) › **Test**

## Test

The **Test Lights** window sends test patterns to your physical lights, so you can check wiring, channel assignments and color order before you sequence. You can test anything from a single channel or pixel, to a model, a group, a controller port, a whole controller or everything at once.

Open it from **Tools › Test** or the **Test** button on the Tools toolbar.

> [!WARNING]
> The controllers and lights must be connected to the computer running xLights for the test to work. The connection may be wired or wireless, but xLights must be able to reach the controllers.

> [!WARNING]
> Testing from xLights, especially with multicast, can flood your network with data and slow other network traffic down. This is very noticeable when you are in the Zoom Room for live help.

Make sure **Output to lights** is ticked at the top of the window (it is ticked when the window opens). Untick it to stop sending without closing the window. **Don't send data to unused outputs** stops xLights sending to outputs that have nothing selected.

<!-- SCREENSHOT: images/menus/test-lights.png — the Test Lights window (Tools > Test) with the Controllers tab showing a controller expanded to ports and models, and the Function area on the RGB tab -->

## Selecting What to Test

The left side has five tabs. Tick items to include their channels; ticking a parent ticks everything beneath it. Each tree has a filter box to find items by name.

| Tab | What it lists |
|---|---|
| **Outputs** | Every output (universe or channel range) under each controller, as defined on the Controllers tab |
| **Model Groups** | Your model groups; expand one to test the models in it |
| **Models** | Every model; expand a model to test its individual nodes |
| **Model** | Pick one **Model** and click its nodes in the picture to test them, which is handy for finding a particular pixel |
| **Controllers** | Each controller, its ports (and smart receivers), the models on each port and their pixels, in wiring order |

Right-click a tree for **Select All**, **Deselect All**, **Select Highlighted**, **Deselect Highlighted**, **Select Many** and **Deselect Many** (which select or clear a number of items from the one you clicked). On the Controllers tab, **Number** on a controller lights the first pixel on port 1, the first two on port 2, the first three on port 3 and so on, so you can count which port is which.

Once you have a set of channels selected you can keep it for next time: **Save** asks for a name for the test configuration, and **Load** brings back a saved one. Save and Load are on the Outputs tab.

## Selecting How to Test

The right side chooses the test pattern. There are four tabs, each with a **Function** list, and a **Speed** slider underneath that controls how fast chases, twinkles and cycles run.

### Standard

Tests individual channels. This is intended for AC (single color) lights.

| Function | What it does |
|---|---|
| **Off** | Nothing is sent |
| **Chase** | Sets one channel at a time to the highlight intensity and moves through all the selected channels |
| **Chase 1/3**, **Chase 1/4**, **Chase 1/5** | Lights every third, fourth or fifth channel and moves the pattern along |
| **Alternate** | Sets every other channel to the highlight and background intensity, and swaps them |
| **Twinkle 5%**, **Twinkle 10%**, **Twinkle 25%**, **Twinkle 50%** | Randomly twinkles that share of the channels |
| **Shimmer** | Flashes all the selected channels on and off together |
| **Background Only** | Sets all the selected channels to the background intensity |

**Highlight Intensity** is the "on" level and **Background Intensity** the "off" level, from 0 (off) to 255 (full). By default they are 255 and 0.

### RGB

The same functions as Standard, applied to whole pixels (or groups of three channels for dumb RGB). Instead of intensities you set a **Highlight Color** and a **Background Color**, each with three sliders. The first slider controls the first color of the model's color order, the second the second and the third the third: for an RGB model they are red, green and blue.

### RGB Cycle

Cycles colors on smart (pixel) or dumb RGB strings.

| Function | What it does |
|---|---|
| **A-B-C** | Turns on each color channel in turn. For an RGB model that is red, then green, then blue. A is the first color of the color order, B the second, C the third |
| **A-B-C-All** | As above, then all three colors on (white) |
| **A-B-C-All-None** | As above, then all off |
| **Mixed Colors** | Cycles through mixed colors |
| **R-G-B-W** | Uses the model's own color order to show red, green, blue and white, for four-channel RGBW lights and for checking a model's color order |

**Tag every 50th node white @ 50%** lights every 50th pixel white so you can count along a long string. It is really only useful when you are testing a single model.

### Controller

Tests by controller port. Select the ports on the **Controllers** tab.

| Function | What it does |
|---|---|
| **Off** | Nothing is sent |
| **Port Cycle** | Lights each selected port in turn - port 1 in red, the others in blue - so a miswired port stands out |
| **10 Pixel Blocks** | Paints each port in repeating blocks of 10 red, 10 green and 10 blue pixels, so you can count the pixels along a string (assumes 3-channel pixels) |

## Checking Color Order

> [!NOTE]
> Except for **R-G-B-W**, the test output is in channel order and ignores the model's color order: the first slider (or **A**) drives the first channel of each pixel, the second the second, and so on. That makes it a quick way to find the right color order for a string.
>
> Select the first pixel of the string (for example channels 97, 98 and 99), make sure the model is set to RGB, and use the RGB tab with **Background Only**. Move only the first slider up: suppose the pixel turns **green**. Move it back down and move only the second slider up: suppose it turns **blue**. Then the third slider: **red**. The pixel received its channels as green, blue, red, so the string (or the controller port) should be set to **GBR**.

To see what your model *should* show, use **R-G-B-W** on the RGB Cycle tab instead. It uses the model's color order, so if the model is set to GBR the colors still come out as red, green, blue and white. If they don't, the model's color order is wrong.

## See Also

- [Quick Start Guide - Testing](Quick-Start-Guide-Testing)
- [Controllers Tab](Controllers-Tab)
- [Setting Start Channels](Setting-Start-Channels)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/setup/PixelTestDialog.cpp, src-ui-wx/xLightsMain.cpp); originally from manual chapters/chapter-five-menus/tools/test.md -->
