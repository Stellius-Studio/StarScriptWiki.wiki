## Description

Opens a temporary inventory built by the skill. `openinventory` and `opengui` keep their original `items=` syntax. Use `openstarinventory` for the structured `contents=` option.

| Attribute | Description | Default |
| --- | --- | --- |
| title | Inventory title, with Mythic text escapes and MiniMessage. | `Inventory` |
| size | Chest size, rounded to a supported row count. | `27` |
| type | A supported Bukkit inventory type, which supplies its own size. | Chest |
| items | Comma-separated `slot:material[:amount]` entries. | Empty |
| contents | Map of zero-based slots to item IDs, item values, or item descriptors. Available on `openstarinventory`. Use either `contents` or `items`. | Empty |

A descriptor requires `material`. Optional fields are `amount` (1–99), `display`, `lore` (list of strings), `model`, `custommodel`, and `skullowner` (UUID on a player head). On close, the temporary inventory returns player-added items. Use [a Functional GUI](Skills-Menus) for a configured layout or [scriptinventory](Skills-Mechanics-scriptinventory) to build a temporary inventory in several steps.

```yaml
Skills:
- 'openstarinventory{title=Sample Chest;size=9;contents={"0":{"material":"PAPER","amount":2,"display":"Workshop Note"}}} @self'
```
