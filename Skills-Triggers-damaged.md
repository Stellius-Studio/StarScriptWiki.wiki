## Description

`~onDamaged` uses Mythic's damage binding by default. A binding with `entity=` or `entities=` and no `mob=` filter uses the original Bukkit path, including supported hanging-entity breaks. The separate player-only [damage trigger](Skills-Triggers-damage) is also available.

Add any of `damager`, `matchsource`, `weapon`, `projectile`, `cancelled`, `livevictim`, or `actor` to select the expanded Bukkit damage context automatically. Combine them with `mob` or `type`, `entity` or `entities`, `player`, `cause`, and the [universal trigger options](Skills-Scripts#universal-trigger-token-options). Each supplied filter must match.

Use `bukkit=true` if you only need the expanded skill variables or live damage context. An explicit `bukkit=false` selects the original binding even when an expanded parameter is present.

## Attributes

| Attribute | Aliases | Description | Default |
| --- | --- | --- | --- |
| bukkit | | Override how the binding selects its damage context. `true` selects expanded Bukkit entity damage. `false` selects the original binding and skips the expanded options. | Automatic when omitted |
| entity | entities | Victim entity types. Accepts namespaced types or a comma-separated list. | Any |
| mob | type | Mythic mob IDs of the victim, comma-separated. | Any |
| player | | Require a player source. On the Bukkit paths, an environmental event checks the victim. | `false` |
| cause | | Comma-separated Bukkit damage cause names. Applies to Bukkit damage bindings. | Any |
| damager | | Entity types for the damage source, comma-separated. | Any |
| matchsource | | `direct` checks the immediate damager, `resolved` checks the projectile shooter when available, and `either` accepts both. | `direct` |
| weapon | | Materials for the resolved source's main hand. | Any |
| projectile | | Projectile entity types, such as `ARROW`. Matches a projectile that caused the damage. | Any |
| cancelled | | Match the event's observed cancellation state. To observe cancelled events, leave `ignorecancelled` disabled. | Either |
| livevictim | | Require a living victim to have health remaining and apply the dragon self-damage guard. | `false` |
| actor | | `victim` casts as the victim. `linked` uses the resolved source when it is a player and uses the victim otherwise. | `victim` |

With the expanded context, the origin and default target are the victim. `@trigger` is the resolved source, or the victim when there is no source.

## Skill variables

Use `<skill.var.damage-amount>` for the base amount and `<skill.var.damage-amount-post>` for the final Bukkit amount when the expanded binding runs. `event-entity`, `event-damager`, and `event-attacker` expose types and have `-name` and `-uuid` variants. The damager resolves to a projectile shooter if present. The attacker is absent for a projectile without an entity shooter. `event-projectile` and `event-projectile-uuid` identify the projectile. `event-cause` and `event-cancelled` expose the cause and cancellation state.

The underlying damage context is live for inline entity attacks. Use MythicMobs' existing `modifyDamage` to change the amount or `cancelevent` to cancel. The damage amount variables describe the event when the binding starts.

## Examples

Match projectile damage to a specific Mythic mob when the shooter is a player. The `damager` and `matchsource` parameters select the expanded context.

```yaml
Skills:
- message{m="The dummy took <skill.var.damage-amount-post> projectile damage."} @trigger ~onDamaged{mob=TrainingDummy;entity=ZOMBIE;cause=PROJECTILE;damager=PLAYER;matchsource=resolved}
```

When all you need is the damage variables, request the expanded context explicitly.

```yaml
Skills:
- message{m="Fall damage <skill.var.damage-amount-post>"} @self ~onDamaged{bukkit=true;entity=PLAYER;cause=FALL}
```
