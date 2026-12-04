# Edit

[Menus](Menus) › **Edit**

## Edit

The Edit menu has the usual clipboard commands plus tools that act on the whole open sequence: shifting effects in time, replacing a color, and managing Effect Symbols.

| Item | Shortcut | What it does |
|---|---|---|
| **Undo** | Ctrl+Z | Undoes the last change (see [What Undo Covers](#what-undo-covers)) |
| **Redo** | Ctrl+Y | Reapplies the change you last undid |
| **Cut** | Ctrl+X | Cuts the selected effects to the clipboard |
| **Copy** | Ctrl+C | Copies the selected effects to the clipboard |
| **Paste** | Ctrl+V | Pastes at the selected cell |
| **Shift Effects And Timing** | | Moves every effect *and* every timing mark in the sequence by a number of milliseconds |
| **Shift Effects** | | Moves every effect, but leaves the timing tracks where they are |
| **Shift Selected Effects** | | Moves only the selected effects |
| **Color Replace** | | Replaces one color with another in the effects' palettes |
| **Effect Symbol Library...** | | Lists the sequence's Effect Symbols so you can rename or delete them |
| **Convert All Symbols to Effects** | | Unlinks every effect from its symbol and removes the symbols |

On macOS the shortcuts use **Cmd** instead of Ctrl.

As an example of the clipboard commands: on the sequencer grid, select an effect and choose **Edit › Copy** (or press Ctrl+C), click the cell where you want the copy, and choose **Edit › Paste** (Ctrl+V). How the paste lines up is set by the **Paste By Time** / **Paste By Cell** buttons on the Paste toolbar. See [Changing An Effect](Changing-An-Effect) for more on copying, pasting and undo.

### Shift Effects And Timing, Shift Effects and Shift Selected Effects

These move effects in time. They are useful when the effects don't line up with the music, for example because you switched to a slightly different audio file (one with a longer or shorter lead-in), or because the lights look late compared with the preview.

Each one asks for the number of milliseconds to move (1 second = 1000 milliseconds):

- A **positive** number moves the effects to the right (later).
- A **negative** number moves them to the left (earlier).

| Item | Moves |
|---|---|
| **Shift Effects And Timing** | All effects on every model, submodel, strand and node, and all timing marks |
| **Shift Effects** | All effects, but not the timing tracks |
| **Shift Selected Effects** | Only the selected effects. An effect that would overlap an unselected effect is not moved |

> [!WARNING]
> The amount is rounded to the nearest frame of the sequence's timing (for example 25 ms or 50 ms), and effects shifted left past the start of the sequence may be shortened or deleted. Each shift is a single step that **Undo** reverses.

### Color Replace

Opens the **Replace Color** window. Pick the **Find Color** and the **Replace Color**, then click **Replace**: every palette entry in the sequence that matches the find color is changed, and xLights tells you how many colors were replaced. Tick **Selected Effects Only** to change only the effects you have selected.

The effects are not re-rendered automatically, so render (or **Render All**) afterwards to see the change.

![Replace Color window](images/menus/replace-color.png)

### Effect Symbols

An Effect Symbol is a reusable effect: define it once, link any number of effects to it, and changing one linked effect changes them all. Symbols are created from the effects grid right-click menu (**Create Symbol from Effect...**, **Link to Symbol**, **Unlink from Symbol**). See [Effect Symbols](Changing-An-Effect#effect-symbols).

- **Effect Symbol Library...** lists the symbols in the open sequence with their **Symbol Name**, **Effect Type** and number of **Linked Effects**. Use **Rename** or **Delete**; deleting a symbol that still has linked effects turns those effects into ordinary effects with their current settings.
- **Convert All Symbols to Effects** unlinks every symbol-linked effect and removes all the symbols, after telling you how many will be converted; **Undo** brings the symbols back. Use it before giving a sequence to someone running an older version of xLights that doesn't understand symbols. ([Package Sequence](Menus-Tools#package-sequence) offers to do the same for the packaged copy only.)

### What Undo Covers

**Undo** and **Redo** work on the open sequence. Besides adding, moving, changing and deleting effects, each of these is a single step that **Undo** reverses:

| Area | What can be undone |
|---|---|
| Importing | **Import Effects** in every format, including SuperStar, together with the timing tracks, models, images and faces it added (see [Import](Menus-Import)). Importing timing tracks. **Import Lyrics**, **Breakdown Phrases** / **Breakdown Words** and **Remove Words** / **Remove Phonemes** on a lyric track |
| Timing tracks | **Add Timing Track**, **Delete Timing Track**, **Rename Timing Track**, **Make Timing Track Variable**, and changing the order of timing tracks (see [Timing Tracks](Timing-Tracks)) |
| Models in the sequence | Adding, removing and reordering models in the sequence (see [Views](Sequencer-Tab-Views)) |
| Timeline | Placing, moving and deleting [timeline tags](Timeline-and-Waveform#timeline-tags) |
| Song structure | Adding, moving and deleting boundaries, editing and clearing [song structure regions](Song-Structure-Regions) |
| Sequence faces and media | Edits on the **Faces** and **Media** tabs of [Sequence Settings](Sequence-Settings#media): adding, AI-generating, renaming, embedding, extracting, removing, re-embedding and re-selecting media, Embed All / Extract All, and Bulk Find / Bulk Copy |
| Effect symbols | **Create Symbol from Effect...**, **Link to Symbol**, **Unlink from Symbol**, **Rename** and **Delete** in the **Effect Symbol Library...**, and **Convert All Symbols to Effects** |
| Whole-sequence edits | **Shift Effects And Timing**, **Shift Effects**, **Shift Selected Effects**, **Split Effect**, and **Convert To Effect** and **Promote Node Effects** on the row heading right-click menu |
| Shared show folders | Deleting a model's effects, or moving them to another model, when merging someone else's layout changes (see [Shared Show Folders](Shared-Show-Folders#a-model-the-open-sequence-uses-was-deleted)) |

Changes made by automation scripts (importing effects, clearing or cloning a model's effects, and removing media no effect uses) can be undone the same way.

The undo history has no size limit and is kept until the sequence is closed; saving doesn't clear it. On iPad the last 50 steps are kept.

> [!NOTE]
> Undo doesn't take back files written to disk: a file saved by **Extract** stays on disk after you undo the extract.

## See Also

- [Changing An Effect](Changing-An-Effect)
- [Keyboard Shortcuts](Keyboard-Shortcuts)
- [Command Palette](Command-Palette)

<!-- maintained-in-wiki: updated for xLights 2026.22 from source (src-ui-wx/xLightsMain.cpp, src-ui-wx/automation/xLightsAutomations.cpp, src-core/render/SequenceMediaCommands.cpp, src-ui-wx/color/ColourReplaceDialog.cpp, src-ui-wx/EffectSymbolDialog.cpp, src-ui-wx/sequencer/EffectsGrid.cpp, src-ui-wx/sequencer/RowHeading.cpp, src-core/render/SequenceElementCommands.h, src-core/render/SequenceMediaCommands.h, src-core/render/UndoManager.h, README.txt); originally from manual chapters/chapter-five-menus/edit.md -->
