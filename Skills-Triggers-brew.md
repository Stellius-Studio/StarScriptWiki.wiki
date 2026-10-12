## Description

Fires when a brewing cycle reaches its finalization step, before the proposed bottle results replace the brewing stand contents. The ingredient and results are snapshots of that callback, rather than proof that potions were produced.

**Availability:** Paper and Spigot. Native source: [BrewEvent](https://jd.papermc.io/paper/26.3/org/bukkit/event/inventory/BrewEvent.html).

This is a block event with no player actor. It uses a virtual caster at the brewing stand, with that location as origin and target. Use @origin for effects.

Cancellation prevents applying the brew results and consuming the ingredient at finalization. Fuel was charged when the brewing cycle began; cancellation does not refund that fuel or elapsed brew time.

`cancel=true` acts immediately after the trigger's filters match, before skill conditions and before any `delay=`. A delayed skill body cannot veto the event later. For a decision made inside skills, keep execution inline (`sync=true`) and use `cancelevent` while the callback is still active. Later plugin listeners can change the final cancellation state.

## Config

| Attribute | Description | Default |
|---|---|---|
| block / blocks / b | Match the affected block with the standard block matcher. | any |
| ingredient | Material name or comma-separated names for the ingredient. | any |
| item / result | Material name or comma-separated names matching a proposed result. Without slot, any proposed result may match. | any |
| slot | Zero-based proposed result slot, normally 0, 1, or 2; item applies to this slot when supplied. | any |
| cancel | Cancel the native action immediately when these filters match. | false |

The trigger belongs to the `Inventory` category. Enable or disable it through `Triggers.Inventory` or its case-insensitive `brew` entry. See [Triggers](Skills-Triggers) for shared trigger options.

## Skill Variables

| Variable | Description |
|---|---|
| `event-block` | The brewing stand material. |
| `event-fuel-level` | Remaining fuel level at finalization. |
| `event-result-count` | Number of proposed result slots, including empty results. |
| `event-results` | Comma-separated proposed result materials in slot order. |
| `event-ingredient` | The ingredient material before finalization. |
| `event-ingredient-amount` | The item amount at callback time. |
| `event-ingredient-object` | An independent item snapshot, present for a nonempty item. Editing it does not change the native action. |
| `event-result-0 / event-result-1 / event-result-2` | Proposed material in each result slot; available only for indices supplied by the native result list. |
| `event-result-N-amount` | Proposed stack amount for result slot N. |
| `event-result-N-object` | Independent item snapshot for nonempty result slot N; does not rewrite the brew. |

Item objects are independent snapshots for inspecting event items. Their mutation does not replace native inputs or results.

## Examples

```yaml
Skills:
- effect:particles{particle=SMOKE;amount=4} @origin ~onBrew{ingredient=NETHER_WART;cancel=true}
```
