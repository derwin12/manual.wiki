# Kaleidoscope Effect

![Effect-Kaleidoscope settings](images/effect-kaleidoscope.png)


Distorts the pixels in the layers below it using a mirrored/tiled kaleidoscope pattern; requires the Canvas option in Layer Blending to be enabled.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Kaleidoscope Type | dropdown | Triangle, Square, Square 2, 6-Fold, 8-Fold, 12-Fold, Radial | Symmetry pattern used for the reflection; Triangle/Square use edge-based mirroring, 6/8/12-Fold use triangular tiling for higher-order symmetry, and Radial creates rotational segment repetition (default Triangle) |
| Center X | slider | 0-100 | Horizontal position of the kaleidoscope center point as a percentage of the buffer width (default 50) |
| Center Y | slider | 0-100 | Vertical position of the kaleidoscope center point as a percentage of the buffer height (default 50) |
| Size | slider | 2-100 | Size of the base tile that gets reflected to fill the model; smaller values create more repetitions, larger values create fewer, bigger reflections (default 5) |
| Rotation | slider | 0-359 | Rotates the entire kaleidoscope pattern around the center point, in degrees (default 0) |

Center X, Center Y, Size, and Rotation all support value curves.

## Tips

Kaleidoscope only distorts what's beneath it, so it must sit above another effect on a layer with Canvas blending enabled — with nothing underneath it there is nothing to reflect. Try animating Rotation or Size with a value curve for a continuously shifting pattern. The higher-fold types (6/8/12-Fold, Radial) produce more intricate, symmetric tiling than the simpler Triangle/Square types.

## See Also

- [[Built-in-Effects]]

---
*Last updated: 2026-07-01*
