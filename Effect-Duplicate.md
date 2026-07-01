# Duplicate Effect

![Effect-Duplicate settings](images/effect-duplicate.png)


Copies the rendered effect(s) from another model (or submodel/strand) and layer onto the current model.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Model | dropdown | (models, submodels, and strands in the sequence) | Source model, submodel, or strand whose effects will be duplicated onto the current model |
| Layer | spinner | 1-1000 | Layer number on the source model to duplicate effects from (Layer 1 is the bottom layer) |
| Override duplicated Palette | checkbox | true/false | When enabled, uses this effect's color palette instead of the source effect's palette |
| Override duplicated Color settings | checkbox | true/false | When enabled, uses this effect's color settings (sparkles, brightness, etc.) instead of the source's |
| Override duplicated Layer Blending settings | checkbox | true/false | When enabled, uses this effect's layer blending/transition settings instead of the source's |
| Override duplicated Layer settings | checkbox | true/false | When enabled, uses this effect's buffer/layer settings (rotation, zoom, etc.) instead of the source's |
| Include Submodels | checkbox | true/false | Also duplicates effects from matching submodels of the source model onto the corresponding submodels of the current model (matched by name) |

The JSON metadata declares no show/hide visibility rules for this effect — all seven settings are always visible.

## Tips

Duplicate is useful for reusing a sequence you built on one model across another model without re-creating it, or for mirroring effects between matching props. Leave the Override checkboxes unchecked to inherit the source effect's palette, color, blending, and layer settings as-is; check individual overrides only where you want this instance to diverge from the source. Use Include Submodels when the source and destination models share the same submodel names.

## See Also

- [[Built-in-Effects]]

---
*Last updated: 2026-07-01*
