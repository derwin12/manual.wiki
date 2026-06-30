# Video Effect

![Effect-Video settings](images/effect-video.png)


Plays a video file directly on the model with playback speed, crop, and looping options.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Filename | text | path to video file | Source video (MP4, AVI, MOV, etc.) |
| Speed | slider | -10 to 10 | Playback speed multiplier |
| Crop Left/Right/Top/Bottom | slider | 0-100 | Crop each edge (%) |
| Start Time | slider | 0 to duration | Start frame offset |
| Sync Audio | checkbox | true/false | Keep video audio in sync |
| Aspect Ratio | checkbox | true/false | Maintain aspect ratio when scaling |
| Duration Treatment | dropdown | Normal, Loop, Tile, Shrink | Behavior at video end |

## Tips

Place the video file in your show folder. Use `Loop` for music videos that are shorter than the effect duration.

## See Also

- [[Built-in-Effects]]

---
*Last updated: 2026-06-30*
