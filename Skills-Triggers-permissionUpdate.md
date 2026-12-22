## Description
Fires whenever a player's effective LuckPerms permission data is recalculated: group
membership changes, node add/remove, context changes, anything that could actually change what
the player can do. Not a Bukkit event (neither Bukkit nor Paper expose one); driven by
LuckPerms' own `UserDataRecalculateEvent`, which fires once per user per recalculation, broader
and more directly useful here than reacting to individual raw node mutations.

### Requirements
Needs the [LuckPerms](https://luckperms.net/) plugin installed alongside StarScript (soft
dependency; StarScript boots fine without it, this trigger just never fires). A script using
`~onPermissionUpdate` without LuckPerms installed logs a warning on load and the binding is
skipped.

LuckPerms doesn't document which thread its events fire on (recalculation is frequently
triggered by an async storage callback), so StarScript always hops execution back to the main
thread before running the skill, same caution as `~onPlayerReady`/`~onResourcePackResponse`.


## Config
None.


## Skill Variables
None.


## Examples
```yaml
RefreshTabCompleteOnPermChange:
  Skills:
  - hidecommand{path="worldedit:/ **"} @self ~onPermissionUpdate ?!permission{p=fawe.tab}
```
> Re-applies a tab-complete visibility rule every time this player's permissions change, e.g.
> after a rank plugin grants/revokes `fawe.tab` mid-session, not just at join.


## See Also
- [commandlist](Skills-Mechanics-commandlist) shows how to rebuild one player's command suggestions when permissions change.
- [promote](Skills-Triggers-promote) / [demote](Skills-Triggers-demote): narrower LuckPerms triggers, specifically for track-based rank changes.
- [islpgroup](Skills-Conditions-islpgroup) / [haslpmeta](Skills-Conditions-haslpmeta): check the player's current LuckPerms state.
