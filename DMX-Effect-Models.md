# DMX Fountain, Cold Spark, Flame, CO2 and Smoke Models

[Layout Tab](Layout-Tab) › [Models](Layout-Tab-Models) › [DMX Model](DMX-Model) › **DMX Fountain, Cold Spark, Flame, CO2 and Smoke Models**

These DMX models are for special-effects hardware that throws something into the air: water fountains, cold spark machines, flame projectors and poofers, CO2 jets and smoke (fog) machines. Each model is a line or ring of identical **heads** (nozzles, machines, jets), and every head repeats the same block of DMX channels. The previews draw what the hardware does: water spray, sparks, flames, vapour or smoke, so you can see a sequence before you run it.

> [!WARNING]
> These models are experimental and subject to change. Their settings, channels and preview may change in later releases.

> [!CAUTION]
> Fire, sparks, CO2 and water under pressure are dangerous. The preview and the Check Sequence warnings help you plan, but they do not replace the maker's manual, local regulations or a proper safety setup. Always follow the hardware's own safety instructions.

To add one, click the **DMX** button in the model bar and pick **Fountain**, **Cold Spark**, **Flame**, **CO2 Jet** or **Smoke Machine** (see [Adding a DMX model](DMX-Model#adding-a-dmx-model)).

| Model | Each head is a | Head channels |
| --- | --- | --- |
| [Fountain](#fountain) | **Nozzle** | Height (variable pump), optional Valve, optional Pan/Tilt, optional RGB or RGBW lights |
| [Cold Spark](#cold-spark) | **Head** | Height (output) or on/off Fire, optional Arm (per head or shared), optional Pan/Tilt |
| [Flame](#flame) | **Head** | Fire (on/off or variable height), optional Safety (per head or shared), optional Pan/Tilt |
| [CO2 Jet](#co2-jet) | **Jet** | Valve (on/off), optional Pan/Tilt |
| [Smoke Machine](#smoke-machine) | **Machine** | Output, optional Pan/Tilt |

Name, start channel, controller connection and the other settings shared by all models are in [Model Settings](Model-Settings). Like the other DMX models they also have **Number of Fixed Channels** (see [Settings on every DMX model](DMX-Model#settings-on-every-dmx-model)).

## Settings shared by all five models

These settings are on every model on this page. A setting marked *height channel only* is hidden when the head has only an on/off channel (CO2 Jet, and Cold Spark or Flame with **Fire Mode** *On/Off*).

| Setting | Meaning |
| --- | --- |
| **# Nozzles** / **# Heads** / **# Jets** / **# Machines** | Number of heads. 1-128. Default 1. The label uses the model's head name. |
| **Arrangement** | **Line** (heads evenly spaced along a straight line) or **Ring** (heads evenly spaced round a circle). Default **Line**. |
| **16 Bit Height** | *Height channel only.* The height (or output) channel uses two channels, coarse and fine. |
| *model's own channel options* | Valve, Lights, Fire Mode, Arm, Safety: see each model below. |
| **Allow Pixel Effects To Fire** | Cold Spark, Flame and CO2 Jet only. Off by default. See [Fire machines and pixel effects](#fire-machines-and-pixel-effects). |
| **Arm Mode** / **Safety Mode**, **Arm Channel Position** / **Safety Channel Position** | Cold Spark and Flame with an arm or safety channel. See [Fire machines and pixel effects](#fire-machines-and-pixel-effects). |
| **Pan Channel** | Adds a channel per head that turns it about the vertical. 128 is the fixed aim. See [Aiming the heads](#aiming-the-heads). |
| **Tilt Channel** | Adds a channel per head that leans it away from its **Fixed Tilt**. 128 is the fixed aim. Tilt alone is a swing nozzle. |
| **Channel Layout** | **Per *Head***: each head's channels together (head 1's channels, then head 2's, ...). **Grouped by Function**: every head's height, then every head's next function, and so on (for installs where, for example, pumps and lights are on separate DMX decoders). |
| **# Channels** | Read only: the number of channels the model uses, worked out from the heads and options. |
| **Max Height (m)** | Height reached at full output, in metres. 0.1-200. Default 3 (CO2 Jet 6). On the Smoke Machine this is **Throw (m)**: how far the smoke blows at full output. |
| **Height Curve** | *Height channel only.* Height = (value / max) ^ curve. 1 is linear; a pump on a VFD is closer to 2. 0.1-5. Default 1. |
| **Start Value** | *Height channel only.* The DMX value where water (or output) first appears; below it the pump only ticks over. Pixel effects write from here up, so the dimmest lit pixel gives the lowest real jet. 0-254. Default 0. |
| **Max Value** | *Height channel only.* The DMX value that gives the **Max Height**. Lower it on a stronger pump so pumps that differ reach the same heights. 16 bit channels scale both values. 1-255. Default 255. |
| **Response (ms)** | Time to go from off to full output. 0-30000. On the Fountain it is **Pump Response (ms)** (time for the pump to go from off to full height). Defaults: Fountain 1000, Cold Spark 300, Flame 60, CO2 Jet 30, Smoke Machine 300. |
| **Spray Angle** | Full width of the spray cone in degrees. 0-90. Defaults: Fountain 4, Cold Spark 15, Flame 20, CO2 Jet 12, Smoke Machine 30. |
| **Fixed Tilt** | Degrees each head leans from vertical. -85 to 85. Default 0 (Smoke Machine 80, as most machines blow out sideways). |
| **Fixed Pan** | Direction of the lean in degrees: 0 is to the right, 90 toward the front. -360 to 360. Default 0. |
| **Aim Pattern** | **Same**, **Outward**, **Inward** or **Alternate**. Default **Same**. See [Aiming the heads](#aiming-the-heads). |
| **Pan Range** | Shown with **Pan Channel**. Degrees the pan channel covers from 0 to 255, centred on the fixed aim. 0-720. Default 180. |
| **Tilt Range** | Shown with **Tilt Channel**. Degrees the tilt channel covers from 0 to 255, centred on the fixed tilt. 0-170. Default 60. |
| **Motion Response (ms)** | Shown with **Pan Channel** or **Tilt Channel**. Time for the head to move across its whole pan or tilt range. 0-30000. Default 1000. |
| *model's own look settings* | Stream, Splash, Spark Burn Time, Flame Style, Smoke Style: see each model below. |
| *Check Sequence limits* | See each model below and [Check Sequence limits](#check-sequence-limits). |

### Channels and channel names

Each head's channels are named after their job, for example **Height**, **Valve**, **Red**. When the model has more than one head the name starts with the head, for example **Nozzle 2 Height** or **Head 3 Arm**. A fine (16 bit) channel is named with a leading `-`, for example **-Nozzle 2 Height Fine**.

The channels of one head come in this order: height (or fire, valve or output), then the model's on/off channel (Valve, Arm or Safety) if it has one, then **Pan** and **Tilt** if ticked, then the Fountain's lights. A shared arm or safety channel (see [Fire machines and pixel effects](#fire-machines-and-pixel-effects)) is one channel, named **Arm** or **Safety**, before or after all the heads' channels.

Check Sequence warns when a model needs more than 512 channels (more than one DMX universe), so you can make sure the controller output it is on can carry them all.

### Head layout: Line or Ring

With **Line**, the heads are spaced evenly across the model's width. With **Ring**, they are spaced evenly round a circle. The layout draws a base line (or circle) with a small block at each head.

### Aiming the heads

By default every head points straight up. To aim them:

- **Fixed Tilt** leans every head away from vertical. Leaning jets fly lower and further, for example jets that leap from one basin to the next.
- **Fixed Pan** turns the direction of that lean.
- **Aim Pattern** decides how each head's lean is turned before **Fixed Pan** is added:

| Aim Pattern | Each head leans |
| --- | --- |
| **Same** | The same way as every other head |
| **Outward** | Away from the middle of the line or ring |
| **Inward** | Toward the middle of the line or ring (for example a converging ring) |
| **Alternate** | Every other head turned around, so neighbouring jets cross |

For moving nozzles, tick **Pan Channel** and/or **Tilt Channel**. At 128 a head points at its fixed aim; 0 and 255 are the ends of **Pan Range** / **Tilt Range** around it, and **Motion Response (ms)** sets how fast the preview head moves.

On the Layout tab each of these models shows a faint guide of the path each head throws along at full output with its fixed aim, so you can aim jets at a target. (Flames, CO2 and smoke show a straight line of the full height along the aim.)

<!-- SCREENSHOT: Layout tab with a 6-nozzle Fountain in a Ring, Aim Pattern Inward and Fixed Tilt 30, showing the guide arcs converging in the middle -->

### Per Head render style

These models add a **Per Head** choice to the **Render Style** in [Layer Settings](Layer-Settings#render-style). With **Per Head** the model's render buffer is one row with one pixel per head, so ordinary pixel effects (Bars, Shimmer, Single Strand, ...) can choreograph the heads. For each head's pixel:

| Channel | Written from the pixel |
| --- | --- |
| Height / Output / variable Fire | The pixel's brightness, through the model's **Start Value** and **Max Value**: an unlit pixel writes 0, the dimmest lit pixel writes the **Start Value** and full brightness writes the **Max Value**. This lets pumps that differ be evened out. On a Cold Spark or Flame, only with **Allow Pixel Effects To Fire** on; otherwise 0. |
| Valve, on/off Fire, CO2 Valve | Any lit pixel opens it (255); an unlit pixel closes it (0). On a Cold Spark, Flame or CO2 Jet, only with **Allow Pixel Effects To Fire** on; otherwise 0. |
| Arm (Cold Spark) / Safety (Flame) | Set by the **Arm Mode** / **Safety Mode**: held at the **Arm On Value** / **Safety On Value** all sequence (the default), or, with **Follows Fire** and **Allow Pixel Effects To Fire** on, the on value while the pixel is lit and 0 when it is unlit. Otherwise 0. |
| Red, Green, Blue (Fountain lights) | The pixel's red, green and blue. |
| White (Fountain RGBW) | The smallest of the pixel's red, green and blue. |
| Pan, Tilt | Held at 128, the fixed aim (a pixel says nothing about aim). |

With any other render style the model behaves like other DMX models: each buffer pixel is one channel and its level is written unchanged, so a value set with the [DMX effect](Effect-DMX) reaches the controller as set.

In a [model group](Model-Groups), each of these models always works the **Per Head** way, whatever the group's render style: each head is one pixel of the group's buffer. With the *Per Preview* styles each head is placed where its nozzle is in the preview. A Cold Spark, Flame or CO2 Jet in a group only fires from the group's effects when its **Allow Pixel Effects To Fire** is on.

### Fire machines and pixel effects

Cold Spark, Flame and CO2 Jet models are fire machines. So that an effect dropped on a whole-house group (or a Per Head effect) can't set them off by accident, pixel effects don't fire them unless you allow it. The [DMX effect](Effect-DMX) always can.

| Setting | Meaning |
| --- | --- |
| **Allow Pixel Effects To Fire** | **Off** (default): only the DMX effect fires the machine; Per Head and group effects write 0 to its fire (height, valve) channels. **On**: any lit pixel from an effect on the model (Per Head) or on a group it is in fires it. Check Sequence warns about every model with this on. |
| **Arm Mode** / **Safety Mode** | Cold Spark and Flame with an **Arm Channel** / **Safety Channel**. **Held On All Sequence** (default): the channel is written with the **Arm On Value** / **Safety On Value** in every frame of every sequence, after rendering, so the machine keeps its heat or pressure between shots and no effect changes it. **Follows Fire**: on only while a pixel effect fires the head (needs **Allow Pixel Effects To Fire**; Check Sequence warns if that is off). **DMX Effect Only**: only the DMX effect sets it. |
| **Arm Channel Position** / **Safety Channel Position** | **One Per Head** (default): each head has its own arm or safety channel. **Shared, Before the Heads** / **Shared, After the Heads**: one channel for every head, for units with several outputs and a single arm or safety channel, placed before or after all the heads' channels. A shared channel is always held. |

> [!NOTE]
> The **Enable SFX Output (flame, spark, CO2)** setting in [Preferences › Output](Preferences-Output#enable-sfx-output) is off by default. While it is off, xLights sends 0 on every channel of every Flame, Cold Spark and CO2 Jet model when outputting to the lights, so a sequence can be tested with the machines connected. It does not change the rendered sequence or a `.fseq` played by FPP.

## Fountain

A line or ring of variable-height water jets. Each nozzle has a pump (height) channel, an optional on/off valve and optional RGB or RGBW lights. The preview draws the water as a spray of drops, or as a smooth laminar stream, coloured by the lights. Water landing back at the nozzles' height splashes up and spreads in rings of foam. Unlit water is drawn a pale blue, as it still catches some light.

| Setting | Meaning |
| --- | --- |
| **Valve Channel** | An on/off channel per nozzle. 128 and above opens the valve. Off by default. Without it, the pump alone turns the water on and off. |
| **Lights** | **None**, **RGB** or **RGBW** light channels per nozzle. Default **RGB**. |
| **Pump Response (ms)** | Time for the pump to go from off to full height. Default 1000. |
| **Stream** | **Spray**: a jet of separate drops. **Laminar**: one smooth, unbroken rod of water, like leaping-jet nozzles. Default **Spray**. |
| **Splash** | Water landing back at the nozzles' height splashes up and spreads in rings of foam. Turn off when the water lands somewhere else. On by default. |
| **Min Valve Cycle (ms)** | With a valve channel. Check Sequence warns when a valve opens again sooner than this after it last opened. Fast fountain valves manage about 100 ms; irrigation (pilot-operated) valves need 1000-2000 ms. 0-10000, default 250. 0 turns the check off. |
| **Min Pump Restart (s)** | Without a valve channel. Check Sequence warns when a pump is started again sooner than this after it stopped. Pump makers ask for at least about 10 s off between starts. 0-600, default 10. 0 turns the check off. |

Channels per nozzle: **Height** (+ **Height Fine** with 16 Bit Height), **Valve**, **Pan**, **Tilt**, **Red**, **Green**, **Blue** (+ **White** for RGBW), each only when turned on.

<!-- SCREENSHOT: House Preview of a Fountain in a Line with RGB lights during a Bars effect on Per Head, showing spray jets of different heights and colours and the foam splash -->

## Cold Spark

A line or ring of cold spark machines. Each head has an output (height) channel, or an on/off fire channel, and an optional arm channel: the heat or safety channel most machines need before they fire. The preview draws sparks that hang in the air, drift down and burn out.

| Setting | Meaning |
| --- | --- |
| **Fire Mode** | **Variable Height**: the output channel sets the spark height (and the height settings above are shown). **On/Off**: the machine fires at full height once the channel reaches **Fire At Value**, and a pixel effect writes 255. Default **Variable Height**. |
| **Fire At Value** | On/Off only. The lowest output value that fires the machine (e.g. 112). 0-254; 0 means 128. |
| **Arm Channel** | A channel (per head, or shared: see **Arm Channel Position**) that must hold a value inside the arm window before the machine fires (the heat or safety channel on most machines). On by default. |
| **Arm Window Min** | The lowest arm value that heats / enables the machine. Check the machine's manual: makers differ (e.g. 240-255, 50-200, 50-100). 0-255, default 240. |
| **Arm Window Max** | The highest arm value that heats / enables the machine. On some machines a value above the window is an emergency stop. 0-255, default 255. |
| **Arm On Value** | The value written to the arm channel while it is on (held, or while a head fires). Kept inside the arm window. 0-255, default 250. |
| **Spark Burn Time (ms)** | How long the longest-lived sparks glow before burning out. 100-10000, default 1500. |
| **Ignition Delay (ms)** | How long after the trigger the sparks appear (some machines take 0.6-1 s). The preview draws them that late. 0-5000, default 0. |
| **Min Trigger (ms)** | Check Sequence warns about a trigger shorter than this, too short for the machine to respond to. 0-10000, default 0. 0 turns the check off. |
| **Max Fire (s)** | Check Sequence warns about firing longer than this without a break. 0-600, default 30. 0 turns the check off. |
| **Min Time Between Shots (s)** | Check Sequence warns when a head fires again sooner than this after its last shot; firing too often locks some machines out. 0-600, default 0. 0 turns the check off. |
| **Warm-Up Time (s)** | With an arm channel. How long the machine needs after its arm channel comes on before it fires. Check Sequence warns about firing sooner. 0-1800, default 300. 0 turns the check off. |

In the preview a head only throws sparks while its arm channel is inside the window. Channels per head: **Height** (+ **Height Fine**), or **Fire** with **Fire Mode** *On/Off*, **Arm** (unless shared), **Pan**, **Tilt**.

<!-- SCREENSHOT: House Preview of a 4-head Cold Spark line firing, with sparks hanging and drifting down -->

## Flame

A line or ring of flame projectors with on/off or variable-height fire and an optional safety channel. The preview draws a shader-drawn flame that flares up, flickers and burns off. The **Poofer** style rolls each burst off as a fireball that floats up and burns out, so quick poofs leave a train of rising fireballs.

| Setting | Meaning |
| --- | --- |
| **Fire Mode** | **On/Off**: 128 and above fires a full-height flame (most projectors). **Variable Height**: the value sets the flame height (and the height settings above are shown). Default **On/Off**. |
| **Safety Channel** | A channel (per head, or shared: see **Safety Channel Position**) that must hold a value inside the safety window before the unit fires. On by default. |
| **Safety Window Min** | The lowest safety value that arms the unit. Check the unit's manual: makers differ (e.g. 102-153, 153-204, 50-200, 128-255). 0-255, default 102. |
| **Safety Window Max** | The highest safety value that arms the unit. On many units a value above the window (often 255) is an emergency stop. 0-255, default 204. |
| **Safety On Value** | The value written to the safety channel while it is on (held, or while a head fires). Kept inside the safety window. 0-255, default 153. |
| **Flame Style** | **Projector**: a column of flame that dies away when the fire stops. **Poofer**: each burst rolls off as a fireball that floats up and burns out. Default **Projector**. |
| **Burn-Off Time (s)** | Poofer only. How long a released fireball burns as it rises. 0.2-5, default 1.2. |
| **Rise Speed (m/s)** | Poofer only. How fast a fireball starts floating up; it slows as it cools. 0-10, default 3. |
| **Max Burn (s)** | Check Sequence warns about a single burn longer than this. 0-600, default 5. 0 turns the check off. |
| **Max Duty (%)** | Check Sequence warns when a head burns more than this share of any minute. 0-100, default 50. 0 or 100 turns the check off. |
| **Max Burn, All Heads (s)** | Shown with more than one head. Check Sequence warns when every head burns at once for longer than this; units with several outputs often allow much less then. 0-600, default 0. 0 turns the check off. |
| **Require Safety** | Check Sequence warns when a flame model with no safety channel fires. Turn off for a unit that has no safety channel. On by default. |

In the preview a head only fires while its safety channel is inside the window. Channels per head: **Fire** (+ **Fire Fine** with Variable Height and 16 Bit Height), **Safety** (unless shared), **Pan**, **Tilt**.

<!-- SCREENSHOT: House Preview of a Flame model in Poofer style mid-sequence, showing a burst column and two fireballs rising above it -->

## CO2 Jet

A line or ring of CO2 jets. Each jet has one on/off valve channel: 128 and above opens it. The preview draws a white jet of vapour that shoots up, billows out at the top and is gone within a second or so of the valve closing.

| Setting | Meaning |
| --- | --- |
| **Min Valve Cycle (ms)** | Check Sequence warns when a valve opens again sooner than this after it last opened. 0-10000, default 100. 0 turns the check off. |
| **Max Blast (s)** | Check Sequence warns about a single blast longer than this. 0-600, default 3. 0 turns the check off. |

The CO2 Jet has no height channel, so **16 Bit Height**, **Height Curve**, **Start Value** and **Max Value** are not shown. **Max Height (m)** (default 6) is how high the vapour jet reaches. Channels per jet: **Valve**, **Pan**, **Tilt**.

<!-- SCREENSHOT: House Preview of a 3-jet CO2 line, middle jet firing a white vapour column -->

## Smoke Machine

A line or ring of smoke (fog) machines. Each machine has an output channel (8 or 16 bit): more output throws the smoke further and makes it thicker. The preview draws smoke that blows out of the nozzle and spreads into a drifting cloud or, for low fog, settles into a layer along the ground. The machine leans 80 degrees by default (**Fixed Tilt**), as most machines blow out sideways.

| Setting | Meaning |
| --- | --- |
| **Throw (m)** | How far the smoke blows at full output (the Max Height setting of the other models). Default 3. |
| **Response (ms)** | Time for the output to build from off to full. Default 300. |
| **Smoke Style** | **Fog**: drifts and slowly rises. **Low Fog**: chilled smoke that sinks and spreads along the ground. Default **Fog**. |
| **Max Run (s)** | Check Sequence warns when a machine runs longer than this without a break. 0-3600, default 30. 0 turns the check off. |

Channels per machine: **Output** (+ **Output Fine** with 16 Bit Height), **Pan**, **Tilt**.

<!-- SCREENSHOT: House Preview with two Smoke Machines, one Fog and one Low Fog, showing the drifting cloud and the ground layer -->

## Check Sequence limits

[Tools › Check Sequence](Menus-Tools#check-sequence) reads the rendered output of every model on this page and warns, in the **Sequence Issues** section, when the sequence asks the hardware for something it can't do or shouldn't be asked to do. The limits are the model's own settings, so set them from the hardware's manual. Each warning names the model, the heads, how many times it happens and the first time.

| Model | Warns when | Setting |
| --- | --- | --- |
| Fountain (with valve) | A valve opens again too soon after it last opened (water hammer, valve wear) | **Min Valve Cycle (ms)** |
| Fountain (no valve) | A pump starts again too soon after it stopped (overheats and wears the pump; a valve channel is better for fast on/off) | **Min Pump Restart (s)** |
| Cold Spark | The output is on while the arm channel is outside its window, so the machine won't fire | **Arm Window Min** / **Max** |
| Cold Spark | It fires too soon after its arm channel came on. A head armed from the very first frame is not checked, in case the machines were warmed up before the sequence | **Warm-Up Time (s)** |
| Cold Spark | A trigger is too short for the machine to respond to | **Min Trigger (ms)** |
| Cold Spark | It fires too long without a break | **Max Fire (s)** |
| Cold Spark | A head fires again too soon after its last shot (firing too often can lock the machine out) | **Min Time Between Shots (s)** |
| Flame | The fire channel is on while the safety channel is outside its window, so the unit won't fire | **Safety Window Min** / **Max** |
| Flame | It fires, but the model has no safety channel | **Require Safety** |
| Flame | A single burn is too long | **Max Burn (s)** |
| Flame | A head burns more than the allowed share of a minute | **Max Duty (%)** |
| Flame | Every head burns at once for too long | **Max Burn, All Heads (s)** |
| Cold Spark, Flame, CO2 Jet | The model lets pixel effects fire it (a model setting warning, shown even without rendered output) | **Allow Pixel Effects To Fire** |
| Cold Spark, Flame | The arm or safety is set to follow fire, but pixel effects can't fire the model, so only the DMX effect sets it | **Arm Mode** / **Safety Mode** |
| CO2 Jet | A valve opens again too soon for a separate shot | **Min Valve Cycle (ms)** |
| CO2 Jet | A single blast is too long (long blasts can freeze the valve and hose, and empty the tank fast) | **Max Blast (s)** |
| Smoke Machine | A machine runs too long without a break (most can't keep their heater up and start to sputter) | **Max Run (s)** |

> [!IMPORTANT]
> These checks read the rendered sequence data. Render the sequence before running Check Sequence; if there is no rendered output, the report says the timing was not checked.

<!-- maintained-in-wiki: updated for xLights 2026.23 from source (src-core/models/DMX/DmxEmitter.cpp/.h, src-core/render/RenderEngine.cpp, src-core/outputs/OutputManager.cpp, src-ui-wx/preferences/OutputSettingsPanel.cpp, DmxFountain.*, DmxColdSpark.*, DmxFlame.*, DmxCO2.*, DmxSmoke.*, src-ui-wx/modelproperties/adapters/DmxEmitterPropertyAdapter.cpp, Dmx{Fountain,ColdSpark,Flame,CO2,Smoke}PropertyAdapter.*, src-ui-wx/layout/LayoutPanel.cpp, src-core/diagnostics/SequenceChecker.cpp, README.txt); originally from manual new page -->
