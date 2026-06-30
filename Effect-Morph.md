# Morph Effect

![Effect-Morph settings](images/effect-morph.png)


Animates a moving stroke from a start line to an end line — perfect for sweeping arches and lines.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| Start X1/Y1 | slider | 0-100 | Start point 1 position (%) |
| Start X2/Y2 | slider | 0-100 | Start point 2 position (%) |
| End X1/Y1 | slider | 0-100 | End point 1 position (%) |
| End X2/Y2 | slider | 0-100 | End point 2 position (%) |
| Start Length | slider | 0-100 | Initial stroke thickness |
| End Length | slider | 0-100 | Final stroke thickness |
| Duration | slider | 0-100 | Fraction of effect for animation |
| Acceleration | slider | -10 to 10 | Ease in/out curve |
| Repeat Count | slider | 0-250 | Repeat animations |
| Repeat Skip | slider | 1-100 | Frames between repeats |
| Stagger | slider | -100 to 100 | Timing offset between repeats |
| Start Link | checkbox | true/false | Lock start endpoints together |
| End Link | checkbox | true/false | Lock end endpoints together |
| Auto Repeat | checkbox | true/false | Loop until effect ends |

## Tips

Set Start X1=Start X2 and End X1=End X2 to create a vertical sweeping line. The Stagger slider creates a comet-like trail of repeats.

## See Also

- [[Built-in-Effects]]

---
*Last updated: 2026-06-30*
