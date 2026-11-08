# Duplicate Effect

[Built-in Effects](Built-in-Effects) › **Duplicate**

![Effect-Duplicate settings](images/effect-duplicate.png)


Copies the rendered effect(s) from another model (or submodel/strand) and layer onto the current model.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Model | choice | (models, submodels, and strands in the sequence) | Source model, submodel, or strand whose effects will be duplicated onto the current model |
| Layer | spin | 1-1000 | Layer number on the source model to duplicate effects from (Layer 1 is the first, bottom layer) (default 1) |
| Override duplicated Palette | checkbox | on/off | Uses this effect's color palette instead of the source effect's palette |
| Override duplicated Color settings | checkbox | on/off | Uses this effect's color settings (sparkles, brightness, etc.) instead of the source's |
| Override duplicated Layer Blending settings | checkbox | on/off | Uses this effect's layer blending and transition settings instead of the source's |
| Override duplicated Layer settings | checkbox | on/off | Uses this effect's buffer/layer settings (rotation, zoom, etc.) instead of the source's |
| Include Submodels | checkbox | on/off | Also duplicates effects from matching submodels of the source model onto the corresponding submodels of the current model (matched by name) |

## Tips

Duplicate is useful for reusing a sequence you built on one model across another model without re-creating it, or for mirroring effects between matching props. Leave the Override checkboxes unchecked to inherit the source effect's palette, color, blending, and layer settings as-is; check individual overrides only where you want this instance to diverge from the source. Use Include Submodels (added in 2026.10) when the source and destination models share the same submodel names.

The sequence checker reports a Duplicate effect whose source model, submodel or strand no longer exists, whose layer does not exist, or whose source layer has no effects.

## See Also

- [Built-in Effects](Built-in-Effects)
- [Layer Settings](Layer-Settings)
- [Layer Blending](Layer-Blending)
- [Changing Color Settings](Changing-Color-Settings)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/Duplicate.json, src-core/effects/DuplicateEffect.cpp); originally generated from effectmetadata -->
