# Value Curves

[Sequencer Tab](Sequencer-Tab) › **Value Curves**

## Value Curves

A value curve makes a setting change over the length of an effect instead of staying fixed. Most effect sliders, and many in the [Layer Settings](Layer-Settings) and [Color](Changing-Color-Settings) panels, have a small value curve button next to them.

Consider the Bars effect. Its **Palette Rep** and **Cycles** sliders might be set to 5 and 3: the palette repeats 5 times across the effect and the bars cycle 3 times, both at a steady rate. Click the value curve button beside **Cycles** and you can, for example, make the bars start slowly and speed up, or speed up and slow down again.

<!-- SCREENSHOT: images/sequencer/value-curve-buttons.png — Effect Settings panel for a Bars effect, with the value curve button next to Cycles active (highlighted) and its slider greyed out, and the button next to Palette Rep inactive -->

### Turning a Value Curve On and Off

- Click a value curve button to switch the curve on and open the **Value Curve** dialog. While the curve is on, the slider and text box beside it are greyed out.
- Click **Ok** to keep the curve, or **Cancel** to switch it off again.
- Click an active button to switch the curve off; the slider takes over again.

### The Value Curve Dialog

<!-- SCREENSHOT: images/sequencer/value-curve-dialog.png — the Value Curve dialog opened from a Bars Cycles slider with type Sine selected, showing the curve graph, the four parameter sliders (Start, Amplitude, Cycles, Vertical Offset), Wrap Values, Reverse/Flip, Time Offset, the disabled Timing Track/Filter Label row, the preset thumbnails and Load/Export buttons -->

The graph at the top shows the curve across the effect, from the start (left) to the end (right). The numbers on the left are the slider's range.

| Control | Meaning |
|---|---|
| Type drop-down | The shape of the curve (see the table below) |
| Parameter sliders | Up to four sliders whose meaning depends on the type. Unused ones are labelled **N/A** |
| **Wrap Values** | Values that go past the top of the range wrap round to the bottom (and the other way) instead of being clipped |
| **Reverse** | Mirrors the curve left to right. Not available for every type |
| **Flip** | Turns the curve upside down. Not available for every type |
| **Time Offset** | Shifts the curve in time |
| **Timing Track:** | For the Timing Track types, the timing track that drives the curve |
| **Filter Label:** / **Regex** | For the Timing Track types, only react to marks whose label matches this text (or regular expression) |
| **Audio Track:** | For the Music types, **(Main Track)** or one of the sequence's alternate audio tracks |
| Preset thumbnails | Click one to load a saved curve |
| **Load** / **Export** | Load a curve from, or save it to, an `.xvc` file |

### Curve Types

| Type | Parameters | What it does |
|---|---|---|
| **Flat** | Level | A constant value, the same as using the slider |
| **Ramp** | Start Level, End Level | A straight line from one level to another |
| **Ramp Up/Down** | Start Level, Mid Level, End Level | Ramps to the mid level halfway through, then to the end level |
| **Ramp Up/Down Hold** | Start/End Level, Mid Level, Mid Level Time | Ramps to the mid level, holds it, and ramps back. Mid Level Time sets how long it holds |
| **Saw Tooth** | Start Level, End Level, Cycles | Repeated ramps from start to end |
| **Parabolic Down** / **Parabolic Up** | Slope, Vertical Offset, Start Level, End Level | A curved dip or peak |
| **Logarithmic Up** / **Logarithmic Down** | Rate, Vertical Offset, Start Level, End Level | Changes quickly at first, then levels off |
| **Exponential Up** / **Exponential Down** | Rate, Vertical Offset, Start Level, End Level | Changes slowly at first, then quickly |
| **Sine** | Start, Amplitude, Cycles, Vertical Offset | A smooth wave |
| **Abs Sine** | Start, Amplitude, Cycles, Vertical Offset | A wave with the lower half flipped up, giving a series of bumps |
| **Decaying Sine** | Start, Amplitude, Cycles, Vertical Offset | A wave that dies away over the effect |
| **Square** | Start Level, End Level, Cycles | Jumps between two levels |
| **Random** | Minimum, Maximum, Points | Random values between the minimum and maximum. Points sets how many changes there are |
| **Music** | Low, High, Gain | Follows the loudness of the audio |
| **Inverted Music** | Low, High, Gain | High when the audio is quiet, low when it is loud |
| **Music Trigger Fade** | Low, High, Trigger, Fade | Jumps to High when the audio passes the trigger level, then fades back |
| **Timing Track Toggle** | Low, High | Switches between Low and High at each mark on the chosen timing track |
| **Timing Track Fade Fixed** | Low, High, Frames | Jumps to High at each mark and fades back over a fixed number of frames |
| **Timing Track Fade Proportional** | Low, High, Prportion (sic) | Jumps to High at each mark and fades back over a proportion of the gap to the next mark |
| **Custom** | Cycles | A curve you draw yourself (see below) |

The Exponential, Logarithmic and Parabolic types have **Start Level** and **End Level** so the curve can begin and end at the levels you choose instead of spanning the whole range.

The Timing Track types need a timing track to be chosen before **Ok** is enabled. The Music types use the sequence audio, or the alternate audio track you pick.

The examples below show a **Ramp** from 20 to 100 and a **Saw Tooth** that rises from the start level to the end level twice.

<!-- SCREENSHOT: images/sequencer/value-curve-ramp.png — Value Curve dialog with type Ramp, Start Level 20 and End Level 100, cropped to the graph and the parameter sliders -->

<!-- SCREENSHOT: images/sequencer/value-curve-sawtooth.png — Value Curve dialog with type Saw Tooth, Start Level 0, End Level 100, Cycles 2, cropped to the graph and the parameter sliders -->

### Custom Curves

Choose **Custom** to draw your own curve. A new custom curve starts as a flat line at the middle of the range.

- Click on the graph to add a point, and drag points to move them.
- Double-click a point to type its exact value.
- Select a point and press **Delete** to remove it.
- Press **Ctrl+Z** to undo the last change to the points.
- Hover over a point to see its time and value.

**Cycles** (1 to 10) repeats the shape you have drawn across the effect, so you only need to draw the pattern once.

> [!NOTE]
> You can only add, move or delete points while **Cycles** is 1 and **Time Offset** is 0. Reverse and Flip are not available while Cycles is more than 1.

Points snap to a grid of 200 steps across the effect. Custom curves are saved with enough precision that points placed on the editor's half steps keep their exact time and value when the sequence is saved and reopened.

### Saving and Loading Curves

Click **Export** to save the current curve as an `.xvc` file, and **Load** to read one back.

The thumbnails at the bottom of the dialog are the `.xvc` files xLights finds in your show folder, in the show folder's **valuecurves** folder, and in the **valuecurves** folder that comes with xLights. Click a thumbnail to load it. If you have changed the curve, you are asked before it is replaced.

<!-- SCREENSHOT: images/sequencer/value-curve-presets.png — bottom part of the Value Curve dialog showing a row of preset thumbnails and the Load and Export buttons, with the mouse hovering over one thumbnail -->

### The Value Curves Window

**View › Windows › Value Curves** (default key **Alt+F12**) opens a window with a button for each saved curve. Drag a button onto any value curve button in the effect, layer or color panels to apply that curve.

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/shared/dialogs/ValueCurveDialog.cpp, src-ui-wx/shared/controls/ValueCurveButton.cpp, src-ui-wx/shared/controls/ValueCurvesPanel.cpp, src-ui-wx/effectpanels/EffectPanelUtils.cpp, src-core/render/ValueCurve.h, app-shell/KeyBindings.cpp, README.txt); originally from manual chapters/chapter-four-sequencer/value-curves.md -->
