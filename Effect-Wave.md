# Wave Effect

![Effect-Wave settings](images/effect-wave.png)


Draws an animated sine, triangle, square, decaying sine, or fractal/ivy wave across the model, with fill and direction control.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Wave Type | dropdown | Sine, Triangle, Square, Decaying Sine, Fractal/ivy | Waveform shape drawn across the model. Sine produces smooth curves, Triangle creates sharp zigzags, Square makes flat-topped waves, Decaying Sine fades over time, and Fractal/ivy generates random branching patterns |
| Fill Colors | dropdown | None, Rainbow, Palette | How the area below the wave is filled. None leaves it empty, Rainbow fills with a hue gradient, and Palette fills using the effect color palette |
| Mirror Wave | checkbox | true/false | When enabled, a mirrored copy of the wave is drawn on the opposite side, creating a symmetrical pattern around the center |
| Number of Waves | slider | 0.5-10 | Number of wave cycles drawn across the buffer width. 1.0 is one full wave; fractional values draw partial waves. Higher values fit more wave cycles onto the model |
| Thickness of Wave | slider | 0-100 | Vertical thickness of the wave line as a percentage of the buffer height. Higher values draw a wider band around the wave center |
| Scale Height of Wave | slider | 0-100 | Scales the vertical amplitude of the wave as a percentage. Lower values flatten the wave; higher values make it reach closer to the buffer edges |
| Speed | slider | 0-50 | How fast the wave scrolls horizontally across the model. Higher values create faster-moving waves |
| Wave Direction | dropdown | Right to Left, Left to Right | The horizontal direction the wave scrolls. Right to Left moves the pattern leftward, Left to Right moves it rightward |
| Y Offset | slider | -250 to 250 | Shifts the wave centerline up or down from the middle of the buffer. Positive values move the wave up, negative values move it down |

When Wave Type is set to "Fractal/ivy", Number of Waves is disabled since the fractal pattern does not use a wave frequency.

## Tips

Use Fill Colors with Palette or Rainbow to create a solid colored band beneath the wave rather than just an outline. Fractal/ivy produces a randomized branching pattern each time rather than a repeating waveform, so Number of Waves has no effect on it.

## See Also

- [[Built-in-Effects]]

---
*Last updated: 2026-07-01*
