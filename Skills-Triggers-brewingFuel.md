## Description

Fires before a brewing stand converts an item in its fuel slot into brewing power. It is a fuel-use request, rather than a completed brew.

**Availability:** Paper and Spigot. Native source: [BrewingStandFuelEvent](https://jd.papermc.io/paper/26.3/org/bukkit/event/inventory/BrewingStandFuelEvent.html).

There is no player actor. The virtual caster, origin, and location target are at the brewing stand.

Cancellation prevents the fuel power increase and fuel-item consumption for this operation. It does not remove fuel power already stored in the stand.

`cancel=true` acts immediately after the trigger's filters match, before skill conditions and before any `delay=`. A delayed skill body cannot veto the event later. For a decision made inside skills, keep execution inline (`sync=true`) and use `cancelevent` while the callback is still active. Later plugin listeners can change the final cancellation state.

## Config

| Attribute | Description | Default |
|---|---|---|
| block / blocks / b | Match the affected block with the standard block matcher. | any |
| item / fuel | Material name or comma-separated material names for the fuel stack. | any |
| consuming | Match the native consumption flag, true or false, at callback time. | any |
| cancel | Cancel the native action immediately when these filters match. | false |

The trigger belongs to the `Inventory` category. Enable or disable it through `Triggers.Inventory` or its case-insensitive `brewingFuel` entry. See [Triggers](Skills-Triggers) for shared trigger options.

## Skill Variables

| Variable | Description |
|---|---|
| `event-block` | The brewing stand material. |
| `event-fuel-power` | Proposed brewing power from the fuel. |
| `event-consuming` | Whether the event currently requests fuel consumption. |
| `event-item` | Fuel material before consumption. |
| `event-item-amount` | The item amount at callback time. |
| `event-item-object` | An independent item snapshot, present for a nonempty item. Editing it does not change the native action. |

Item objects are independent snapshots for inspecting event items. Their mutation does not replace native inputs or results.

## Examples

```yaml
Skills:
- effect:particles{particle=SMOKE;amount=4} @origin ~onBrewingFuel{item=BLAZE_POWDER;cancel=true}
```
