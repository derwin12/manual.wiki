# Glediator Effect

![Effect-Glediator settings](images/effect-glediator.png)


Plays back pre-rendered pixel data from a Glediator, Jinx, or CSV file onto the model.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Glediator File | file picker | .gled, .out, or .csv file | Path to a Glediator (.gled), Jinx (.out), or CSV file containing pre-rendered pixel data to play back on the model |
| Duration Treatment | dropdown | Normal, Loop, Slow/Accelerate | How to handle timing when the file length differs from the effect duration: Normal stops at the end, Loop restarts from the beginning, Slow/Accelerate stretches or compresses playback to fit |

## Tips

Export pixel data from the Glediator software (or Jinx, or a CSV of frame data) and point this effect at the resulting file. If the file is shorter than the effect duration, use Loop to repeat it or Slow/Accelerate to stretch it to fill the effect; otherwise playback simply stops at the end of the file (Normal).

## See Also

- [[Built-in-Effects]]

---
*Last updated: 2026-07-01*
