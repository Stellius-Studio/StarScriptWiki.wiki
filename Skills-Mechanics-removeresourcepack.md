## Description
Removes a resource pack previously sent by [sendresourcepack](Skills-Mechanics-sendresourcepack).
`id=` matching that pack's own `id=` removes just that one pack, leaving any others the player has
applied untouched; omitted or blank removes every pack currently applied to the player.

Requires the PacketEvents plugin installed alongside StarScript (soft dependency) — see
[Requirements](Skills-Triggers-resourcePackResponse#requirements).


## Attributes
| Attribute | Aliases | Description                                    | Default |
|-----------|---------|---------------------------------------------------|---------|
| id        |         | The pack to remove, matching its `sendresourcepack{...;id=...}` value. | (none — removes every pack) |


## Examples
```yaml
RemoveCosmeticsPack:
  Skills:
  - removeresourcepack{id=cosmetics} @trigger
```

```yaml
# No id= - clears every pack currently applied to the player.
ClearAllPacks:
  Skills:
  - removeresourcepack @trigger
```


## See Also
- [sendresourcepack](Skills-Mechanics-sendresourcepack) — sends a pack with a removable `id=`.
- [resourcePackResponse](Skills-Triggers-resourcePackResponse) — reacts to accept/decline/load status.
