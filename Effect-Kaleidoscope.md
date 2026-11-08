# Kaleidoscope Effect

[Built-in Effects](Built-in-Effects) › **Kaleidoscope**

![Effect-Kaleidoscope settings](images/effect-kaleidoscope.png)


Distorts the pixels in the layers below it using a mirrored/tiled kaleidoscope pattern. The **Canvas** option in [Layer Blending](Layer-Blending#canvas) must be enabled for it to work; xLights turns Canvas mode on automatically when you pick this effect.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Kaleidoscope Type | dropdown | Triangle, Square, Square 2, 6-Fold, 8-Fold, 12-Fold, Radial | Symmetry pattern used for the reflection: Triangle and Square use edge-based mirroring, 6/8/12-Fold use triangular tiling for higher-order symmetry, and Radial repeats rotational segments (default Triangle) |
| Center X | slider | 0-100 | Horizontal position of the kaleidoscope center as a percentage of the buffer width (default 50) |
| Center Y | slider | 0-100 | Vertical position of the kaleidoscope center as a percentage of the buffer height (default 50) |
| Size | slider | 2-100 | Size of the base tile that is reflected to fill the model; smaller values create more repetitions, larger values fewer, bigger reflections (default 5) |
| Rotation | slider | 0-359 | Rotates the whole kaleidoscope pattern around the center point, in degrees (default 0) |

Center X, Center Y, Size and Rotation all support [value curves](Value-Curves).

## Tips

Kaleidoscope only distorts what is beneath it, so it must sit above another effect on a layer with Canvas blending enabled; with nothing underneath there is nothing to reflect. Try animating Rotation or Size with a value curve for a continuously shifting pattern. The newer types (Square 2, 6/8/12-Fold, Radial) produce more intricate, symmetric tiling than the simpler Triangle and Square types.

The effect renders with SIMD acceleration (and Metal GPU acceleration on macOS); the Triangle and Square types in particular render much faster than in earlier versions, with the same output.

## See Also

- [Layer Blending](Layer-Blending)
- [Layer Settings](Layer-Settings)
- [Value Curves](Value-Curves)
- [Warp effect](Effect-Warp) - another effect that distorts the layers below it

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/Kaleidoscope.json, src-core/effects/KaleidoscopeEffect.cpp); originally generated from effectmetadata -->
