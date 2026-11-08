# Sequencer Tab

The Sequencer tab is where you create and edit your light show sequences. Each row is a model, model group, submodel or timing track, and the horizontal axis is time. Effects are placed on the rows to define what each model does at each point in the song.

![The Sequencer tab with a sequence open](images/sequencer/sequencer-tab-overview.png)

---

## Interface Overview

| Area | Purpose |
|---|---|
| **Toolbars** | Main (open/save/**Render All**), Play, Windows, Paste, View, Tools, AC and the **Effects** toolbar of draggable effect icons. Show or hide each one from **View › Toolbars** |
| **Timeline and waveform** | The time scale, play range and the audio waveform. See [Timeline and Waveform](Timeline-and-Waveform) |
| **Row headings** | The names on the left: timing tracks first, then models and groups. Right-click for layer, model and timing-track commands |
| **Effects grid** | The main editing area. Drop effects here and drag, stretch, copy and paste them. See [Sequencer](Sequencer-Tab-Sequencer) |
| **Effect Settings** | Settings of the selected effect, with the **Update** and randomize buttons. See [Changing An Effect](Changing-An-Effect) |
| **Color** | The effect's palette, sparkles, brightness and colour adjustments. See [Changing Color Settings](Changing-Color-Settings) |
| **Layer Blending** | How a layer mixes with the layers below it, and the in/out transitions. See [Layer Blending](Layer-Blending) |
| **Layer Settings** | Render style, transformation, blur, sub-buffer and Roto-Zoom. See [Layer Settings](Layer-Settings) |
| **Model Preview / House Preview** | Live previews of the selected model and of the whole display |

Every panel can be shown, hidden, floated or docked. See [Windows](Sequencer-Tab-Windows).

---

## Opening a Sequence

- **File › Open Sequence** (Ctrl+O) opens an existing `.xsq` file.
- **File › New Sequence** (Ctrl+N) starts the new sequence wizard. A sequence is either a musical sequence (with an audio file) or an animation with a set duration. See [New Sequence](New-Sequence).

On macOS use Cmd instead of Ctrl.

---

## Adding Effects

1. Click a timing track's checkbox so effects snap to its marks.
2. Drag an effect icon from the **Effects** toolbar onto a model row, or select cells and press the effect's key.
3. Adjust the effect in **Effect Settings**, **Color**, **Layer Blending** and **Layer Settings**.
4. Press **Space** to play or pause.

See [Adding An Effect](Adding-An-Effect).

---

## Timing Tracks

Timing tracks divide the timeline into beats, bars, phrases, words or any marks you choose, and effects snap to them. Right-click a row heading and choose **Add Timing Track** to create one (fixed intervals, audio-generated marks, lyrics and more). See [Timing Tracks](Timing-Tracks).

---

## Layers

Each model row can hold several layers of effects. Right-click the row heading and choose **Insert Layer Above** or **Insert Layer Below** (or **Delete Layer**). Use the **Layer Blending** panel to decide how the layers mix. See [Layers](Sequencer-Tab-Layers).

---

## Rendering and Playing

xLights renders effects in the background as you edit, so the grid and previews stay up to date.

- **Render All** (toolbar button) re-renders every effect in the sequence. See [Render All](Render-All).
- Right-click a selected range of the waveform and choose **Render Selected Region** to render just that part.
- **Space** toggles play and pause; the Play toolbar also has Stop, First Frame, Last Frame and **Replay Section**.

See [Rendering](Sequencer-Tab-Rendering).

---

## Saving

- **Ctrl+S** saves the current tab (on the Sequencer tab, the sequence). **File › Save** does the same.
- **File › Save Sequence As** saves under a new name.

xLights also auto-saves a recovery copy of an open sequence at the **Auto Save Interval** set in **Preferences › Sequences** (3 minutes by default). This is a safety net, not a replacement for saving.

---

## In This Section

- [Sequencer](Sequencer-Tab-Sequencer)
- [Rendering](Sequencer-Tab-Rendering)
- [Timeline and Waveform](Timeline-and-Waveform)
- [Timing Tracks](Timing-Tracks)
- [Adding An Effect](Adding-An-Effect)
- [Changing An Effect](Changing-An-Effect)
- [Layers](Sequencer-Tab-Layers)
- [Render All](Render-All)
- [Windows](Sequencer-Tab-Windows)
- [Value Curves](Value-Curves)
- [Effect Presets](Effect-Presets)
- [Views](Sequencer-Tab-Views)
- [Models](Sequencer-Tab-Models)
- [Singing Faces](Singing-Faces)
- [Pixel Editor](Pixel-Editor)
- [Shortcuts](Sequencer-Tab-Shortcuts)
- [Command Palette](Command-Palette)
- [Song Structure Regions](Song-Structure-Regions)

## See Also

- [Built-in Effects](Built-in-Effects) - settings of each effect
- [Keyboard Shortcuts](Keyboard-Shortcuts)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/xLightsMain.cpp, src-ui-wx/sequencer/tabSequencer.cpp, src-ui-wx/sequencer/RowHeading.cpp, src-ui-wx/sequencer/Waveform.cpp, src-ui-wx/app-shell/KeyBindings.cpp, src-ui-wx/preferences/SequenceFileSettingsPanel.cpp); originally from manual chapters/chapter-four-sequencer/README.md -->
