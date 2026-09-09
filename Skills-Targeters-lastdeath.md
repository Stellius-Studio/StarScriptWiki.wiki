## Description

`@lastDeath` returns Minecraft's saved location of a player's last death. This is a location
targeter, not a player/entity targeter. Existing death history from before StarScript was
installed is supported, including saved offline-player data.

Minecraft updates this record when a death completes. During the death event itself, the
saved value can still refer to the previous death; use the death trigger's origin for the
current event location.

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
ShowMyLastDeath:
  Skills:
  - effect:particles{p=happy_villager;amount=10} @lastDeath

ShowNamedPlayerDeath:
  Skills:
  - effect:particles{p=happy_villager;amount=10} @lastDeath{player=finder17}

ShowDeathByUuid:
  Skills:
  - effect:particles{p=happy_villager;amount=10} @lastDeath{player=00000000-0000-0000-0000-000000000001}
```

## See also

- [Last slept location / last bed slept](Skills-Targeters-lastsleptlocation)
- [Targeters](Skills-Targeters)
