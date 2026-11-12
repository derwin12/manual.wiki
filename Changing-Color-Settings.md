# Changing Color Settings

[Sequencer Tab](Sequencer-Tab) › [Changing An Effect](Changing-An-Effect) › **Changing Color Settings**

## Changing Color Settings

The **Color** window sets the colours an effect uses, plus its sparkles, brightness, contrast and colour adjustments. How an effect uses the palette is up to the effect: some use one colour, some use all eight.

Open or close the window with the **Effect Colors** button on the Windows toolbar, **View › Windows › Colors**, or **Ctrl+F2**.

![The Color window](images/sequencer/color-panel.png)

| Control | Meaning |
|---|---|
| **Reset panel when changing effects** | When ticked (the default), the panel goes back to its defaults each time you select or create an effect |
| Palette | Eight colour buttons. Tick a colour's checkbox to use it in the effect |
| Reverse / shift buttons | The three small buttons to the right of the palette reverse the order of the colours or shift them one place left or right |
| Palette dropdown | Saved palettes to choose from |
| **☰** (palette menu) | See [Color Palettes](#color-palettes) |
| **Chroma Key** | Slider (1-255), colour and checkbox. When ticked, pixels close to the chosen colour become transparent, so the layer below shows through; the slider sets how close |
| **Sparkles** | Adds random white (or the colour you pick) sparkles, 0-200. Has a value curve button |
| **Sparkles reflect music** | The sparkles increase from the slider value with the loudness of the music |
| **Brightness** | 0-400%, default 100. Has a value curve button |
| **Contrast** | -100 to 100, default 0 |
| **Brightness Level** | Evens out brightness between colours: a pixel with two channels lit is halved and one with all three lit is cut to a third, so mixed colours are no brighter than pure red, green or blue |
| **Adjustment › Hue** | Shifts the hue of the whole effect, -100 to 100 (wraps around). Has a value curve button |
| **Adjustment › Saturation** | Raises or lowers the saturation, -100 to 100. Has a value curve button |
| **Adjustment › Value** | Raises or lowers the lightness, -100 to 100. Has a value curve button |

Under each colour is a padlock: a locked colour is not changed by randomizing or **Create Random Effects**.

> [!TIP]
> **Preferences › View › Color Palette Size** can make the colour buttons *Large*.

## Changing Colors

Select the effect and click the colour button you want to change. The colour picker opens. While it is open the button and the effect preview follow the colour you are choosing; **Cancel** puts the original colour back.

By default this is the system colour dialog. Tick **Use custom color picker** in **Preferences › Other** for xLights' own **Color Picker**: an HSV colour disc with a **Value** (brightness) bar, **H:**/**S:**/**V:** and **R:**/**G:**/**B:** boxes, **Hex:** entry, **Old:** and **New:** swatches, a grid of **Common Colors** (CSS named colours) and **Recent Colors** (no duplicates). **Randomize** picks a random colour, **Reset to Default** restores the default, and **System Picker...** opens the system dialog instead.

![The custom Color Picker: HSV disc and Value bar, H/S/V, R/G/B and Hex boxes, Old and New swatches, Randomize, Common Colors, Recent Colors, Reset to Default and System Picker...](images/sequencer/colour-picker-custom.png)

You can also drag a colour from the **Color Dropper** window (**View › Windows › Color Dropper**) onto a palette button.

To give several effects the same colours, select them (Ctrl+click or drag), set the palette, then use the **☰** menu: **Update Palette** or **Update Only Colors**. xLights asks you to confirm when more than one effect is selected (turn this off with **Hide Color Update Warning** in **Preferences › Effects Grid**).

## Color Palettes

The **☰** button next to the palette dropdown opens the palette menu.

| Item | What it does |
|---|---|
| **Update Palette** | Applies the whole palette, including which colours are ticked, to the selected effects |
| **Update Only Colors** | Applies just the colours to the selected effects, leaving each effect's colour checkboxes as they were |
| **Save Palette** | Saves the palette to the `Palettes` folder of the show folder (named `PAL001.xpalette`, `PAL002.xpalette` ...) |
| **Save Palette As** | Saves the palette under a name you choose |
| **Delete Palette** | Deletes the selected saved palette file |
| **Import Palette** | Paste a list of 1-8 colours such as `#000000,#454545,#565657` |
| **Generate Palette** | Asks an AI service to generate a palette. Only shown when an AI service for colour palettes (for example Claude/Anthropic, ChatGPT or Apple Intelligence) is set up in **Preferences › Services** |

![The palette menu in the Color window](images/sequencer/palette-menu.png)

The dropdown lists palettes from the show folder, its `Palettes` folder and the palettes shipped with xLights. Pick one to load it into the palette buttons. Hover over a palette to see its file name.

## Color Curves

A colour curve lets a colour change during an effect instead of staying the same.

Right-click a palette button to open the **Color Curve** dialog.

![The Color Curve dialog](images/sequencer/color-curve-dialog.png)

- Click in the curve to add a point, double-click a point to choose its colour, and drag points to move where the colour changes.
- **Blend Mode** is *None* (sharp change), *Gradient* or *Random*.
- **Flip Colours** reverses the curve.
- **Export** saves the curve as an `.xcc` file; **Load** reads one back. Saved curves are shown below the blend mode; click one to use it.

![A rainbow color curve picked from the saved curves](images/sequencer/color-curve-points.png)

For example, drop a Bars effect, right-click the first colour, set the first point to white and add a point at the far end set to blue: the colour starts white and turns blue over the effect.

The palette colour must be ticked for the curve to be used.

![A palette button with a color curve, ticked so it is used](images/sequencer/color-curve-ticked.png)

### Types of Color Curves

The small button under a colour-curve palette button sets how the curve is applied. Click it to step through the types the effect supports:

| Type | Meaning |
|---|---|
| Time (clock icon) | The colour changes over the duration of the effect |
| Left, Right, Up, Down (arrow icons) | The colour changes across the model in that direction |
| Radial In, Radial Out | The colour changes from the centre outwards or inwards |
| Clockwise, Counter-Clockwise | The colour changes around the centre |

![The direction icon under a color-curve palette button (here: Time)](images/sequencer/color-curve-direction-icon.png)

Colour curves work with most effects but not all - for example DMX, Faces, Fire, Glediator, Pictures, State and Video ignore them.

## Single Channel Colors

Single channel models react only to the colour they are defined as. A single colour blue model only uses the blue part of whatever colour it is sent.

Send white (R=255, G=255, B=255) to a single colour blue model and it is fully on. Send blue and it is fully on. Send red or green and it stays off. Send pink (R=255, G=0, B=128) and it lights at half brightness.

So single colour models can sit in a group with RGB models and react to the colours dropped on the group. In the same way, RGB strings light each channel at the strength of that part of the colour: purple (R=128, G=0, B=128) lights the red and blue at about 50%.

> [!TIP]
> If you just want a string to turn on at full brightness, use white.

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/color/ColorPanel.cpp, src-ui-wx/color/wxColorCurveButton.cpp, src-ui-wx/color/ColorCurveDialog.cpp, src-ui-wx/color/xlColourData.cpp, src-ui-wx/color/xlColourPickerDialog.cpp, resources/effectmetadata/shared/Color.json, src-core/render/ColorCurve.h, src-ui-wx/preferences/OtherSettingsPanel.cpp, src-ui-wx/preferences/ViewSettingsPanel.cpp); originally from manual chapters/chapter-four-sequencer/changing-an-effect/changing-color-settings.md -->
