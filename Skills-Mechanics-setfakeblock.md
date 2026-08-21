## Description
Shows a player a different block than what's really there, via PacketEvents. Purely client-side:
the server's real block at that position never changes, so server-side interaction (breaking,
placement collision, redstone, physics) still uses the REAL block underneath — only the client's
rendering diverges.

Naturally reverts once the player's client reloads that chunk (leaves render distance and comes
back, or a manual [reloadchunks](Skills-Mechanics-reloadchunks) call) — there's no automatic
"un-fake" call; send a real (matching) block string to revert immediately instead.

Targets a location — use `@self`/`@trigger`'s own location, or any other location targeter. The
skill line's caster is who SEES the illusion (must be an online player).

Requires the PacketEvents plugin installed alongside StarScript (soft dependency) — see
[Requirements](Skills-Triggers-resourcePackResponse#requirements).


## Attributes
| Attribute | Aliases | Description                                    | Default |
|-----------|---------|---------------------------------------------------|---------|
| block     |         | A Minecraft block id string (e.g. `minecraft:gold_block`, `stone` — the `minecraft:` namespace is optional). Required. | none (required) |


## Examples
```yaml
FakeSecretDoor:
  Skills:
  - setfakeblock{block=air} @trigger @location{...}
```

```yaml
# Reveal a "hidden" treasure block only to the finder.
RevealTreasure:
  Skills:
  - setfakeblock{block=gold_block} @trigger @location{...}
```


## See Also
- [reloadchunks](Skills-Mechanics-reloadchunks) — force-refresh a player's chunks (reverts a fake block early).
- [setplayerbiome](Skills-Mechanics-setplayerbiome) — the biome equivalent of a client-only illusion.
- [itemfakemodel](Skills-Mechanics-itemfakemodel) / [itemfakematerial](Skills-Mechanics-itemfakematerial) — the item equivalent of a client-only illusion, with a persistent tracked audience instead of a one-shot packet.
