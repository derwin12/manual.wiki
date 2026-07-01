# Adjust Effect

![Effect-Adjust settings](images/effect-adjust.png)


Post-processes channel values already rendered beneath this layer by adding, scaling, clamping, shifting, excluding, or reversing them.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Adjustment | dropdown | None, Adjust By Value, Adjust By Percentage, Set Minimum, Set Maximum, Set Range, Shift With Wrap By Value, Prevent Range, Reverse | The type of channel value adjustment to apply (default None) |
| Value 1 | spin control | -255 to 255 | Primary adjustment value; meaning depends on Adjustment (offset for Adjust By Value, percentage for Adjust By Percentage, minimum for Set Minimum, lower bound for Set Range, etc.); default 0 |
| Value 2 | spin control | -255 to 255 | Secondary adjustment value; upper bound used by Set Range and Prevent Range; default 0 |
| Nth Channel | spin control | 1-32 | Apply the adjustment to every Nth channel (1 = every channel, 2 = every other channel, etc.); default 1 |
| Starting At | spin control | 1-100 | First channel (1-based) at which to begin applying the adjustment; earlier channels are unchanged; default 1 |
| Count | spin control | 0-10000 | Maximum number of channels to adjust; 0 means no limit; default 0 |

The label on Value 1 changes based on the selected Adjustment: "Unused:" for None and Reverse, "Adjust by:" for Adjust By Value and Adjust By Percentage, "Minimum:" for Set Minimum and Set Range, "Maximum:" for Set Maximum, "Shift by:" for Shift With Wrap By Value, and "Minimum:" for Prevent Range.

Value 1 is disabled when Adjustment is None or Reverse, since neither uses it.

Value 2 is only enabled when Adjustment is Set Range or Prevent Range (it labels as "Maximum:" in both cases); otherwise it is unused.

## Tips

Place Adjust on a layer above other effects so it modifies their already-rendered channel values. Use Nth Channel, Starting At, and Count together to target a specific subset of channels rather than the whole model.

## See Also

- [[Built-in-Effects]]

---
*Last updated: 2026-07-01*
