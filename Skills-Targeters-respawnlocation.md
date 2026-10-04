## Description

`@respawnLocation` previews the player's current vanilla respawn destination. It uses Paper's
validated lookup or Spigot's native lookup for the active personal respawn point, including
bed/anchor validity, safe landing space and forced spawn points. If that point is invalid or
absent, it returns the server's configured respawn-world spawn point. Previewing an anchor does
not consume a charge.

Vanilla stores one active personal respawn point. Setting a bed replaces the active anchor
and vice versa; an invalid current bed does not restore an older anchor. Historical anchors
from [respawnAnchor](Skills-Targeters-respawnanchor) do not change this decision.

The spawn fallback is the configured spawn point. Vanilla's spawn radius and safe-position
search can change the exact landing coordinates at respawn time, and plugins can change the
respawn event destination. This targeter does not fire a respawn event or predict those changes.
Validation may load the personal respawn chunk, so avoid polling this targeter every tick.

## Attributes

| Attribute | Description | Default |
|-----------|-------------|---------|
| `player` | Player name or UUID; accepts Mythic placeholders. | Inherited player targets, then player caster, then player trigger. |
| `world` | Loaded world name or UUID; accepts placeholders. Filters the resolved destination. | Any destination world. |

`world=` does not force a different respawn world or select an older historical point.
Names resolve online players or cached profiles; UUIDs support saved offline-player data.
Explicit unknown or blank player/world values and world mismatches return no location.

## Examples

```yaml
ShowMyRespawn:
  Skills:
  - effect:particles{p=happy_villager;amount=10} @respawnLocation

ShowPlayerRespawn:
  Skills:
  - effect:particles{p=happy_villager;amount=10} @respawnLocation{player=<skill.var.player_uuid>}
```

Paper uses its [validated respawn lookup](https://jd.papermc.io/paper/1.21.11/org/bukkit/OfflinePlayer.html#getRespawnLocation(boolean)).
Spigot validates through the native respawn code with anchor-charge consumption disabled.
For legacy offline player files without the newer respawn record, Spigot can fall back to
Bukkit's saved respawn location until vanilla migrates the data at the player's next login.
That fallback is not the same full native validation. See
[Paper and Spigot](Paper-and-Spigot#items-conditions-and-saved-player-data).

## See also

- [Respawn anchor](Skills-Targeters-respawnanchor)
- [Last slept location](Skills-Targeters-lastsleptlocation)
- [Targeters](Skills-Targeters)
