## Description

Fires when a player selects a trade in the merchant menu sidebar. Selecting a recipe is not purchasing it, spending items, or earning a reward; repeated selections can occur without a purchase.

**Availability:** Paper and Spigot. Native source: [TradeSelectEvent](https://jd.papermc.io/paper/26.3/org/bukkit/event/inventory/TradeSelectEvent.html).

The player is the caster, trigger, and default entity target; the origin stays at the player. Villagers and wandering traders are added as entity targets. A standalone merchant uses CUSTOM and has no merchant entity target.

Cancellation stops the server from processing this sidebar selection and its ingredient autofill. It does not disable previously selected trades or cancel future purchases.

`cancel=true` acts immediately after the trigger's filters match, before skill conditions and before any `delay=`. A delayed skill body cannot veto the event later. For a decision made inside skills, keep execution inline (`sync=true`) and use `cancelevent` while the callback is still active. Later plugin listeners can change the final cancellation state.

## Config

| Attribute | Description | Default |
|---|---|---|
| index / trade | Zero-based trade index. | any |
| item / result | Material name or comma-separated names for the selected recipe's proposed output. | any |
| merchant | Entity type such as VILLAGER or WANDERING_TRADER, or CUSTOM for a standalone merchant. | any |
| cancel | Cancel the native action immediately when these filters match. | false |

The trigger belongs to the `Inventory` category. Enable or disable it through `Triggers.Inventory` or its case-insensitive `tradeSelect` entry. See [Triggers](Skills-Triggers) for shared trigger options.

## Skill Variables

| Variable | Description |
|---|---|
| `event-inventory-type` | MERCHANT. |
| `event-trade-index` | Requested zero-based sidebar trade index. |
| `event-merchant` | VILLAGER, WANDERING_TRADER, or CUSTOM. |
| `event-trade-uses` | Recipe use count at callback time. |
| `event-trade-max-uses` | Recipe's maximum allowed uses. |
| `event-item` | Selected recipe's proposed result material. |
| `event-item-amount` | The item amount at callback time. |
| `event-item-object` | An independent item snapshot, present for a nonempty item. Editing it does not change the native action. |
| `event-result` | Alias of event-item. |

Item objects are independent snapshots for inspecting event items. Their mutation does not replace native inputs or results.

## Examples

```yaml
Skills:
- message{m="<red>That trade cannot be selected."} @self ~onTradeSelect{index=2;cancel=true}
```
