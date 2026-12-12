# Servo Effect

[Built-in Effects](Built-in-Effects) › **Servo**

![Effect-Servo settings](images/effect-servo.png)


Drives a servo channel on a [DMX servo or skull model](DMX-Model#servo) from a start position to an end position, or from the phonemes in a lyric timing track.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Base Channel | dropdown | (node names of the model) | Which channel of the DMX model to control; the list comes from the model's node names |
| 16 bit | checkbox | true/false | Outputs a 16-bit value across two channels (coarse and fine) for more precise positioning; when off, a single 8-bit channel is used (default on) |
| Use Timing Track | checkbox | true/false | Drives the servo position from the phonemes in a lyric timing track instead of the Start/End values, for lip-sync mouths and jaws (default off) |
| Timing Track | dropdown | (lyric timing tracks in the sequence) | The lyric timing track whose phonemes set the position; only enabled when Use Timing Track is checked |

Below these are the position controls:

- **Start** and **End** sliders set the servo position, 0-100% with one decimal place, at the start and end of the effect; the servo moves smoothly between them. Each has a link toggle, and Start has a [value curve](Value-Curves) button. When the Start value curve is active it drives the whole effect: the Start label changes to **Value** and the End controls are disabled.
- **Sync** (checkbox) keeps Start and End moving together, **Equal** copies Start to End, and **Swap** exchanges Start and End.

When Use Timing Track is checked and a track is chosen, all the Start/End controls are disabled, because the position comes from the phonemes.

## Tips

Name the model's servo nodes so the Base Channel list is easy to read, and use 16 bit output when your servo controller supports it for smoother, more precise motion. Use Equal and Swap to quickly set up a hold or reverse a motion.

> [!TIP]
> To move several servos together, or servos across a group of props, you don't need one Servo effect per channel. Set a Servo or Servo 3D model's **Render Style** to **Per Servo** (or put the models in a [model group](Model-Groups)) and use ordinary pixel effects such as Bars, Wave or Single Strand: each servo is one pixel, and its brightness sets the position between the servo's limits. See [Moving servos with pixel effects](DMX-Model#moving-servos-with-pixel-effects-per-servo).

> [!NOTE]
> A servo with a **Travel Time (ms)**, or a pneumatic cylinder with extend and retract times, moves no faster than that in the preview, and [Check Sequence](Menus-Tools#check-sequence) warns when the sequence asks for more. See [Servo settings](DMX-Model#servo-settings).

## See Also

- [DMX Model](DMX-Model)
- [Singing Faces](Singing-Faces) - making lyric timing tracks with phonemes
- [DMX effect](Effect-DMX)
- [Value Curves](Value-Curves)
- [Changing An Effect](Changing-An-Effect)

<!-- maintained-in-wiki: updated for xLights 2026.23 from source (src-core/models/DMX/ServoMotion.cpp, src-ui-wx/modelproperties/helpers/DmxComponentPropertyHelpers.cpp, resources/effectmetadata/Servo.json, src-core/effects/ServoEffect.cpp, src-ui-wx/effectpanels/ServoPanel.cpp); originally generated from effectmetadata -->
