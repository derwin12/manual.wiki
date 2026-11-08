# Fire Effect

[Built-in Effects](Built-in-Effects) › **Fire**

![Effect-Fire settings](images/effect-fire.png)


Realistic fire simulation with flames rising from a base location, supporting music-reactive growth.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Height | slider | 1-100 | How tall the flames reach; higher values extend flames further across the buffer (default 50) |
| Hue Shift | slider | 0-100 | Shifts the fire color hue; 0 is red/yellow, higher values shift toward other colors like blue or green (default 0) |
| Growth Cycles | slider | 0.0-20.0 | Number of times the fire height oscillates (grows and shrinks) over the effect duration; 0 means no oscillation (default 0.0) |
| Grow with music | checkbox | on/off | Drives flame height from audio volume instead of the Height and Growth Cycles settings (default off) |
| Location | choice | Bottom, Top, Left, Right | Which edge of the buffer the fire originates from (default Bottom) |
| Style | choice | Old Render Method, New Render Method | Rendering algorithm. Old Render Method rebuilds the whole flame every frame, so it flickers in place. New Render Method carries the flame from frame to frame so it rises and drifts like real fire, and renders far faster because the whole grid updates at once (on the GPU where available) (default New Render Method) |

When Grow with music is checked, the Height and Growth Cycles sliders are disabled, since flame height then follows the audio volume. Height, Hue Shift, and Growth Cycles support [value curves](Value-Curves).

## Tips

Set Location to Bottom and use a matrix model for classic flames. Enable `Grow with music` for bass-reactive flame height, but note this overrides the Height and Growth Cycles settings while active.

The Style setting was added in 2026.15. New Fire effects default to **New Render Method**, which uses Metal on macOS/iPad and Vulkan on Windows/Linux when available. Fire effects in sequences saved before Style existed are set to **Old Render Method** when loaded, so their look does not change - switch them to New Render Method for the more natural rising flame. Since 2026.14 the original render method is also about 3x faster, with identical output.

## See Also

- [Built-in Effects](Built-in-Effects)
- [Candle Effect](Effect-Candle)
- [Value Curves](Value-Curves)
- [Changing An Effect](Changing-An-Effect)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/Fire.json, src-core/effects/FireEffect.cpp); originally generated from effectmetadata -->
