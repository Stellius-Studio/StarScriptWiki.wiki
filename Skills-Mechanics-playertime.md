## Description

Sets the time displayed to a player, or restores their normal world time.
Works on Paper and Spigot. Other players and the world's actual time are unaffected.

This provides simpler set/reset syntax for personal time. MythicMobs also supports
`time{personal=true;mode=SET;amount=6000;relative=false;sync=true}`.

With `relative=false`, the displayed time stays fixed at `time=`. With
`relative=true`, `time=` is an offset from the player's world time, so their sky
continues changing as the world clock advances. `action=reset` restores normal
world time.

## Attributes

| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| action | | `set` or `reset`. Reset ignores `time=` and `relative=`. | `set` |
| time | ticks, t | Signed whole-number ticks. Supports placeholders resolved for each target at cast time. | `0` |
| relative | | Whether `time=` is an offset from world time rather than a fixed displayed time. | `false` |

Invalid actions or non-integer time values fail without changing player time.
Targets must be players. Without a targeter, the mechanic uses the caster.

## Examples

```yaml
PersonalNoon:
  Skills:
  - playertime{time=6000} @self
```

```yaml
PersonalTimeOffset:
  Skills:
  - playertime{time=<skill.var.time-offset>;relative=true} @self
```

```yaml
RestoreWorldTime:
  Skills:
  - playertime{action=reset} @self
```

## Aliases

- `setplayertime`
