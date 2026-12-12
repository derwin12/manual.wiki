# Automation

[Advanced Features](Advanced-Features) › **Automation**

Other programs can drive xLights through its automation API: the `xlDo` command-line tool, scripts that call the REST API, AI assistants such as Claude Desktop or Claude Code through the built-in MCP server, and [Lua scripts](Lua-Scripting) run from **Tools › Run Scripts**. Since 2026.22 they can also edit the open sequence and the layout **live**, while you watch, with every change one undo step.

This page covers turning automation on, deciding who may change things, and what you see while a client works. The full list of commands and their parameters is in [xlDo Commands.txt](https://github.com/xLightsSequencer/xLights/blob/master/documentation/xlDo%20Commands.txt) in the xLights repository.

## Turning It On

Automation listens on the **API Port** set in [Preferences › Output](Preferences-Output#api-port): **Port A (49913)** (the usual choice) or **Port B (49914)**. **Disabled** turns it off. The same port serves:

| Address | Used by |
|---|---|
| `http://127.0.0.1:49913/<command>` | REST requests, for example `GET /getVersion` |
| `http://127.0.0.1:49913/xlDoAutomation` | `xlDo` and scripts that send one JSON command at a time |
| `http://127.0.0.1:49913/mcp` | MCP-aware AI assistants |

To connect Claude Code, for example:

```
claude mcp add --transport http xlights http://127.0.0.1:49913/mcp
```

The MCP server supports protocol versions 2026-07-28, 2025-11-25, 2025-06-18 and 2025-03-26, and answers with the client's own version when it supports it. Arguments a tool can't use come back as a tool error (*Invalid arguments: ...*) that the assistant can read and correct, rather than as a protocol error. Besides a general `xlights_command` tool that covers every command, it lists the common commands and every live-editing command as their own tools.

## Who May Change Things

Two settings on [Preferences › Output](Preferences-Output) decide who can reach xLights and who has to ask first.

![Preferences > Output with API Edit Approval and API Access From](images/menus/preferences-output.png)

| Setting | Choices | Meaning |
|---|---|---|
| **API Access From** | **This computer only** (default), **Other computers too** | With **This computer only**, xLights listens on 127.0.0.1, so programs on other computers can't reach it at all. Choose **Other computers too** to drive xLights from another machine |
| **API Edit Approval** | **Auto (web pages and other computers)** (default), **Always**, **Never** | Whether a change made through automation needs your approval (see below) |

What each approval mode asks about:

| Mode | Asks before |
|---|---|
| **Auto** | Web pages and other computers do anything that changes the show; any program, including one on this computer, edits the open sequence or layout live (an [edit session](#edit-sessions)). Programs on this computer can use the older commands (`addEffect`, `runScript`, uploads...) without asking |
| **Always** | Any program outside xLights changes anything |
| **Never** | Nothing. Every caller is trusted |

> [!CAUTION]
> **Never** trusts every caller, including any web page open in your browser and, with **API Access From** set to **Other computers too**, every computer on the network. They can then run scripts, upload to controllers and read the replies. **Auto** is recommended.

Scripts run inside xLights (Lua and Python from **Tools › Run Scripts**) never need approval.

When a web page or another computer tries to change something, xLights shows **Automation Edit Request**. It says who is asking (*… wants to control xLights through its automation interface*) and that, once allowed, the caller can do anything a script can: change and save sequences and the layout, render, upload to controllers, turn on output to lights and run scripts. Click **Allow** only if you started it, otherwise **Deny**. The buttons wait half a second before they respond, so a double-click meant for something else can't answer the prompt. Allowing lasts until you choose **Tools › End Automation Edit Sessions** or the caller is unused for 30 minutes. After you deny a caller, xLights won't ask about it again for 10 minutes.

A few more rules protect you from web pages:

- A web page is recognised from the headers browsers add, which a page can't remove. A page reaching xLights under a name that isn't this computer's own (for example its own domain pointed at 127.0.0.1) gets no answer at all, not even to reads, until you allow it.
- Callers that need approval can only name files inside the show folder or a media folder. Programs on this computer can name any file.
- Browser preflight (`OPTIONS`) requests are answered but never run as commands.

## Edit Sessions

A client that wants to edit the open sequence or the layout live first asks for an **edit session**. xLights shows the **Automation Edit Request** prompt, for example:

*Claude wants to edit "Song.xsq".*

The prompt also shows the client's stated purpose, where the request came from, and either *It may change any row* or *Only these rows: …* when the client limited itself to some rows. A request that includes the layout says *… and the layout (models, groups and view objects)*. Click **Allow** or **Deny**. A request that expires before you answer is withdrawn, and the status bar says so.

While a session is open the status bar shows *Automation editing allowed for: …*. A session ends when you choose **Tools › End Automation Edit Sessions**, when the sequence closes, when the client ends it, or after 30 idle minutes. A session limited to some rows can't change any other row, and it can't use undo/redo or whole-sequence edits such as the song structure or the sequence length.

> [!NOTE]
> With **API Edit Approval** set to **Never**, no edit session is needed.

## While a Client Works

Clients with an edit session show up in the Sequencer like [collaborators](Live-Collaboration). A bar above the grid lists each one with a colour swatch, its name and what it is working on (*(stopped)* once its session has ended). Hover over the name to see the list of changes it has made. The rows and time span it is working on are highlighted in its colour.

| Button | What it does |
|---|---|
| **Stop** | Ends this client's edit session. Its changes stay and can still be undone |
| **Undo last** | Takes back this client's newest change |
| **Undo all** | Takes back everything this client changed |

**Undo last** and **Undo all** take back only that client's changes, even if you have edited since. They stop, with a message, at any change whose effects you or another client changed afterwards, so nobody's work is lost. **Edit › Undo** still undoes everything in order, whoever made it.

Every live edit is one step on the normal undo history (Edit › Undo, labelled with what the client did). Layout changes go on the Layout tab's **Undo** instead. While you are in the middle of an edit, such as dragging an effect, xLights makes the client wait.

## What Automation Can Do

Every command is listed in [xlDo Commands.txt](https://github.com/xLightsSequencer/xLights/blob/master/documentation/xlDo%20Commands.txt). Since 2026.22 the live commands cover:

| Area | Commands can |
|---|---|
| **Effects** | Find effects by row, type or time; add, change, move and delete many at once; copy or move effects between rows; clear a time range. Each effect keeps a stable id for its life. Strand and node rows (`Arch 1/Strand 1/Node 3`) work too |
| **Effect settings** | List every effect type and describe its settings: exact keys, ranges, choices, value curves and every [value curve](Value-Curves) type |
| **Layers** | Insert, delete and name layers |
| **[Timing tracks](Timing-Tracks)** | Read and write timing tracks and lyrics, rebuild words and phonemes, and save beats, onsets or highlights from a music analysis as a timing track |
| **The sequence** | Edit the [song structure](Song-Structure-Regions), add, remove, reorder and hide rows, embed media, manage effect symbols, sequence faces and tags, change the length, cut time out or insert space across every row, add, rename or remove alternate audio tracks, and import another sequence with a mapping (no dialog) |
| **The layout** | Place, size and rotate models and view objects in 3D; add, rename and delete models, groups and view objects (such as a house mesh); set any [model property](Model-Settings); wire models to [controller](Controllers-Settings) ports or start channels; edit model sets; set preview backgrounds, canvas size and 2D/3D; author [submodels](Layout-Tab-SubModels), faces and states; and save the layout. Each change is one layout undo step. Sizes can be given in feet or metres when the layout has a ruler |
| **Seeing the result** | Pictures of a frame, or of the layout from the front, a 3D camera or any angle; contact sheets, MP4 clips and animated GIFs of a time range; each light's colour; render status; model positions and details, including DMX channels |
| **Music** | Analyse the audio: loudness, low/mid/high bands, beats, onsets and the song's strongest moments |
| **Show** | Save and [render](Sequencer-Tab-Rendering) the sequence, turn output to the lights on and off, and report the show folder, open sequence and controllers |

Pictures of a frame, of the layout and clips (`exportFrame`, `exportLayoutImage`, `exportClip`) are drawn on the GPU with the House Preview's own drawing, so they show pixel styles and sizes, DMX fixtures and meshes the way the House Preview does. Add `"renderer":"cpu"` to get the older picture with one dot per light at its exact colour, which is easier for seeing each light in a small picture and is the same on every computer. The reply says which drew the picture.

Layout changes are refused while the layout is locked (for example in a collaboration session without live layout) or while you are dragging, typing in the properties or have an editor open.

## On iPad

The iPad has the same automation API, off by default. Turn it on in **Settings › Automation**:

| Setting | Choices |
|---|---|
| **Automation API** | **Off**, **Port A (49913)**, **Port B (49914)** |
| **Access from** | **This iPad only**, **Other computers too** |
| **Edit approval** | **Auto (web pages and other computers)**, **Always**, **Never** |

Settings shows the address to connect to (MCP at `http://<the iPad's address>:49913/mcp`). Automation works only while xLights is on screen. To drive the iPad from a computer, set **Access from** to **Other computers too**; anything on the network can then read the show and the sequence without asking. While clients are allowed to edit, Settings lists them with an **End Automation Edit Sessions** button. On iPad, **renderAll** starts the render and returns at once; poll **getRenderStatus** until it is done.

## See Also

- [Preferences › Output](Preferences-Output)
- [Lua Scripting](Lua-Scripting)
- [Live Collaboration](Live-Collaboration)
- [Edit menu: what Undo covers](Menus-Edit#what-undo-covers)

<!-- maintained-in-wiki: updated for xLights 2026.23 from source (README.txt, documentation/xlDo Commands.txt, src-core/render/LayoutRaster.cpp, src-ui-wx/preferences/OutputSettingsPanel.cpp, src-ui-wx/automation/AutomationConsent.cpp, src-ui-wx/automation/AutomationAgentBar.cpp, src-ui-wx/automation/xLightsMCPServer.cpp, src-ui-wx/sequencer/tabSequencer.cpp, src-iPad/App/FolderConfigView.swift, src-core/render/AutomationService.cpp); originally from manual new page -->
