# State Effect

![Effect-State settings](images/effect-state.png)


Displays predefined named color states from the model's State definition, selected either directly or driven by a timing track.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| State Definition | dropdown | model's configured state maps (dynamic, e.g. SingleNode, NodeRange, or custom state definitions) | Selects which state definition to use from the model's configured state maps |
| State Source | custom (radio buttons) | State, Timing Track | Choose between selecting a named state directly ("State") or driving states from a timing track ("Timing Track"), where each timing mark's label is matched to a state name |
| Mode | dropdown | Default, Countdown, Time Countdown, Number, Iterate | Controls how timing track labels are interpreted: Default uses labels as state names directly; Countdown treats labels as numbers and counts down; Time Countdown counts down from a time value (MM:SS); Number displays digits for numeric values; Iterate cycles through the listed states over the timing interval |
| Color | dropdown | Graduate, Cycle, Allocate | Controls how palette colors are assigned to active states: Graduate blends through the palette over time; Cycle assigns a different palette color to each timing interval; Allocate assigns a fixed palette color based on the state's index number |
| Fade(ms) | slider | 0-1000 | Duration in milliseconds for states to fade in and out at the start and end of each timing interval; 0 = instant on/off switching |

The "State Source" control provides two paired radio button/dropdown rows: selecting the **State** radio button enables a dropdown to pick a single named state directly; selecting the **Timing Track** radio button enables a dropdown to pick a timing track, whose timing mark labels are matched against state names to drive transitions.

## Tips

Define states in the model's **States** tab before using this effect. When driving states from a timing track, make sure timing mark labels exactly match the state names configured for the model.

## See Also

- [[Built-in-Effects]]

---
*Last updated: 2026-07-01*
