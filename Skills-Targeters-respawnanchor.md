## Description

`@respawnAnchor` returns the location of the last respawn anchor the player set, independently
of their current respawn point. Setting a bed or another spawn point does not erase it.
This returns the anchor block, even if it is later destroyed or runs out of charges.
Use [respawnLocation](Skills-Targeters-respawnlocation) for a currently valid respawn destination.

Anchor history is saved with player data and survives reconnects, reloads and restarts.
StarScript can recover an existing active anchor when installed, but cannot reconstruct
anchors that vanilla already replaced before tracking began.

On Spigot, an active anchor matching `world=` is checked before saved history; Paper checks
saved history first. When another plugin changes spawn points without the expected event,
that lookup order can change which anchor is returned. Spigot reads offline history from the
player's saved data. See [Paper and Spigot](Paper-and-Spigot#items-conditions-and-saved-player-data).

## Attributes

| Attribute | Description | Default |
|-----------|-------------|---------|
| `player` | Player name or UUID; accepts Mythic placeholders. | Inherited player targets, then player caster, then player trigger. |
| `world` | Loaded world name or UUID; accepts placeholders. Retrieves the last anchor recorded in this world. | Latest anchor across all worlds. |

Names resolve online players or server-cached profiles. UUIDs support saved offline players.
Duplicate inherited players are selected once. An explicit unknown or blank player/world,
missing history, or an unavailable world produces no location.

## Examples

```yaml
ShowMyAnchor:
  Skills:
  - effect:particles{p=happy_villager;amount=10} @respawnAnchor

ShowNetherAnchor:
  Skills:
  - effect:particles{p=happy_villager;amount=10} @respawnAnchor{player=finder17;world=world_nether}
```

## See also

- [Respawn location](Skills-Targeters-respawnlocation)
- [Last slept location](Skills-Targeters-lastsleptlocation)
- [Targeters](Skills-Targeters)
