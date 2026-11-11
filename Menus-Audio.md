# Audio

[Menus](Menus) › **Audio**

## Audio

The Audio menu sets the playback speed and volume used while you sequence. It doesn't change the audio file or what plays in your show.

| Item | What it does |
|---|---|
| **Play Full Speed** | Normal speed |
| **Play 1.5x Speed**, **Play 2x Speed**, **Play 3x Speed**, **Play 4x Speed** | Faster playback |
| **Play 3/4 Speed**, **Play 1/2 Speed**, **Play 1/4 Speed** | Slower playback |
| **Loud** | Full volume |
| **Medium** | About two thirds volume |
| **Quiet** | About one third volume |
| **Very Quiet** | About a tenth of full volume |
| **Silent** | No sound |

![Audio menu](images/menus/audio-menu.png)

### Speeds

Slower speeds are useful for fine-tuning timing to the music, especially on fast songs. Faster speeds let you look over all the effects without listening to the whole song.

Choose a speed, then click **Play**. The audio plays at that speed and the play marker moves across the waveform and grid at the same rate. The pitch is preserved at every speed, so the song still sounds in its normal key when sped up or slowed down. To go back to normal, choose **Play Full Speed**.

The speeds can also be given keys in **File › Key bindings** (one for each speed, plus increase and decrease speed); none are set by default.

### Volume

Five volume levels, from **Loud** to **Silent**. You can use them as well as, or instead of, your computer's volume control.

> [!NOTE]
> When you are screen sharing in a Zoom help meeting, set the volume to **Very Quiet**: your computer's volume control doesn't change the volume of the audio shared with the others in the meeting.

### Listening to Part of the Mix

To hear (and see) just one part of the song while you sequence - for example only the drums or only the vocal - right-click the waveform and choose a filter such as **Stem — Drums** or **Stem — Vocals (ML)**. Both the waveform and the audio you hear follow the stem you pick. Machine-learning stem separation is available on macOS 12 or later, Windows and Linux; Windows and Linux also offer **Stem — Guitar** and **Stem — Piano**, which use a larger 6-stem model downloaded the first time you pick either. Separated stems are saved as alternate audio tracks on the **Audio Tracks** tab of [Sequence Settings](Sequence-Settings), so they are kept when you close the sequence and don't need to be worked out again. **Cancel** stops a separation part way through.

> [!TIP]
> On Windows, stem separation uses the graphics card (DirectML) when it can. If a separation seems to hang or is very slow on your graphics card, make it use the CPU instead: put a file called `special.options` in your show folder (or the xLights program folder) containing
> ```xml
> <options>
>   <option name="StemSeparationCPU" value="true"/>
> </options>
> ```
> and restart xLights. The log records each stage of the separation, so if it still hangs, include the log when you ask for help ([Tools › Package Log Files](Menus-Tools#package-log-files)).

See [Waveform Display Options](Timeline-and-Waveform#waveform-display-options) for all the waveform filters (stems, vocals, LUFS, spectrogram, pitch contour, onsets and more).

## See Also

- [Timeline and Waveform](Timeline-and-Waveform)
- [Keyboard Shortcuts](Keyboard-Shortcuts)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (src-ui-wx/xLightsMain.cpp, src-ui-wx/sequencer/Waveform.cpp, src-core/media/SDLAudioOutput.cpp, src-ui-wx/app-shell/KeyBindings.cpp, src-ui-wx/sequencer/SeqSettingsDialog.cpp, src-core/media/StemSeparator.cpp, src-core/utils/SpecialOptions.cpp); originally from manual chapters/chapter-five-menus/audio.md -->
