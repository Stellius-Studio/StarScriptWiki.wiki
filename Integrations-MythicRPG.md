# MythicRPG

StarScript accepts MythicRPG's native trigger names and aliases when a compatible MythicRPG build is enabled. Put the trigger at the end of a `Skills:` line, as with other script triggers. This integration is available in Free and Premium.

```yaml
CastStarted:
  Skills:
  - message{m="Casting <skill.var.event-spell>"} @self ~onRpgSpellCastStart

PartyJoined:
  Skills:
  - message{m="You joined a party."} @self ~onRpgPartyJoin
```

## Names and aliases

Use the provider's ordinary name, its alias, or a name prefixed with `Rpg` or `MythicRpg`. For example, `~onSpellCastStart`, `~onCastStart`, `~onRpgCastStart` and `~onMythicRpgSpellCastStart` select the same native cause. Names are case-insensitive.

Existing StarScript definitions keep their meaning when names overlap. `~onSpellLearn` remains the dedicated RPG API event hook; `~onRpgSpellLearn` selects RPG's native learning dispatch. Use a provider prefix when the exact native scope matters.

The supplied RPG registries define these 36 causes. Their declared aliases are accepted too.

| Family | Native names |
|---|---|
| Classes and levels | `ClassGain`, `ClassLoss`, `LevelUp` |
| Quickcast and learning | `QuickcastOpen`, `QuickcastClose`, `LearnSpell` |
| Spell casting | `SpellCooldownEnd`, `SpellCastStart`, `SpellCastComplete`, `SpellCastCancel`, `SpellCastInterrupt`, `SpellCastPushback` |
| Talents and points | `TalentInvest`, `TalentDivest`, `PointEarn`, `PointSpend` |
| Death and experience | `RespawnAtGraveyard`, `DeathDropsFiltered`, `ExperienceLost` |
| Parties | `PartyCreate`, `PartyDisband`, `PartyJoin`, `PartyLeave`, `PartyMemberJoin`, `PartyMemberLeave`, `PartyMemberDeath`, `PartyLeaderChange` |
| Friends | `FriendAdd`, `FriendRemove`, `FriendOnline`, `FriendOffline` |
| Waystones | `WaystoneDiscover`, `WaystoneTeleport`, `WaystoneInteract`, `WaystoneRespawn`, `WaystoneStateChange` |

A name runs when the installed provider dispatches that cause. Registering a name does not make an unavailable provider feature emit it.

RPG also directly dispatches these 25 inherited MythicMobs player causes. Their `Rpg` and `MythicRpg` prefix forms observe RPG's profile context; the ordinary names keep their existing StarScript or MythicMobs meaning. Provider aliases work with either prefix too.

| Family | Inherited names to prefix |
|---|---|
| Session and movement | `Swing`, `Jump`, `Join`, `Spawn`, `Respawn`, `Crouch`, `Uncrouch` |
| Combat and interaction | `Death`, `KillPlayer`, `Kill`, `RightClick`, `Interact`, `Shoot` |
| Items and blocks | `Consume`, `Splash_Potion`, `Block_Place`, `Block_Break`, `Item_Pickup` |
| Fishing | `Fish`, `Fish_Bite`, `FishGrab`, `FishCatch`, `Fish_Fail`, `Fish_Ground`, `Fish_Reel` |

For example, use `~onRpgJoin`, `~onRpgConsume` or `~onRpgBlockBreak`. These also work when RPG's profile runner was invoked by an incoming Mythic trigger event. Direct API, default, timer, signal and use-skill execution paths outside that runner are not exposed as native RPG events by this adapter; use the corresponding StarScript service or a supported provider event where available.

## Filters and context

Native dispatch preserves the RPG caster, origin, targets, item, power, variables and metadata. It also exposes `event-source=MYTHICRPG` and `event-trigger-name`, containing the canonical provider cause.

These filters accept comma-separated IDs when the source supplies the corresponding value: `spell`, `archetype`, `point-type`, `waystone`, `talent`, `talenttree`, `friend`, `party-subject` and `cause`. Missing data does not match a supplied filter.

`source=RPG`, `source=MRPG` and `source=MYTHICRPG` select the RPG source. `player=true` requires the native trigger entity to be a player.

Available provider variables also have convenient aliases: `event-spell`, `event-archetype`, `event-point-type`, `event-waystone`, `event-talent`, `event-talent-tree`, `event-friend`, `event-party-subject`, `event-cause` and `event-amount`. Variables depend on the cause; a party event does not automatically supply spell data.

## Timing and cancellation

Most native causes are observed during RPG's direct profile dispatch. Earlier passive or archetype effects may already have run. Cancellation follows the calling event where RPG supports it; it does not roll back effects, class changes or point changes that have already happened. Deferred scripts cannot veto the completed source action.

Native `RpgPartyCreate`, `RpgPartyDisband`, `RpgWaystoneDiscover` and `RpgWaystoneTeleport` observe an operation that is completing or has committed. Cancelling these callbacks does not undo party membership, discovery or teleportation. To veto a waystone discovery or teleport before it happens, use the existing plain `waystoneDiscover` or `waystoneTeleport` API hook. `RpgBlockBreak` can veto the original block-break event when the provider propagates its cancellation result.

Talent investment and divestment use a committed-state adapter because RPG's public talent events announce attempts before changing ranks. StarScript checks the resulting ranks before delivering the notification on the next tick. These notifications expose `event-phase=COMMITTED`, `event-delivery=VALIDATED_STATE`, `talent-ranks` and `talent-previous-ranks`.

Talent notifications cannot cancel an already committed change. Consecutive normal operations are tracked, but direct changes that bypass the public events, or reentrant changes that make the result ambiguous, can prevent a notification. These callbacks are observations of validated state rather than an inline hook into RPG's configured talent action skills.

## Compatibility and reloads

Native dispatch uses a capability-checked adapter to RPG's plugin implementation. Incompatible versions log a warning; the existing dedicated RPG API event hooks remain available. No separate RPG API jar needs to be installed in the plugins folder.

The adapter reconnects after RPG and MythicMobs reloads and RPG re-enablement. It removes its own callbacks when the provider or StarScript disables, preserving RPG's other configured skills. Native Mythic bus events are observed once without recursively publishing them back into RPG.

## See also

- [Triggers](Skills-Triggers)
- [After a plugin reload](Skills-Triggers-reload)
- [Compound triggers](Skills-CompoundTriggers)
