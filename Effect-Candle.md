# Candle Effect

[Built-in Effects](Built-in-Effects) › **Candle**

![Effect-Candle settings](images/effect-candle.png)


Simulates realistic flickering candle flames driven by wind and agility parameters.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Flame Agility | slider | 1-10 | How quickly the flame snaps to new brightness levels; higher is more erratic (default 2) |
| Wind Baseline | slider | 0-255 | Resting wind strength the simulated wind settles toward; higher increases the chance of knocking down the flame (default 30) |
| Wind Variability | slider | 0-10 | How often random wind gusts occur; higher produces more frequent gusts (default 5) |
| Wind Calmness | slider | 0-10 | Dampens the wind's effect on the flame; higher makes the flame steadier and more resistant to gusts (default 2) |
| Per node | checkbox | on/off | Gives each pixel its own independent flame simulation instead of one shared flame color |
| Use Palette | checkbox | on/off | Blends the flame color between the first two palette colors based on brightness instead of using natural orange/yellow |

Flame Agility, Wind Baseline, Wind Variability, and Wind Calmness support [value curves](Value-Curves).

## Tips

High Wind Variability combined with low Wind Calmness produces wild, frequent flickering, while a high Wind Baseline with low Wind Calmness increases the chance of the flame being knocked down. Enable `Per node` on longer strings or larger models so each pixel flickers independently rather than in unison. Enable `Use Palette` to tint the flame using the first two palette colors instead of the default orange/yellow.

Candle renders on the GPU (Metal/Vulkan) or SIMD path where available, including `Per node`, and can render frames in parallel, so many Candle effects on large models render much faster than in older releases.

## See Also

- [Built-in Effects](Built-in-Effects)
- [Fire Effect](Effect-Fire)
- [Twinkle Effect](Effect-Twinkle)
- [Value Curves](Value-Curves)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/Candle.json, src-core/effects/CandleEffect.cpp); originally generated from effectmetadata -->
