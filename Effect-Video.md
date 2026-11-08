# Video Effect

[Built-in Effects](Built-in-Effects) › **Video**

![Effect-Video settings](images/effect-video.png)


Plays a video file on the model, with options to sync to the sequence audio, crop, and control duration/speed.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Sync to audio file | checkbox | true/false | When enabled, uses the sequence audio file as the video source and synchronises video playback to the audio timeline position. Overrides the picked video file, Start Time, Duration Treatment, and Speed. |
| Start Time | slider | 0 to the video's length (seconds) | Timestamp in seconds within the video file to begin playback from, for skipping an intro or starting mid-video. The slider's maximum is set to the picked video's length once it has been read. |
| Duration Treatment | dropdown | Normal, Normal No Blue, Loop, Slow/Accelerate, Manual, Manual and Loop | How the video's duration maps to the effect duration. Normal plays at native speed; Loop repeats the video; Slow/Accelerate stretches or compresses playback to fit; Manual allows explicit Speed control. |
| Speed | slider | -10 to 10 | Playback speed multiplier (default 1). Only enabled when Duration Treatment is Manual or Manual and Loop and Sync to audio file is off. Negative values play the video in reverse. Supports a value curve for acceleration effects. |
| Maintain Aspect Ratio | checkbox | true/false | When enabled, the video is scaled to fit within the buffer while preserving its original aspect ratio, adding black bars if needed. |
| Crop Left | slider | 0-100 | Percentage of the video frame to crop from the left edge. |
| Crop Right | slider | 0-100 | Percentage of the video frame visible from the left edge; values less than 100 crop the right side of the video. |
| Crop Top | slider | 0-100 | Percentage of the video frame visible from the bottom edge; values less than 100 crop the top of the video. |
| Crop Bottom | slider | 0-100 | Percentage of the video frame to crop from the bottom edge. |
| Sample spacing | slider | 0-200 | Pixel spacing used when sampling the video frame onto the model. 0 scales the image to fit; values above 0 sample the image, skipping pixels for a coarser look. |

The panel also has three rows that are not plain settings:

- **Video file** (below Sync to audio file): **Select** and **Clear** buttons, an animated preview of the first second of the video, and the file name.
- **Duration** (below Start Time): the picked video's length, and a **Match Effect To Video Duration** button that resizes the effect on the timeline to that length.
- **Transparent Black** (below Crop Bottom): a checkbox with a brightness threshold slider (0-300). When checked, video pixels darker than the threshold are made transparent so the layers below show through.

When **Sync to audio file** is enabled, the file selection, Start Time, Duration Treatment and Speed are disabled, since playback is driven entirely by the sequence's audio file and timeline. Crop Left, Crop Right, Crop Top and Crop Bottom support [value curves](Value-Curves).

## Tips

Place the video file in your show folder before selecting it. Use the "Match Effect To Video Duration" button to quickly size the effect to the video's native length, then switch Duration Treatment to Loop or Slow/Accelerate if the effect needs to run longer or shorter than the source video.

Animated GIFs belong in the [Pictures effect](Effect-Pictures), which plays every GIF frame correctly. If an older sequence used a GIF in a Video effect, **Check Media...** in the [Media tab of Sequence Settings](Sequence-Settings#media) flags it, and its **Convert Video Now...** button turns that Video effect into a Pictures effect. Each video file is decoded once per output size and shared between effects that use it, so many effects on the same clip, even a 4K one, use far less memory than before.

## See Also

- [Built-in Effects](Built-in-Effects)
- [Value Curves](Value-Curves)
- [Changing An Effect](Changing-An-Effect)
- [Layer Settings](Layer-Settings)
- [Sequencer Rendering](Sequencer-Tab-Rendering)
- [Pictures Effect](Effect-Pictures)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/Video.json, src-core/effects/VideoEffect.cpp, src-ui-wx/effectpanels/VideoPanel.cpp); originally generated from effectmetadata -->
