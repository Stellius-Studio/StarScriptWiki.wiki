## Description

Create and fill a temporary chest inventory using a typed skill value. `op=open` shows it to the targeted player or caster.

| Attribute | Description | Default |
| --- | --- | --- |
| op | `create`, `set`, `clear`, `open`, `track`, or `untrack`. | `create` |
| var | Skill variable holding the inventory. `untrack` uses the inventory from the event. | `inventory` |
| rows | Chest rows, from 1 through 6. Supports a typed value or an `=`-prefixed Mythic expression. | `3` |
| title | Inventory title. | `Chest` |
| slot | Zero-based slot for `set` or `clear`. Accepts a typed number or an `=`-prefixed Mythic expression. | Required for those operations |
| item / choices | Item descriptor, or a nonempty list for `set`. StarScript chooses a fresh entry from `choices` on each cast. Use either option. | Empty |
| group | Group name for `track` / `untrack`. Group IDs use 1–128 lowercase letters, digits, underscores, or hyphens. | Empty |

Set stock with the same descriptors as [openstarinventory](Skills-Mechanics-openstarinventory). Use `Returns: inventory` to pass an inventory back from a typed function. One player can view a temporary inventory at a time. When the view closes, StarScript returns player deposits.

Use [hasscriptinventory](Skills-Conditions-hasscriptinventory) in click, drag, open and close handlers to identify tracked inventories. Run `op=untrack` from an inventory event to remove its group. For clicks, the group belongs to the inventory the player clicked.

```yaml
Skills:
- scriptinventory{op=create;var=notes;rows=1;title=Workshop Notes}
- scriptinventory{op=set;var=notes;slot=0;item=PAPER}
- scriptinventory{op=track;var=notes;group=workshop}
- scriptinventory{op=open;var=notes} @self
```
