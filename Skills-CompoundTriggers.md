## Introduction
**Available in StarScript Free and Premium**, including all four modes and definitions
inside MythicMobs packs. See [Free and Premium](Free-and-Premium).

StarScript lets you define your **own** named triggers in YAML, built by combining several
existing `~onX` triggers (StarScript's own catalog or any MythicMobs-native trigger name) into
one reusable `~onName` token, usable anywhere a trigger token is used, exactly like a built-in
one.

Four modes:

- **`Mode: any`** (OR): fires every time *any* listed trigger fires, optionally gated by a
  shared condition list checked against whoever triggered it. Stateless.
- **`Mode: all`** (AND, any order): tracks, per player, which of the listed triggers have
  fired at least once; once *all* of them have (in any order, over any timespan), the compound
  trigger fires once and progress resets.
- **`Mode: ordered`** (AND, in sequence): tracks, per player, how far through the `Triggers:`
  list they've progressed *in order*; only the next expected trigger advances progress. Once
  every step has fired in sequence, the compound trigger fires once and progress resets.
- **`Mode: simultaneous`** (AND, within a short window): like `Mode: all`, but every listed
  trigger must fire within `WindowMillis:` of the first one fired in a given attempt (e.g.
  sneaking and right-clicking at basically the same moment).


## Defining a compound trigger
Drop one or more `.yml` files in `plugins/StarScript/scripts/triggers/`. Each top-level key
becomes a trigger name, usable after the skill and targeter as `~onName`, in any script.
Place inline conditions after that trigger token.

A definition named `RecipeCheck:` or `onRecipeCheck:` is referenced as `~onRecipeCheck`.
Names are case-insensitive and shared across loaded packs. Those two spellings identify
the same trigger, so defining both is a duplicate.

```yaml
# scripts/triggers/onplayerhurt.yml
onPlayerHurt:
  Mode: any
  Triggers:
    - damage
    - damageByEntity
  Conditions:
    - hasscoreboardtag{tag=vip}
```

```yaml
NotifyVipHurt:
  Skills:
  - message{m="<red>Ouch!"} @self ~onPlayerHurt
```

`onPlayerHurt` fires whenever a VIP player takes damage from either cause, `damage` OR
`damageByEntity`, filtered by the shared `Conditions:` list (checked against whoever the
underlying trigger's own extractor resolved as caster).


## `Mode: all`: any-order sequences
```yaml
# scripts/triggers/veteranready.yml
veteranReady:
  Mode: all
  Persist: true
  Triggers:
    - join
    - levelChange{min=10}
    - entityKill{entity=ZOMBIE}
```

```yaml
WelcomeVeteran:
  Skills:
  - message{m="<gold>Welcome, veteran!"} @self ~onVeteranReady
```

`veteranReady` fires once a player has, at some point, joined the server, reached level 10, and
killed a zombie, **in any order**, not necessarily in one session. Once all three have
happened, it fires once and that player's progress resets (so it can fire again from scratch if
they somehow "un-qualify" and re-qualify later. StarScript doesn't guard against that, it's
just a fresh count).

`Persist: true` (meaningful for `Mode: all` and `Mode: ordered`) saves progress via the same
storage layer behind `setstorage`/`getstorage`, so a player who's done 2 of 3 steps keeps that
progress across a server restart. Without it (the default), progress is in-memory only and
resets on restart.


## `Mode: ordered`: in-sequence steps
```yaml
# scripts/triggers/tutorialcomplete.yml
tutorialComplete:
  Mode: ordered
  Persist: true
  ResetOnMismatch: true
  Triggers:
    - join
    - interact{block=CRAFTING_TABLE}
    - entityKill{entity=ZOMBIE}
```

```yaml
FinishTutorial:
  Skills:
  - message{m="<gold>Tutorial complete!"} @self ~onTutorialComplete
```

`tutorialComplete` fires once a player has joined, THEN interacted with a crafting table, THEN
killed a zombie, in that exact order. Interacting with a crafting table before joining (not
possible here, but illustrating the general case) or killing a zombie before the crafting table
step doesn't count toward progress by default.

`ResetOnMismatch: true` (default `false`, only meaningful for `Mode: ordered`) controls what
happens when a trigger fires out of the expected sequence:

- **`false`** (default): the out-of-order fire is simply ignored; the player's progress stays
  wherever it was, still waiting for the correct next step.
- **`true`**: any out-of-order fire resets the player's progress back to the start. If the
  fire that caused the mismatch happens to also be the *first* step in the sequence, it
  immediately counts as that first step (so the player isn't punished twice; they're just
  starting over from a fresh, valid first step).

`Persist: true` works exactly as described above: progress is stored as the next-expected-step
index rather than a set of completed steps, but survives a restart the same way.


## `Mode: simultaneous`: within a time window
```yaml
# scripts/triggers/sneakclick.yml
sneakClick:
  Mode: simultaneous
  WindowMillis: 150
  Triggers:
    - sneak{state=true}
    - interact{action=RIGHT_CLICK_BLOCK}
```

```yaml
DoSneakClick:
  Skills:
  - message{m="<aqua>Sneak-click combo!"} @self ~onSneakClick
```

`sneakClick` fires when a player starts sneaking and right-clicks a block within 150ms of each
other, in either order. The first of the listed triggers to fire for a player opens a window;
every other listed trigger must also fire within `WindowMillis:` of that first fire, or the
attempt is discarded and the next fire starts a fresh window.

`WindowMillis:` (default `100`, only meaningful for `Mode: simultaneous`) sets how many
milliseconds apart the first and last step of one attempt are allowed to be. There's no
`Persist:` support for this mode, since a window measured in milliseconds has nothing meaningful to
restore after a restart, so progress is always in-memory only.


## Per-trigger config
Each entry in `Triggers:` keeps its own inline config exactly as written. `levelChange{min=10}`
only counts as "step complete" once the player actually reaches level 10, same as if you'd
written that trigger directly on a skill line. Mixing StarScript's own catalog names and raw
MythicMobs trigger names in the same list is fine, same as anywhere else triggers are used.


## Notes
- A `Triggers:` list needs at least 2 valid entries; an unknown trigger name in the list is
  skipped with a warning (check `/starscript reload`'s output), and if fewer than 2 valid
  entries remain the whole definition is skipped.
- Only triggers fired by a game event can be steps. Timers, `~onCron`, `~onConsoleMessage` and
  the service-driven triggers (`~onPlayerReady`, `~onMenuIconClick`, `~onPermissionUpdate` and
  similar) are skipped with a warning, because a compound waiting on one could never complete.
- `Mode: all`/`Mode: ordered`/`Mode: simultaneous` progress is tracked per **player**. A
  non-player caster (e.g. a MythicMob itself triggering one of the listed events) doesn't count
  toward or complete a sequence.
- The shared `Conditions:` list (all modes) is checked against whoever the *firing* trigger's
  own extractor resolved as caster, the same per-entity condition evaluation used by
  [Targeters](Skills-Targeters)' definition-level condition list.
- Reload with `/starscript reload` (or `/mm reload`, which also triggers a StarScript
  reload). Compound triggers are (re)registered before scripts are parsed, so a script
  referencing `~onName` always resolves regardless of file load order.

#

## See Also
- [Triggers](Skills-Triggers): the full built-in `~onX` catalog these are built from.
- [Targeters](Skills-Targeters): the same YAML-defined-dynamic-name pattern, for targeters.
- [Scripts](Skills-Scripts): how triggers fit into a script's `Skills:` list.
- [Pack Scripts](Skills-PackScripts): compound trigger files are also discovered from
  `Scripts/triggers/` inside any MythicMobs pack, not just StarScript's own data folder.
