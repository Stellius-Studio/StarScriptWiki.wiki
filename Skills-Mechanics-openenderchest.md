## Description
Opens the target player's real enderchest to the caster. Cast with no target to open the
caster's own enderchest to themself. This is the real, live enderchest object (not a copy), so
edits made in `edit=true` mode apply directly and instantly. Useful as a moderation tool
(view/edit a player's enderchest remotely).


## Attributes
| Attribute | Aliases | Description                                              | Default |
|-----------|---------|----------------------------------------------------------------|---------|
| edit      |         | `true` allows the caster to move/take/place items; `false` cancels every click (view-only) | false |


## Examples
```yaml
Skills:
- openenderchest @PlayerByName{name=<trigger.arg1>} @trigger
```


## Aliases
None.

## Player references and offline snapshots

`player=var:arg-player` accepts a typed offlineplayer variable, cached name or UUID.
`offline=true` enables the optional logout-snapshot path when that player is offline;
`var=inventory` records the open result. Online references still use a live view.

See [offline inventory setup and controls](Skills-OfflineInventories) before enabling edits.
Offline edits use copy/replace controls and restore only the edited inventory sections on
join. They require `OfflineInventories.Enabled: true` and a recorded clean logout.
