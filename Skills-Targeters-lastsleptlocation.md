## Description

`@lastSleptLocation` returns the last place a player actually slept.
`@lastBedSlept` is an alias for the same targeter.

This is separate from the player's respawn point. Changing spawn, clicking a bed without
sleeping, or having a sleep attempt rejected does not replace the recorded location. The
record remains even if the bed is destroyed or consumed afterward.

StarScript records confirmed sleeping positions in the player's persistent data. History
survives reconnects, reloads and server restarts, starting with sleep observed after this
feature is installed. A player already asleep when StarScript starts is captured when they
leave the bed.
The sleep check uses the player's actual sleeping state and location, without a bed-material
list or a requirement that sleep sets spawn.

Minecraft's [26.3 straw beds](https://www.minecraft.net/en-us/article/minecraft-26-3-snapshot-3)
allow sleep without changing spawn. This tracking is designed for that behavior; a live
Paper 26.3 straw-bed test is still pending.

## Player selection

`player=<name or uuid>` optionally selects one player and supports Mythic placeholders.
Without it, the targeter uses inherited player targets. If none are present, it uses the
player caster, then a player trigger if the caster is not a player. Duplicate players are
selected once. An explicit unknown or blank `player=` returns no locations rather than
falling back to the caster.

Names resolve online players or profiles already cached by this server. UUIDs can also
read saved offline-player history. Unknown history or an unavailable world returns no
location. The targeter does not load worlds or search for a replacement location.

## Examples

```yaml
ShowMyLastSleep:
  Skills:
  - effect:particles{p=happy_villager;amount=10} @lastSleptLocation

ShowNamedPlayerSleep:
  Skills:
  - effect:particles{p=happy_villager;amount=10} @lastBedSlept{player=finder17}

ShowSelectedPlayerSleep:
  Skills:
  - effect:particles{p=happy_villager;amount=10} @lastSleptLocation{player=<skill.var.player_uuid>}
```

`~onBedEnter` fires before sleep begins, so an immediate query there can still return the
previous sleep location. Once sleep starts, the new position is available. Confirmation
also runs on the next tick and before waking, including brief sleep that ends sooner.

## See also

- [Last death](Skills-Targeters-lastdeath)
- [Targeters](Skills-Targeters)
