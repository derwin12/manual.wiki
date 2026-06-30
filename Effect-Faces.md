# Faces Effect

![Effect-Faces settings](images/effect-faces.png)


Drives singing-face models that lip-sync to audio using phoneme timing data.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Phoneme | dropdown | AI, E, FV, L, MBP, O, U, WQ, etc. | Active mouth phoneme shape |
| Eyes | dropdown | Open, Closed, Happy, etc. | Eye shape |
| Face Definition | dropdown | Model face definitions | Which face preset to use |
| Timing Track | text | timing layer name | Phoneme timing track to follow |
| Use State | checkbox | true/false | Use State effect timing for phonemes |
| Suppress Shine | checkbox | true/false | Disable mouth shine overlay |

## Tips

Define face layouts in the model properties (Faces tab). Import phoneme data with **Tools > Generate Lyrics From Data**.

## See Also

- [[Built-in-Effects]]

---
*Last updated: 2026-06-30*
