# Moving Head Effect

[Built-in Effects](Built-in-Effects) › **Moving Head**

![Effect-MovingHead settings](images/effect-movinghead.png)


Controls pan, tilt, path, pattern, dimmer, colour, shutter and beam (zoom, iris, focus, frost, strobe, gobos and prism) for intelligent moving-head fixtures. The effect works on [DMX moving head models](DMX-Model#moving-head) (and groups of them), whose channel settings tell it which DMX channel does what.

Across the top of the panel, the **Fixtures** row has a checkbox for each of the moving heads 1-8 in the model or group, plus **All**, **None**, **Evens**, **Odds**, **Left** and **Right** buttons. The settings you change are written into every checked head, so different heads in one effect can do different things. Below that, the settings are on eight tabs: **Position**, **Dimmer**, **Pathing**, **Pattern**, **Control**, **Beam**, **Link** and **Status**. The Control tab holds a second set of tabs, **Color** and **ColorWheel**.

## Parameters

### Position tab

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Pan (deg) | slider | -180.0 to 180.0 | Horizontal pan angle of the beam in degrees (default 0) |
| Tilt (deg) | slider | -180.0 to 180.0 | Vertical tilt angle of the beam in degrees (default 0) |
| Fan Pan | slider | -180.0 to 180.0 | Pan offset in degrees added step by step across the checked heads, fanning them apart horizontally (default 0) |
| Fan Tilt | slider | -180.0 to 180.0 | Tilt offset in degrees added step by step across the checked heads, fanning them apart vertically (default 0) |
| Groupings | slider | 1-6 | Number of groups the fan offsets are spread over; heads in the same group share the same pan/tilt, with the fan offsets applied between groups (default 1) |
| Cycles | slider | 0.0-10.0 | Number of times a path or movement repeats over the effect duration |

Each of the Position, Dimmer, Pathing and Pattern tabs has a row of preset buttons and a **Save Preset** button for storing your own.

### Dimmer tab

The Dimmer tab has a curve editor for the dimmer level over the effect, with **On** and **Off** buttons and dimmer presets. It has no settings of its own in the table sense; the curve is stored in each head's settings.

### Pathing tab

The Pathing tab has a canvas for drawing the path the beam follows (with **Continue**, **Clear** and **Close** buttons and path presets), plus:

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Scale | slider | -10.0 to 10.0 | Size of the movement path: positive enlarges it, negative shrinks it, 0 uses the drawn size (default 0) |
| Time Offset | slider | -100.0 to 100.0 | Shifts the starting point along the path in time; use it to stagger heads following the same path (default 0) |
| Ignore Pan | checkbox | true/false | Ignores the pan part of the path, so the head keeps its horizontal position and only tilts (default off) |
| Ignore Tilt | checkbox | true/false | Ignores the tilt part of the path, so the head keeps its vertical position and only pans (default off) |

If a drawn path crosses directly behind the fixture, a red warning appears under the canvas ("Path crosses behind the fixture - may cause a fast pan/tilt snap"): at that point the head would have to flip 180 degrees mid-move.

### Pattern tab

The Pattern tab generates pan/tilt from a parametric shape, modelled on QLC+ EFX shapes. All settings except Enable Pattern are disabled until Enable Pattern is checked.

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Enable Pattern | checkbox | true/false | Drives Pan/Tilt from the shape generator instead of (or on top of) the drawn path (default off) |
| Shape | dropdown | Circle, Eight, Line, Line2, Diamond, Square, SquareChoppy, SquareTrue, Leaf, Lissajous | Shape the beam traces over the effect duration (default Circle) |
| Width | slider | 0-180 | Half-width of the shape in pan degrees; labelled **Pan Size** on the desktop panel (default 90) |
| Height | slider | 0-180 | Half-height of the shape in tilt degrees; labelled **Tilt Size** on the desktop panel (default 45) |
| X Offset | slider | -180 to 180 | Pan-axis center of the shape in degrees; labelled **Pan Center** on the desktop panel (default 0) |
| Y Offset | slider | -180 to 180 | Tilt-axis center of the shape in degrees; labelled **Tilt Center** on the desktop panel (default 0) |
| Rotation | slider | 0-360 | Rotates the whole shape about its center, in degrees; animate it with a value curve to spin the shape over the effect (default 0) |
| Start Offset | slider | 0-360 | Where along the shape the beam starts, in degrees (default 0) |
| Head Spread | slider | -360 to 360 | Staggers the heads along the shape so they chase each other around it; only meaningful on a model group (default 0) |
| X Frequency | slider | 0-32 | Lissajous only: pan-axis frequency multiplier (default 2) |
| Y Frequency | slider | 0-32 | Lissajous only: tilt-axis frequency multiplier (default 3) |
| X Phase | slider | 0-360 | Lissajous only: pan-axis phase in degrees (default 90) |
| Y Phase | slider | 0-360 | Lissajous only: tilt-axis phase in degrees (default 0) |

X Frequency, Y Frequency, X Phase and Y Phase are only enabled when Shape is Lissajous.

### Control tab

The Control tab contains the **Color** and **ColorWheel** tabs and the Enable Shutter checkbox. On the **Color** tab, a colour wheel sets the colour for RGB and CMYW heads; Ctrl+click (Cmd+click on macOS) on the wheel opens a colour picker so you can type an exact colour, and the wheel reaches full (100%) saturation at its edge. The **ColorWheel** tab is for heads with a colour wheel channel: it shows the model's wheel colours to pick from, plus Auto Shutter.

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Auto Shutter | checkbox | true/false | Opens the shutter automatically while the dimmer is above zero and closes it at zero, so the beam doesn't show while the head repositions (default off) |
| Enable Shutter | checkbox | true/false | Holds the shutter open at the model's **Shutter On** value for the whole effect, for both RGB and colour wheel heads; Auto Shutter still takes over when it is on. Check Sequence warns if a shutter channel has a Shutter On value of 0 (default off) |

### Beam tab

![Moving Head effect Beam tab](images/effect-movinghead-beam.png)

The Beam tab drives a fixture's optics: zoom, iris, focus, frost, the strobe, up to two gobo wheels, a prism and colour wheel scrolling. Each row has a checkbox in front of it: only ticked rows are written into the checked heads, so an unticked row leaves that channel alone. A head only acts on a feature its [DMX model](DMX-Model#moving-head) has a channel for (or, for Strobe, a **Strobe** range in its Shutter Ranges); set up the channels, gobo wheels and prism there first.

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Set Zoom / Zoom (%) | checkbox + slider | 0-100 | Beam size as a percentage of the fixture's zoom range: 0 is its narrowest beam, 100 its widest (default 50) |
| Set Iris / Iris (% open) | checkbox + slider | 0-100 | How far open the iris is: 100 is fully open (default 100) |
| Set Focus / Focus (%) | checkbox + slider | 0-100 | Position along the focus travel; the preview is sharpest at the model's Focus Sharp point (default 50) |
| Set Frost / Frost (%) | checkbox + slider | 0-100 | Amount of frost, which softens and widens the beam (default 0) |
| Set Strobe / Strobe (Hz) | checkbox + slider | 0.0-50.0 | Strobe rate in flashes per second, written to the shutter and clamped to the fixture's strobe range; 0 holds the shutter open (default 5.0) |
| Set Gobo 1 / Gobo 1 | checkbox + dropdown | slot names | The slot of gobo wheel 1 to show, by the name the model gives it (or its 1-based number); labelled **Gobo Wheel 1** on the desktop panel. Picking a slot ticks the row |
| Rotate Gobo 1 / Gobo 1 Rotate (rpm) | checkbox + slider | -120.0 to 120.0 | Turns the gobo in revolutions per minute; negative turns counter-clockwise and 0 indexes it to 0 degrees. Clamped to the fixture's speeds; needs a rotation channel on the wheel. Labelled **Rotate (rpm)** on the desktop panel (default 0) |
| Shake Gobo 1 / Gobo 1 Shake (Hz) | checkbox + slider | 0.0-20.0 | Shakes the selected gobo, in shakes per second, clamped to the fixture's shake range for that slot; needs a gobo picked. Labelled **Shake (Hz)** on the desktop panel (default 5.0) |
| Set Gobo 2 / Gobo 2 | checkbox + dropdown | slot names | As Gobo 1, for gobo wheel 2; labelled **Gobo Wheel 2** on the desktop panel |
| Rotate Gobo 2 / Gobo 2 Rotate (rpm) | checkbox + slider | -120.0 to 120.0 | As Gobo 1 Rotate, for gobo wheel 2 (default 0) |
| Shake Gobo 2 / Gobo 2 Shake (Hz) | checkbox + slider | 0.0-20.0 | As Gobo 1 Shake, for gobo wheel 2 (default 5.0) |
| Set Prism / Prism | checkbox + dropdown | slot names | Puts a prism slot in the beam, by the name the model gives it (or its 1-based number); **Off** picks the slot with no prism |
| Rotate Prism / Prism Rotate (rpm) | checkbox + slider | -120.0 to 120.0 | Turns the prism in revolutions per minute; negative turns counter-clockwise, 0 indexes it to 0 degrees. Clamped to the fixture's speeds; needs a prism rotation channel. Labelled **Rotate (rpm)** on the desktop panel (default 0) |
| Scroll Color Wheel / Color Scroll (rpm) | checkbox + slider | -120.0 to 120.0 | Spins the colour wheel continuously in turns per minute (negative turns it backwards), overriding the colour set on the Control tab. Needs a scroll range on the model's colour wheel (default 10.0) |

The gobo and prism dropdowns list the slot names of the model the effect is on; you can also type a slot name or number. The preview shows the result: the beam zooms, softens with frost and strobes, the gobo is projected into the beam and rotates or shakes, and a prism fans the beam into facets.

> [!TIP]
> Zoom, Iris, Focus, Frost, Strobe and the rotate, shake and scroll speeds all take [value curves](Value-Curves), for example a zoom that opens through a chorus or a gobo that speeds up into a drop.

### Link tab

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Link end position to next Moving Head effect | checkbox | true/false | Snaps every checked head's Pan/Tilt to where the next Moving Head effect on the same row starts, and forces the Dimmer to 0, so the head moves into position dark; a preview line underneath shows what was linked (default off) |

### Status tab

The Status tab shows the full settings text stored for each head, with a **Reset to Default** button.

### Stored settings

These hold the effect's data. They are hidden on the desktop panel and are filled in by the tabs above.

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| MHPathDef | text | (encoded path) | The drawn path's waypoints and curves, as edited on the Pathing tab |
| MH1_Settings | text | (encoded settings) | Settings for moving head 1: its pan, tilt, path, pattern, dimmer, colour, shutter and beam commands |
| MH2_Settings | text | (encoded settings) | Settings for moving head 2 |
| MH3_Settings | text | (encoded settings) | Settings for moving head 3 |
| MH4_Settings | text | (encoded settings) | Settings for moving head 4 |
| MH5_Settings | text | (encoded settings) | Settings for moving head 5 |
| MH6_Settings | text | (encoded settings) | Settings for moving head 6 |
| MH7_Settings | text | (encoded settings) | Settings for moving head 7 |
| MH8_Settings | text | (encoded settings) | Settings for moving head 8 |

Pan, Tilt, Fan Pan, Fan Tilt, Groupings, Scale, Time Offset, the Pattern Rotation and the Beam tab sliders support [value curves](Value-Curves).

On iPad the inspector has its own touch controls for the same settings: fixture toggles for heads 1-8, a colour picker, a colour-wheel strip (hidden for RGB/CMYW heads), a dimmer level slider, a path drawing canvas with presets, and a Link tab with a per-head preview and a Re-sync button. Changes to the position, Pattern, shutter and Link settings are copied into every active head automatically.

## Tips

Set up the fixture as a [DMX moving head model](DMX-Model#moving-head) (or [Moving Head Adv](DMX-Moving-Head-Advance)) with its pan, tilt, dimmer, colour and shutter channels (and any zoom, iris, focus, frost, gobo wheel and prism channels it has) before using this effect. Pan, Tilt, Fan Pan, Fan Tilt and Groupings accept value curves for smooth motion without keyframing every effect. Enable Auto Shutter to avoid visible light streaks while the head repositions, and use the Link tab to move a head dark into the start position of its next effect.

To get started quickly, **Tools › Generate Moving Head Effects** adds white moving head effects (section sweeps, chorus ping-pong, an outro and dark pre-position links) from bars and sections timing tracks; see [Generate Moving Head Effects](Menus-Tools#generate-moving-head-effects).

## See Also

- [DMX Model](DMX-Model)
- [DMX Moving Head Advance](DMX-Moving-Head-Advance)
- [DMX effect](Effect-DMX)
- [Value Curves](Value-Curves)
- [Changing An Effect](Changing-An-Effect)

<!-- maintained-in-wiki: updated for xLights 2026.23 from source (resources/effectmetadata/MovingHead.json, src-core/effects/MovingHeadEffect.cpp, src-ui-wx/effectpanels/MovingHeadPanel.cpp); originally generated from effectmetadata -->
