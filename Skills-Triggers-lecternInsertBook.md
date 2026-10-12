## Description

Fires when a player tries to place a book into an empty lectern, before the book is taken from the player's hand and installed in the block.

**Availability:** Paper only. There is no Spigot fallback for this trigger. Native source: [PlayerInsertLecternBookEvent](https://jd.papermc.io/paper/26.3/io/papermc/paper/event/player/PlayerInsertLecternBookEvent.html).

The player is the caster, trigger, and default entity target. The lectern is the origin and an added location target.

Cancellation leaves the lectern empty and keeps the book with the player.

`cancel=true` acts immediately after the trigger's filters match, before skill conditions and before any `delay=`. A delayed skill body cannot veto the event later. For a decision made inside skills, keep execution inline (`sync=true`) and use `cancelevent` while the callback is still active. Later plugin listeners can change the final cancellation state.

## Config

| Attribute | Description | Default |
|---|---|---|
| block / blocks / b | Match the affected block with the standard block matcher. | any |
| item / book | Material name or comma-separated names for the proposed book. | any |
| cancel | Cancel the native action immediately when these filters match. | false |

The trigger belongs to the `Interaction` category. Enable or disable it through `Triggers.Interaction` or its case-insensitive `lecternInsertBook` entry. See [Triggers](Skills-Triggers) for shared trigger options.

## Skill Variables

| Variable | Description |
|---|---|
| `event-block` | LECTERN. |
| `event-item` | Proposed book material. |
| `event-item-amount` | The item amount at callback time. |
| `event-item-object` | An independent item snapshot, present for a nonempty item. Editing it does not change the native action. |

Item objects are independent snapshots for inspecting event items. Their mutation does not replace native inputs or results.

## Examples

```yaml
Skills:
- message{m="<red>This lectern cannot accept a book."} @self ~onLecternInsertBook{cancel=true}
```
