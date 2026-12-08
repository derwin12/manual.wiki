# Lua Scripting

[Menus](Menus) › [Tools](Menus-Tools) › **Lua Scripting**

## Overview

xLights has a built-in [Lua](https://www.lua.org/manual/5.4/) interpreter for automating repetitive jobs - rendering, checking or packaging dozens of sequences, importing a vendor sequence into many songs, exporting model videos, uploading to FPP - without clicking through the same windows for every sequence.

Scripts drive xLights through the same automation commands that the `xlDo` command-line tool and the REST automation API use, so anything those can do, a script can do, plus some simple prompts to ask the user questions.

> [!NOTE]
> Lua scripting is aimed at users who are comfortable with a little programming. The [Lua reference manual](https://www.lua.org/manual/5.4/) covers the language itself (variables, loops, tables, functions); this page covers what xLights adds.

## The Run Scripts Window

Open it from **Tools › Run Scripts**.

![Run Scripts window](images/menus/run-scripts.png)

| Control | What it does |
|---|---|
| Script list | The `.lua` files found in the show folder's `scripts` folder and in the `scripts` folder of the xLights installation. Select one to see its description (the comment lines at the top of the file) |
| **Run** | Runs the selected script (or double-click it). Output appears in the log pane |
| **Refresh** | Scans the script folders again |
| **Clear** | Clears the log pane |
| **Download** | Lists the scripts published in the xLights repository on GitHub; tick the ones you want and they are downloaded into your show folder's `scripts` folder |

Right-click the list for **View Script** (opens it in your text editor) and **Open Folder** (opens the folder it is in).

Example scripts are published on GitHub rather than inside the installer, so they can be updated without a new xLights release: browse them at [xLights/resources/scripts](https://github.com/xLightsSequencer/xLights/tree/master/resources/scripts), or use **Download**.

![Download Scripts window](images/menus/download-scripts.png)

> [!WARNING]
> A script can change or overwrite files in your show folder (sequences, exports) and upload to your controllers. **Back up your show folder before running an unfamiliar script**, just as you would before a batch render.

## Available Scripts

These are in the repository at the time of writing (use **Download** to get them):

| Script | What it does |
|---|---|
| **BatchRenderSequence** | Opens, renders and saves each sequence you pick |
| **BatchCheckSequence** | Runs Check Sequence on each sequence you pick, opening a report for each |
| **BatchCleanupFileLocations** | Runs Cleanup File Locations on each sequence |
| **BatchPackageSequence** | Packages each sequence |
| **BatchVideoExport** | Exports the house preview video of each sequence |
| **BatchRenderExportModel** / **RenderExportModel** | Renders sequences and exports a chosen model as a video |
| **BatchCloneEffects** | Copies the effects from one model to another in each sequence |
| **BatchImportSequences** | Imports sequences or packages (`.xsq`, `.xsqz`, `.zip`, `.piz`) from any folder into a destination show, using Auto Map or a mapping file. The source and destination folders are chosen with **Browse** buttons, and the sequence list has right-click **Select All**, **Select None** and **Select Highlighted** |
| **BatchConvertVideoMedia** | Converts legacy videos (such as `.avi`) used by Video effects to a supported format, repoints the effects and saves; has a practice run that only reports |
| **MakeMaster** | Takes a view from a template sequence and makes it the Master View in the sequences you pick |
| **DeleteAllAliases** | Deletes every model alias (asks twice) |
| **UploadFPPConnect** | Uploads the FPP Connect configuration to a chosen FPP controller |
| **TestHeadlessRenderOptions** | Windows only. Renders the chosen sequences several times with different GPU rendering and hardware video decode settings, and recommends the fastest |

## Writing Scripts

### Variables

| Variable | Contains |
|---|---|
| `showfolder` | The current show folder |
| `userscripsfolder` | The `scripts` folder in the show folder |
| `systemscripsfolder` | Meant to be the `scripts` folder of the xLights installation; in 2026.20 it holds the same path as `userscripsfolder` |

Note the spelling of these two names. `require` looks in the show folder's `scripts` folder, so scripts can share code.

### Functions

| Function | Returns | What it does |
|---|---|---|
| `RunCommand(command, parameters)` | table | Runs an automation command (see below) with a table of parameters and returns the JSON response as a table |
| `PromptSequences()` | table | Lets the user pick sequence files; returns their paths |
| `ShowMessage(message)` | | Shows a message box |
| `PromptOption(question, title, button1, button2)` | string | Asks a question with two buttons; returns the label of the button clicked |
| `PromptString(message)` | string | Asks the user to type some text |
| `PromptDirectory(message, defaultPath)` | string | Asks the user to choose a folder |
| `PromptSelection(items, message)` | string | Asks the user to choose one item from a list |
| `PromptMultiSelection(items, message)` | table | Asks the user to choose several items (right-click for Select All / None / Highlighted) |
| `SplitString(text, delimiter)` | table | Splits a string into a table of strings |
| `JoinString(items, delimiter)` | string | Joins a table of strings into one string |
| `JSONToTable(json)` | table | Converts JSON text to a table |
| `TableToJSON(table)` | string | Converts a table to JSON text |
| `Log(value)` | | Writes a value (string, number, boolean or table) to the log pane |

The standard Lua `base`, `package`, `table`, `os`, `io`, `string` and `math` libraries are also available.

### Automation Commands

`RunCommand` sends one of the automation commands, for example `openSequence`, `renderAll`, `saveSequence`, `closeSequence`, `checkSequence`, `packageSequence`, `exportModel`, `exportModelWithRender`, `exportVideoPreview`, `getModels`, `cloneModelEffects`, `addEffect`, `importXLightsSequence`, `uploadFPPConfig`, `uploadSequence` and many more. Each returns a table; `res` is 200 when the command worked, and `msg` usually explains a failure.

Some useful groups of commands:

- **Importing** - `importXLightsSequence` (with `mapmethod` `file`, `auto` or `both`) and `importS5Sequence` import effects into the open sequence using a mapping file and/or Auto Map, so the same donor sequence can be applied to many songs. `importSuperStar` imports a SuperStar `.sup` file onto a model with the same options as the SuperStar import dialog; with `replace` it first clears the model's effects. `clearModelEffects` (optionally including submodels) and `removeUnusedMedia` help when re-importing after a model's size changes.
- **Exporting models** - `exportModel` and `exportModelWithRender` take a `format`, including the video formats `mp4highquality` (High Quality MP4), `losslessrgb` (Lossless RGB), `prores4444` (ProRes 4444) and `hdprores` (HD ProRes).
- **Media** - `getMedia` lists the media a sequence uses, `embedMedia` and `extractMedia` embed it in or extract it from the sequence in bulk, and `getMediaIssues` / `convertMedia` find and convert media that won't play on every platform.

Since 2026.22 they include the live-editing commands described on [Automation](Automation#what-automation-can-do); scripts run inside xLights need no edit session or approval. The full list of commands and their parameters is in [xlDo Commands.txt](https://github.com/xLightsSequencer/xLights/blob/master/documentation/xlDo%20Commands.txt) in the xLights repository.

### Example: render every sequence you pick

```lua
-- Open, render and save the sequences the user picks.
-- (The first comment lines are shown as the script's description.)

local seqs = PromptSequences()
for _, seq in ipairs(seqs) do
    local result = RunCommand('openSequence', { seq = seq, promptIssues = 'false', force = 'true' })
    if result['res'] ~= 200 then
        Log('Could not open ' .. seq .. ': ' .. (result['msg'] or ''))
    else
        RunCommand('renderAll', {})
        RunCommand('saveSequence', {})
        RunCommand('closeSequence', { quiet = 'true', force = 'true' })
        Log('Rendered ' .. seq)
    end
end
Log('Done.')
```

### Tips

- Start from a working script (one of the downloaded ones) and change it a little at a time; it is much easier to debug one changed line than a whole new script.
- Use `Log()` freely while developing to see what the script is doing at each step.
- Check `result['res']` after each `RunCommand`, and report problems with `ShowMessage` or `Log` rather than carrying on.
- Put destructive steps (overwriting sequences, uploading to controllers) behind a `PromptOption` confirmation until the script is well tested.

## See Also

- [Menus › Tools](Menus-Tools)
- [Batch Render](Menus-Tools#batch-render)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/automation/LuaRunner.cpp, src-ui-wx/automation/ScriptsDialog.cpp, src-ui-wx/automation/xLightsAutomations.cpp, documentation/Lua Scripting.md, documentation/xlDo Commands.txt, resources/scripts/*.lua); originally from manual chapters/chapter-five-menus/tools/lua-scripting.md -->
