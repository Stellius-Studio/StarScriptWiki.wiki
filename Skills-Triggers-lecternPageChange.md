## Description

Fires when a player requests a page change from a lectern's left or right page button, before Paper writes the new page into the lectern menu.

**Availability:** Paper only. There is no Spigot fallback for this trigger. Native source: [PlayerLecternPageChangeEvent](https://jd.papermc.io/paper/26.3/io/papermc/paper/event/player/PlayerLecternPageChangeEvent.html).

The player is the caster, trigger, and default entity target. The lectern is the origin and an added location target.

Cancellation stops applying this requested page change. The requested new page is zero-based and may lie outside the book's valid range before normal menu clamping.

`cancel=true` acts immediately after the trigger's filters match, before skill conditions and before any `delay=`. A delayed skill body cannot veto the event later. For a decision made inside skills, keep execution inline (`sync=true`) and use `cancelevent` while the callback is still active. Later plugin listeners can change the final cancellation state.

## Config

| Attribute | Description | Default |
|---|---|---|
| block / blocks / b | Match the affected block with the standard block matcher. | any |
| direction | Button direction: LEFT or RIGHT. | any |
| page | Requested new page number, zero-based. | any |
| item / book | Material name or comma-separated names for the book. | any |
| cancel | Cancel the native action immediately when these filters match. | false |

The trigger belongs to the `Interaction` category. Enable or disable it through `Triggers.Interaction` or its case-insensitive `lecternPageChange` entry. See [Triggers](Skills-Triggers) for shared trigger options.

## Skill Variables

| Variable | Description |
|---|---|
| `event-block` | LECTERN. |
| `event-old-page` | Zero-based page before the request. |
| `event-new-page` | Requested zero-based page, before normal clamping. |
| `event-direction` | LEFT or RIGHT. |
| `event-item` | Current lectern book material. |
| `event-item-amount` | The item amount at callback time. |
| `event-item-object` | An independent item snapshot, present for a nonempty item. Editing it does not change the native action. |

Item objects are independent snapshots for inspecting event items. Their mutation does not replace native inputs or results.

## Examples

```yaml
Skills:
- message{m="<red>The next page is sealed."} @self ~onLecternPageChange{direction=RIGHT;page=3;cancel=true}
```
