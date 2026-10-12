## Description

Fires when a player selects a banner pattern from a loom's pattern buttons, before the server applies the selection and prepares its result. This is pattern selection, not a finished banner craft or a result-slot purchase.

**Availability:** Paper only. There is no Spigot fallback for this trigger. Native source: [PlayerLoomPatternSelectEvent](https://jd.papermc.io/paper/26.3/io/papermc/paper/event/player/PlayerLoomPatternSelectEvent.html).

The player is the caster, trigger, and default entity target. A block-backed loom supplies the origin and a location target; virtual inventories have no block variable.

Cancellation prevents applying this pattern-button selection and preparing its result. It does not cancel every later interaction with the loom.

`cancel=true` acts immediately after the trigger's filters match, before skill conditions and before any `delay=`. A delayed skill body cannot veto the event later. For a decision made inside skills, keep execution inline (`sync=true`) and use `cancelevent` while the callback is still active. Later plugin listeners can change the final cancellation state.

Pattern IDs come from Paper's current banner-pattern registry. The trigger avoids deprecated PatternType name, identifier, and direct key getters.

## Config

| Attribute | Description | Default |
|---|---|---|
| pattern | Full namespaced banner-pattern key, such as minecraft:creeper. | any |
| item / banner | Material name or comma-separated names for the current banner. | any |
| dye | Material name or comma-separated names for the current dye. | any |
| cancel | Cancel the native action immediately when these filters match. | false |

The trigger belongs to the `Inventory` category. Enable or disable it through `Triggers.Inventory` or its case-insensitive `loomPatternSelect` entry. See [Triggers](Skills-Triggers) for shared trigger options.

## Skill Variables

| Variable | Description |
|---|---|
| `event-inventory-type` | LOOM. |
| `event-block` | LOOM for a block-backed menu; absent for a virtual inventory. |
| `event-pattern` | Selected pattern's registry key; absent if the native pattern has no key. |
| `event-item` | Current banner input material. |
| `event-item-amount` | The item amount at callback time. |
| `event-item-object` | An independent item snapshot, present for a nonempty item. Editing it does not change the native action. |
| `event-dye` | Current dye input material. |
| `event-dye-amount` | The item amount at callback time. |
| `event-dye-object` | An independent item snapshot, present for a nonempty item. Editing it does not change the native action. |

Item objects are independent snapshots for inspecting event items. Their mutation does not replace native inputs or results.

## Examples

```yaml
Skills:
- message{m="<red>This banner pattern is locked."} @self ~onLoomPatternSelect{pattern=minecraft:creeper;cancel=true}
```
