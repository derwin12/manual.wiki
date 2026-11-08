# Strobe Effect

[Built-in Effects](Built-in-Effects) › **Strobe**

![Effect-Strobe settings](images/effect-strobe.png)


Rapid random strobe flashes with configurable count, duration, and flash shape.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Number Strobes | slider | 1-300 | How many strobe flashes are active at the same time. Higher values create a denser strobe field. |
| Strobe Duration | slider | 1-100 | How many frames each strobe flash remains visible before fading out. Higher values make flashes linger longer. |
| Strobe Type | slider | 1-4 | Shape of each strobe flash. Type 1 is a single pixel, type 2 adds a random cross arm, type 3 is a full plus shape, and type 4 alternates between plus and X shapes. |
| Reacts to music | checkbox | true/false | When enabled, the number of active strobes scales with the current music volume level. |

## Tips

Be mindful of photosensitivity when using strobe effects in public displays. Flashes are placed at random positions using random palette colors; turn on **Reacts to music** to tie the number of flashes to the song's volume.

## See Also

- [Built-in Effects](Built-in-Effects)
- [Changing An Effect](Changing-An-Effect)
- [Layer Settings](Layer-Settings)
- [Changing Color Settings](Changing-Color-Settings)
- [Twinkle Effect](Effect-Twinkle)
- [Shimmer Effect](Effect-Shimmer)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/Strobe.json, src-core/effects/StrobeEffect.cpp); originally generated from effectmetadata -->
