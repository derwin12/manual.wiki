# Output

[Menus](Menus) › [File](Menus-File) › [Preferences](File-Preferences) › **Output**

The **Output** page controls how xLights sends data to your controllers and which network port its API listens on.

| Setting | Meaning |
|---|---|
| **Use Frame Sync** | Send a sync packet at the end of each frame (see below) |
| **Force Local IP** | Send network output from a particular network adapter (see below) |
| **Duplicate Frames to Suppress** | **None**, **10**, **20** or **40** (see below) |
| **API Port** | **Disabled**, **Port A (49913)** or **Port B (49914)** (see below) |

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

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/preferences/OutputSettingsPanel.cpp, src-ui-wx/layout/ControllerListPanel.cpp, src-ui-wx/automation/xLightsAutomations.cpp, src-ui-wx/automation/xLightsMCPServer.cpp); originally from manual chapters/chapter-five-menus/file/settings/output.md -->
