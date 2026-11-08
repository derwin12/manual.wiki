# Adjust Effect

[Built-in Effects](Built-in-Effects) › **Adjust**

![Effect-Adjust settings](images/effect-adjust.png)


Post-processes channel values already rendered beneath this layer by adding, scaling, clamping, shifting, excluding, or reversing them.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Adjustment | choice | None, Adjust By Value, Adjust By Percentage, Set Minimum, Set Maximum, Set Range, Shift With Wrap By Value, Prevent Range, Reverse | The type of channel value adjustment to apply: add or scale values, clamp to a minimum/maximum/range, shift with wrap, exclude a range, or reverse brightness (default None) |
| Value 1 | spin | -255 to 255 | Primary adjustment value; its meaning depends on Adjustment (offset for Adjust By Value, percentage for Adjust By Percentage, minimum for Set Minimum, lower bound for Set Range, and so on) (default 0) |
| Value 2 | spin | -255 to 255 | Secondary value; the upper bound used by Set Range and Prevent Range (default 0) |
| Nth Channel | spin | 1-32 | Apply the adjustment to every Nth channel (1 = every channel, 2 = every other channel, etc.) (default 1) |
| Starting At | spin | 1-100 | First channel (1-based) at which to begin applying the adjustment; earlier channels are unchanged (default 1) |
| Count | spin | 0-10000 | Maximum number of channels to adjust; 0 means no limit (default 0) |

The label on Value 1 changes with the selected Adjustment: "Unused:" for None and Reverse, "Adjust by:" for Adjust By Value and Adjust By Percentage, "Minimum:" for Set Minimum, Set Range and Prevent Range, "Maximum:" for Set Maximum, and "Shift by:" for Shift With Wrap By Value. Value 1 is disabled when Adjustment is None or Reverse, since neither uses it.

Value 2 is only enabled when Adjustment is Set Range or Prevent Range (it is labelled "Maximum:" in both cases); otherwise it shows "Unused:".

## Tips

Place Adjust on a layer above other effects so it modifies their already-rendered channel values. Selecting Adjust turns on Canvas mode automatically so it can read the layers below; see [Layer Blending](Layer-Blending). Use Nth Channel, Starting At, and Count together to target a specific subset of channels rather than the whole model.

## See Also

- [Built-in Effects](Built-in-Effects)
- [Layer Blending](Layer-Blending)
- [DMX Effect](Effect-DMX)
- [Changing An Effect](Changing-An-Effect)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/Adjust.json, src-core/effects/AdjustEffect.cpp); originally generated from effectmetadata -->
