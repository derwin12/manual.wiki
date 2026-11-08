# Command Palette

[Sequencer Tab](Sequencer-Tab) › **Command Palette**

The Command Palette is a search box for commands. Press **Ctrl+Shift+K** (**Cmd+Shift+K** on macOS), type a few letters, and run any menu command or add any effect without hunting through the menus. The shortcut works on every tab.

![The command palette with "render" typed](images/sequencer/command-palette.png)

## Opening the Palette

The palette opens near the top centre of the main window with the cursor already in the **Search commands and effects...** box, so you can start typing straight away. Press **Esc** to close it without doing anything.

The palette is not on any menu. Ctrl+Shift+K always opens it; it is also listed as the **COMMAND_PALETTE** key binding in **File › Key bindings**, where you can give it another key as well (see [Shortcuts](Sequencer-Tab-Shortcuts)).

## Searching

Type to filter the list. Matching is fuzzy: the letters you type must appear in order but need not be next to each other, so `batren` finds **Batch Render** (on the Tools menu).

- The letters that matched are highlighted in each result.
- The best matches come first. A name that contains your text exactly ranks highest (especially at the start), and letters that start a word, or run together, score better than scattered ones.
- You can also match the menu a command is on. Each result shows its menu path on the right (for example `Tools` or `View > Windows`), and typing part of that path narrows the list.

## Navigating and Running

The first result is selected automatically.

| Key / action | What it does |
|---|---|
| **Up** / **Down** | Move through the results |
| **Enter** | Run the selected result |
| Double-click | Run the clicked result |
| **Esc** | Close the palette |

If the results list has the focus and you type a letter, it goes into the search box so you can keep refining your search.

## What You Can Run

The palette lists two kinds of items:

- **Menu commands**: every *enabled* command on the xLights menu bar, including those inside submenus. Each shows the menu path it came from, and a command with a keyboard shortcut shows it as a badge. Running a command from the palette is the same as choosing it from the menu.
- **Effects**: every effect, listed under **Add Effect** with its icon. Choosing one adds the effect to the selected cell in the sequencer grid, using the current settings in the Effect Settings panel (or the effect's defaults if a different effect was showing there), and selects the new effect.

> [!NOTE]
> Only commands that are enabled when you open the palette are listed. If a command needs an open sequence or a selection, open the sequence or make the selection first.
>
> Commands that are only on a toolbar, such as **Render All**, are not in the palette.

> [!TIP]
> To add an effect from the palette, first click the cell (or drag over the range) where you want it on the effects grid.

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/CommandPaletteDialog.cpp, src-ui-wx/xLightsMain.cpp, src-ui-wx/app-shell/KeyBindings.cpp); originally from manual chapters/chapter-four-sequencer/command-palette.md -->
