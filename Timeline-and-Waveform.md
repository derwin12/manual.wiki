# Timeline and Waveform

[Sequencer Tab](Sequencer-Tab) › **Timeline and Waveform**

## Timeline and Waveform

The top of the sequencer shows the **timeline** (the time scale used by the waveform and the grid) and, below it, the **waveform** of the sequence's audio.

![Timeline with a play range and the waveform with the matching range highlighted](images/sequencer/timeline-and-waveform.png)

You can select an area on the timeline - shown by the arrows - and play that section once, independently of any range selected on the waveform. When it finishes the arrows disappear and the waveform range is kept. Clicking anywhere on the timeline, or dragging out a range on it, starts playing without losing the waveform selection.

### Zoom In and Zoom Out

- Double-click the waveform to zoom in; keep double-clicking until the zoom suits you. Hold **Shift** (or **Ctrl**) while double-clicking to zoom out.
- Use the **Zoom In** / **Zoom Out** buttons on the View toolbar or the **View** menu, or the **+** and **-** keys.
- Hold **Ctrl** (Cmd on macOS) and turn the mouse wheel over the waveform or grid.
- Right-click the timeline and choose **Reset Zoom**, or **Zoom to Selection** when a range is selected on the timeline.

When a sequence is opened the timeline is fitted so that the whole sequence fills the width of the sequencer. You can zoom out further to see effects that lie beyond the end of the sequence (for example after shortening it), so they stay reachable.

### Scroll Left/Right

Hold **Shift** and turn the mouse wheel over the waveform or the grid to scroll left or right. **Ctrl+Shift+0** to **9** jumps to 0%, 10% ... 90% of the way through the song.

### Playing

While playing, a vertical line through the waveform and grid marks the current position. The status bar shows the time from the start of the sequence and the frames per second being output.

Select a range on the waveform to play only that section. Move the mouse to either edge of the highlighted range and a hand appears so you can drag the edge.

| Control | What it does |
|---|---|
| **Play** / **Space** | Plays from the start position, or the selected range. **Space** toggles play and pause |
| **Pause** | Pauses; pressing it again continues from where it stopped |
| **Stop** | Stops and returns the start position to the beginning |
| **First Frame** / **Last Frame** | Jump to the start or the end of the sequence (**Home** / **End**) |
| **Replay Section** | Plays the highlighted range over and over |

Clicking an effect in the grid does not change the waveform's play range. Double-click in the grid to clear the waveform range and move the start position to where you double-clicked.

Playback speed (**Play Full Speed**, 1.5x, 2x, 3x, 4x, 3/4, 1/2, 1/4) and volume are on the [Audio menu](Menus-Audio).

### Time Display Format

The timeline normally shows minutes:seconds.milliseconds. Tick **Show Alternate Timing Format** in **Preferences › Effects Grid** to show seconds and milliseconds instead.

### Audio Scrubbing

Hold **Ctrl** and drag across the waveform with the left mouse button. The audio plays as you move, so you can go backwards and forwards over a short section to pick out a note, a beat or a word.

### Waveform Display Options

Right-click the waveform for these options:

| Item | What it does |
|---|---|
| **Render Selected Region** | Renders the selected range (only shown when a range is selected) |
| **Raw waveform** | The normal view of the audio |
| **Bass**, **Treble**, **Alto waveform** | Filtered to that frequency band |
| **Custom filtered waveform** | Filtered to a frequency range you choose |
| **Non Vocals waveform** / **Vocals waveform (center extract)** | Removes, or emphasises, centre-panned content such as a lead vocal |
| **Perceptual (LUFS)** | A loudness envelope that follows what the ear hears, useful on heavily compressed tracks |
| **Stem - Drums / Bass / Other / Vocals (ML)** | Machine-learning stem separation: see and hear just one part of the mix. Windows and Linux also offer **Stem - Guitar** and **Stem - Piano** |
| **Classify Audio...** | macOS only: detects sound classes (drums, vocals, guitar ...) and scales the waveform to where the chosen class is present |
| **Double height waveform** | Makes the waveform taller |
| **Show onsets** | Overlays markers at detected percussive onsets |
| **Show pitch contour** | Overlays a colour-coded pitch line, useful for vocal and melody timing |
| **View as spectrogram** | Replaces the peaks with a frequency view of the audio |
| **Audio Track** | When the sequence has alternate audio tracks, picks which one is shown and played |

The waveform and the audio you hear both follow the filter you pick, so choosing the vocal stem lets you listen to just the vocal while you set timing marks. The first time a stem filter is used you are asked to download the model into an `ai-models` folder; later uses are instant. Available options depend on the platform.

Inside the peaks, a lighter band shows the average (RMS) energy of the audio. On heavily compressed songs, where the peaks are flat across whole sections, this band still shows which parts are louder.

![The waveform right-click menu](images/sequencer/waveform-menu.png)

### Timeline Tags

![Timeline tags 1, 2 and 3 (red boxes)](images/sequencer/timeline-tags.png)

Timeline tags are bookmarks on the timeline, numbered 0 to 9. Press **Ctrl+0** to **Ctrl+9** to scroll to a tag. To add one, right-click the timeline at the place you want and choose a number. Numbers with a check mark are already placed; choosing one again moves it.

To delete a tag, right-click the timeline and choose **Delete** and the tag's number, or **All**.

![The timeline right-click menu](images/sequencer/timeline-menu.png)

The timeline right-click menu also holds the Song Structure commands. See [Song Structure Regions](Song-Structure-Regions).

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/sequencer/TimeLine.cpp, src-ui-wx/sequencer/Waveform.cpp, src-ui-wx/sequencer/MainSequencer.cpp, src-ui-wx/xLightsMain.cpp, src-ui-wx/app-shell/KeyBindings.cpp, src-ui-wx/preferences/EffectsGridSettingsPanel.cpp); originally from manual chapters/chapter-four-sequencer/timeline-and-waveform.md -->
