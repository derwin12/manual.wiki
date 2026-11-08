# Glediator Effect

[Built-in Effects](Built-in-Effects) › **Glediator**

![Effect-Glediator settings](images/effect-glediator.png)


Plays back pre-rendered pixel data from a Glediator, Jinx, or CSV file onto the model.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Glediator File | file picker | .gled, .out or .csv file | Path to a Glediator (`.gled`), Jinx! (`.out`) or CSV file containing pre-rendered pixel data to play back on the model |
| Duration Treatment | dropdown | Normal, Loop, Slow/Accelerate | How to handle timing when the file length differs from the effect duration: Normal stops at the end of the file, Loop restarts from the beginning, Slow/Accelerate stretches or compresses playback to fit the effect (default Normal) |

## Tips

Export pixel data from the Glediator software (or Jinx!, or a CSV of frame data) and point this effect at the resulting file. If the file is shorter than the effect duration, use Loop to repeat it or Slow/Accelerate to stretch it to fill the effect; otherwise playback simply stops at the end of the file (Normal).

On iPad, dropping a Glediator file onto the effects grid creates a Glediator effect at the spot where it is dropped.

## See Also

- [Changing An Effect](Changing-An-Effect)
- [Layer Settings](Layer-Settings)
- [Video effect](Effect-Video) and [Pictures effect](Effect-Pictures) for playing back other media

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/Glediator.json, src-core/effects/GlediatorEffect.cpp); originally generated from effectmetadata -->
