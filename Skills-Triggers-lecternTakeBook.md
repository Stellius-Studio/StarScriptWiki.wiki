## Description

Fires when a player clicks the lectern menu's Take Book button, before the book is removed from the lectern and returned or dropped.

**Availability:** Paper and Spigot. Native source: [PlayerTakeLecternBookEvent](https://jd.papermc.io/paper/26.3/org/bukkit/event/player/PlayerTakeLecternBookEvent.html).

The player is the caster, trigger, and default entity target. The lectern is the origin and an added location target.

Cancellation keeps the book on the lectern and prevents this take-button transfer.

`cancel=true` acts immediately after the trigger's filters match, before skill conditions and before any `delay=`. A delayed skill body cannot veto the event later. For a decision made inside skills, keep execution inline (`sync=true`) and use `cancelevent` while the callback is still active. Later plugin listeners can change the final cancellation state.

## Config

| Attribute | Description | Default |
|---|---|---|
| block / blocks / b | Match the affected block with the standard block matcher. | any |
| item / book | Material name or comma-separated names for the lectern's current book. | any |
| cancel | Cancel the native action immediately when these filters match. | false |

The trigger belongs to the `Interaction` category. Enable or disable it through `Triggers.Interaction` or its case-insensitive `lecternTakeBook` entry. See [Triggers](Skills-Triggers) for shared trigger options.

## Skill Variables

| Variable | Description |
|---|---|
| `event-block` | LECTERN. |
| `event-page` | Current zero-based lectern page. |
| `event-item` | Current lectern book material; AIR if the native event has no book. |
| `event-item-amount` | The item amount at callback time. |
| `event-item-object` | An independent item snapshot, present for a nonempty item. Editing it does not change the native action. |

Item objects are independent snapshots for inspecting event items. Their mutation does not replace native inputs or results.

## Examples

```yaml
Skills:
- message{m="<red>This book must remain on its lectern."} @self ~onLecternTakeBook{cancel=true}
```
