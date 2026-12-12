# Output

[Menus](Menus) › [File](Menus-File) › [Preferences](File-Preferences) › **Output**

The **Output** page controls how xLights sends data to your controllers, which network port its API listens on, who may drive xLights through it, and whether flame, spark and CO2 machines get output.

![Preferences > Output page](images/menus/preferences-output.png)

| Setting | Meaning |
|---|---|
| **Use Frame Sync** | Send a sync packet at the end of each frame (see below) |
| **Force Local IP** | Send network output from a particular network adapter (see below) |
| **Duplicate Frames to Suppress** | **None**, **10**, **20** or **40** (see below) |
| **API Port** | **Disabled**, **Port A (49913)** or **Port B (49914)** (see below) |
| **API Edit Approval** | **Auto (web pages and other computers)**, **Always** or **Never** (see below) |
| **API Access From** | **This computer only** or **Other computers too** (see below) |
| **Enable SFX Output (flame, spark, CO2)** | Off by default. Whether xLights sends output to DMX fire machines (see below) |

## Use Frame Sync

When ticked, xLights sends a sync packet after each frame, and controllers that support it hold the new frame until the sync arrives, so all your controllers change at exactly the same moment. This can make a show look sharper, but only some controllers support it. Sync works with E1.31, ArtNET and ZCPP.

For ArtNET and ZCPP, ticking this box is enough. For E1.31 you also need to set the **E1.31 Sync Universe** in the controller properties on the Layout tab's Controllers page (it appears once sync is on). Choose a universe you aren't otherwise using. The same setting appears there as **Controller Sync**; see [Controllers](Controllers-Tab).

## Force Local IP

xLights normally picks the network interface to send data on by itself, and occasionally picks the wrong one, for example on a computer with both Wi-Fi and a wired show network. Choose the IP address of the adapter you want to use to force xLights to send from it. Choose the blank entry at the top of the list to go back to automatic.

## Duplicate Frames to Suppress

For controllers that have **Suppress Duplicate Frames** turned on in their properties, xLights skips sending a frame that is identical to the one before, which reduces network traffic and can help slow controllers keep up. This number is the most identical frames in a row that are skipped before the data is sent again anyway. The same value appears on the Layout tab's Controllers page as **Max Duplicate Frames To Suppress**; see [Controllers](Controllers-Tab#global-settings) and [Controller Settings](Controllers-Settings). xSchedule uses the same setting.

## API Port

The port xLights listens on for remote control:

* the REST Automation API, used by scripts and other programs to drive xLights,
* an MCP (Model Context Protocol) server at `/mcp` on the same port, so MCP-aware AI tools can drive xLights,
* xFade and xSchedule, for example when the Jukebox panel plays effects from them.

**Port A (49913)** is the usual choice. If you run two copies of xLights at once, set the second one to **Port B (49914)** so each can be reached separately. **Disabled** turns the listener off.

## API Edit Approval

Whether changes made through the automation API need your approval. xLights asks with an **Automation Edit Request** prompt (see [Automation](Automation#who-may-change-things)).

| Choice | Asks before |
|---|---|
| **Auto (web pages and other computers)** | Web pages and other computers change anything, and any program edits the open sequence or layout live (an edit session). The older commands from programs on this computer, such as `addEffect` or `runScript`, don't ask |
| **Always** | Any program outside xLights changes anything |
| **Never** | Nothing: the prompts are off and every caller is trusted |

> [!CAUTION]
> **Never** trusts every caller, including any web page open in your browser and, with **API Access From** set to **Other computers too**, other computers: they can run scripts and uploads and read the replies. **Auto** is recommended. Scripts run inside xLights never ask.

## API Access From

**This computer only** (the default since 2026.22) makes the API listen on 127.0.0.1, so only programs on this computer can reach it. To drive xLights from another machine, choose **Other computers too**. Other computers still need your approval to change anything unless **API Edit Approval** is **Never**.

## Enable SFX Output

While **Enable SFX Output (flame, spark, CO2)** is off (the default), xLights sends 0 on every channel of every DMX [Flame, Cold Spark and CO2 Jet](DMX-Effect-Models) model whenever it outputs to the lights, so you can test a sequence with the machines connected without firing them. Tick it when you want xLights itself to fire them.

> [!WARNING]
> This only covers what xLights sends. The rendered sequence still contains the fire data, and a `.fseq` played by FPP (or another player) is not affected.


<!-- maintained-in-wiki: updated for xLights 2026.23 from source, screenshot from xLights 2026.22.1 (src-ui-wx/preferences/OutputSettingsPanel.cpp, documentation/xlDo Commands.txt, src-ui-wx/layout/ControllerListPanel.cpp, src-ui-wx/automation/xLightsAutomations.cpp, src-ui-wx/automation/xLightsMCPServer.cpp); originally from manual chapters/chapter-five-menus/file/settings/output.md -->
