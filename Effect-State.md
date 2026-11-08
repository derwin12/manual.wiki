# State Effect

[Built-in Effects](Built-in-Effects) › **State**

![Effect-State settings](images/effect-state.png)


Displays predefined named color states from the model's State definition, selected either directly or driven by a timing track.

## Parameters

| Parameter | Type | Range | Description |
|-----------|------|-------|-------------|
| State Definition | dropdown | (the model's state definitions) | Selects which of the model's state definitions to use |
| Mode | dropdown | Default, Countdown, Time Countdown, Number, Iterate | Controls how timing track labels are interpreted: Default uses labels as state names directly; Countdown treats labels as numbers and counts down; Time Countdown counts down from a time value (MM:SS); Number displays digits for numeric values; Iterate cycles through the listed states over the timing interval |
| Color | dropdown | Graduate, Cycle, Allocate | Controls how palette colors are assigned to active states: Graduate blends through the palette over time; Cycle assigns a different palette color to each timing interval; Allocate assigns a fixed palette color based on the state's index number |
| Fade(ms) | slider | 0-1000 | Duration in milliseconds for states to fade in and out at the start and end of each timing interval; 0 = instant on/off switching |

Below State Definition, a **States** box chooses where the states come from, with two radio button/dropdown rows: **State** picks a single named state from the definition and shows it for the whole effect; **Timing Track** picks a timing track, and each timing mark's label is matched against the state names (interpreted according to **Mode**) to switch states over time.

The State effect also works on SubModels: only the nodes of the state that belong to the SubModel are lit, with node numbers translated to the SubModel's own nodes (the same translation the [Faces effect](Effect-Faces) uses on SubModels).

## Tips

Define states for the model first (see [Faces, States and SubModels](Model-Settings#faces-states-and-submodels) in Model Settings). When driving states from a timing track, make sure timing mark labels exactly match the state names configured for the model.

## See Also

- [Built-in Effects](Built-in-Effects)
- [Model Settings](Model-Settings#faces-states-and-submodels)
- [Timing Tracks](Timing-Tracks)
- [Changing An Effect](Changing-An-Effect)
- [Layer Settings](Layer-Settings)
- [Changing Color Settings](Changing-Color-Settings)
- [Faces Effect](Effect-Faces)

<!-- maintained-in-wiki: updated for xLights 2026.20 from source (resources/effectmetadata/State.json, src-core/effects/StateEffect.cpp, src-ui-wx/effectpanels/StatePanel.cpp); originally generated from effectmetadata -->
