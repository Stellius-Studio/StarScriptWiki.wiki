## Introduction
StarScript scripts can use the targeters provided by your installed MythicMobs edition.
StarScript's built-in targeters and aliases are available in both Free and Premium.
Both editions also let you define your own named targeters in YAML, each one
wrapping one or more base targeters and combining their entities.

See [Free and Premium](Free-and-Premium) for the edition comparison.

## Particle geometry and images

StarScript 1.1.5.0 adds two built-in location targeters in **Free and Premium**:

- [`@geometry`](Skills-Targeters-geometry): sixteen named shapes, including atom, torus,
  torus knots, DNA, hearts, stars and butterflies.
- [`@imagemap`](Skills-Targeters-imagemap): local black/white image masks with threshold,
  inversion, transparency handling and bounded point sampling.

Use MythicMobs' native particle mechanic to render their points. See
[Pattern placement and limits](Skills-Targeters-patternplacement) for shared centers,
rotations, scale, point budgets and main configuration. These targeters register
automatically; they are not YAML entity-union definitions.

## Targeting stored values

[`@Value{var=name}`](Skills-Targeters-Value) resolves a player/entity value, UUID or list
from a skill variable. This works with typed command arguments and function results.

## Defining Your Own Targeter
**Available in StarScript Free and Premium**, including definitions inside MythicMobs packs.

Drop one or more `.yml` files in `plugins/StarScript/scripts/targeters/`. Each top-level key
in the file becomes a targeter name, usable as `@name` on any skill line, anywhere in any
script, exactly like a built-in MythicMobs targeter.

Each name maps to a list of targeter expressions. Every entry's name must match a targeter
already registered with MythicMobs (built-in or from any plugin, including other
StarScript-defined targeters loaded earlier); list more than one to union their entities
together (duplicates removed).

```yaml
# scripts/targeters/vip.yml
vipnearby:
  - EntitiesInRadius{r=15}
```

```yaml
SomeScript:
  Skills:
  - heal{amount=10} @vipnearby
```

Multiple targeter definitions can live in one file, and multiple files can live in the
`targeters/` folder. They're all discovered and loaded together, the same way `scripts/*.yml`
is scanned for scripts. Reload with `/starscript reload` (or `/mm reload`, which also
triggers a StarScript reload).

Each entry keeps its own inline MythicMobs config exactly as written, including MythicMobs' own
native `c=`/`conditions=`/`targetconditions=` gate (e.g. `Owner{c=[hasaura{aura=Plagued}]}`), a
**MythicMobs Premium feature**, all-or-nothing, checked once against the casting context. If it
fails, that one base targeter contributes nothing to the union; the rest of the definition is
unaffected.


## More examples
```yaml
sleepingplayers:
  - PlayersInRadius{r=20}

triggerisplayer:
  - Trigger

# Multiple base targeters unioned together.
sleepyneighbors:
  - PlayersInRadius{r=10}
  - MobsInRadius{r=10}
```

```yaml
SleepingPlayersOnly:
  Skills:
  - message{m="You're asleep!"} @sleepingplayers

FilteredTrigger:
  Skills:
  - damage{amount=5} @triggerisplayer

WakeEveryone:
  Skills:
  - sound{s=entity.player.levelup} @sleepyneighbors
```


## Notes
- If no entry in a definition's list matches a known targeter name, that definition is skipped
  (with a warning); check `/starscript reload`'s output.
- Listing multiple targeter entries unions their entity pools (deduplicated by UUID).
- A targeter name only becomes available once MythicMobs actually needs to resolve it, so load
  order between `targeters/` files and the scripts that reference them doesn't matter.

## Online players and client types

[`@onlineplayers`](Skills-Targeters-onlineplayers) selects all online players, including
creative, spectator and the caster. [`@clienttype`](Skills-Targeters-clienttype) adds
PacketEvents client filtering, such as `@clienttype{type=fabric;version=>=1.21.11}`.

```yaml
AnnounceAll:
  Skills:
  - message{m="<gold>A wild event has started!"} @onlineplayers
```

## Built-in Targeters
Real implemented targeters (not YAML compositions of existing ones) StarScript adds:

| Targeter | Description |
|----------|-------------|
| [`geometry`](Skills-Targeters-geometry) (`@ssgeometry`) | Sixteen bounded location patterns with shared placement. |
| [`imagemap`](Skills-Targeters-imagemap) (`@ssimagemap`) | Cached local black/white image masks mapped to locations. |
| [`onlineplayers`](Skills-Targeters-onlineplayers) | Online players in every game mode. |
| [`clienttype`](Skills-Targeters-clienttype) | Online players filtered by client type and version through PacketEvents. |
| [`droppedItems`](Skills-Targeters-droppeditems) (`@droppeditem`) | item entities from inventory drops, death loot, or a `dropslot` on-drop callback. |
| [`lastSpawned`](Skills-Targeters-lastspawned) | The latest entity spawned by the current cast, optionally filtered by entity type. |
| [`displaysInRadius`](Skills-Targeters-displaysinradius) (`@DIR`) | text/item/block displays and interaction entities in radius. |
| [`projectiles`](Skills-Targeters-projectiles) | in-flight projectile entities in radius. |
| [`fluidSurface`](Skills-Targeters-fluidsurface) | topmost fluid surface below each inherited location. |
| [`nearestBlock`](Skills-Targeters-nearestblock) | the single nearest matching block. |
| [`lineOfSight`](Skills-Targeters-lineofsight) | mobs in unobstructed sight within a FOV cone. |
| [`gamemode`](Skills-Targeters-gamemode) | online players in a specific game mode. |
| [`arc`](Skills-Targeters-arc) | a parabolic arc of block locations between two points. |
| [`lightLevel`](Skills-Targeters-lightlevel) | open-air locations matching a light-level range. |
| [`raider`](Skills-Targeters-raider) | mobs currently part of (or eligible for) a raid. |
| [`jobsite`](Skills-Targeters-jobsite) | a villager's real claimed (or pending) workstation location. |
| [`lastSleptLocation` / `lastBedSlept`](Skills-Targeters-lastsleptlocation) | the player's last actual sleeping location, separate from respawn. |
| [`lastDeath`](Skills-Targeters-lastdeath) | the player's saved last death location. |
| [`respawnAnchor`](Skills-Targeters-respawnanchor) | the player's independently recorded respawn anchor, optionally per world. |
| [`respawnLocation`](Skills-Targeters-respawnlocation) | validated active respawn destination, falling back to server spawn. |
| [`portalEntrance`](Skills-Targeters-portalentrance) / [`portalExit`](Skills-Targeters-portalexit) | persistent source and destination of vanilla or local CelestialPortals travel. |
| [`compassDestination`](Skills-Targeters-compassdestination) | the online player's general compass target. |
| [`triggeredItem`](Skills-Targeters-triggereditem) (`@triggereditem`) | the item that triggered this script, letting item mechanics edit it directly, no `slot=` needed. |

## See Also
- [Scripts](Skills-Scripts): how targeters fit into a script's `Skills:` list.
- [Conditions](Skills-Conditions): StarScript's custom conditions.
- [Mechanics](Skills-Mechanics): StarScript's custom mechanics.
- [Compound Triggers](Skills-CompoundTriggers): the same YAML-defined-dynamic-name pattern,
  for triggers.
- [Pack Scripts](Skills-PackScripts): targeter files are also discovered from
  `Scripts/targeters/` inside any MythicMobs pack, not just StarScript's own data folder.
