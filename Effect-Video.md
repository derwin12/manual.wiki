# Video Effect

![Effect-Video settings](images/effect-video.png)


Plays a video file on the model, with options to sync to the sequence audio, crop, and control duration/speed.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Sync to audio file | checkbox | true/false | When enabled, uses the sequence audio file as the video source and synchronises video playback to the audio timeline position. Overrides the picked video file, Start Time, Duration Treatment, and Speed. |
| (Video file selection) | custom | — | Select / Clear buttons, an animated preview thumbnail, filename label, computed video duration, and a "Match Effect To Video Duration" button. |
| Start Time | slider | 0-20 (seconds) | Timestamp in seconds within the video file to begin playback from, for skipping an intro or starting mid-video. The maximum updates dynamically once the picked video has been probed. |
| (Duration display) | custom | — | Read-only display of the picked video's total duration, plus a "Match Effect To Video Duration" button that resizes the effect on the timeline to match. |
| Duration Treatment | dropdown | Normal, Normal No Blue, Loop, Slow/Accelerate, Manual, Manual and Loop | How the video's duration maps to the effect duration. Normal plays at native speed; Loop repeats the video; Slow/Accelerate stretches or compresses playback to fit; Manual allows explicit Speed control. |
| Speed | slider | -10 to 10 | Playback speed multiplier, used in Manual duration treatment mode. Negative values play the video in reverse. Supports a value curve for acceleration effects. |
| Maintain Aspect Ratio | checkbox | true/false | When enabled, the video is scaled to fit within the buffer while preserving its original aspect ratio, adding black bars if needed. |
| Crop Left | slider | 0-100 | Percentage of the video frame to crop from the left edge. |
| Crop Right | slider | 0-100 | Percentage of the video frame visible from the left edge; values less than 100 crop the right side of the video. |
| Crop Top | slider | 0-100 | Percentage of the video frame visible from the bottom edge; values less than 100 crop the top of the video. |
| Crop Bottom | slider | 0-100 | Percentage of the video frame to crop from the bottom edge. |
| (Transparent Black) | custom | 0-300 | Transparent Black checkbox with an inline brightness threshold slider. When enabled, video pixels below the threshold brightness are keyed out as transparent. |
| Sample spacing | slider | 0-200 | Pixel spacing used when sampling the video frame onto the model. 0 scales the image to fit; values above 0 sample the image, skipping pixels for a coarser look. |

When **Sync to audio file** is enabled, Start Time and Duration Treatment are disabled, since playback is driven entirely by the audio file's timeline.

## Tips

Place the video file in your show folder before selecting it. Use the "Match Effect To Video Duration" button to quickly size the effect to the video's native length, then switch Duration Treatment to Loop or Slow/Accelerate if the effect needs to run longer or shorter than the source video.

## See Also

- [[Built-in-Effects]]

---
*Last updated: 2026-07-01*
