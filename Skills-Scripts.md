## Introduction
StarScript scripts are YAML files, styled exactly like MythicMobs mob configs. Each top-level
key in a script file is a script name; each script becomes a real registered MythicMobs
`MetaSkill` internally, executed by MythicMobs' own skill engine, so every mechanic, condition,
and targeter MythicMobs (and any installed MythicMobs addon) provides is usable in a
StarScript's `Skills:` list alongside StarScript's own additions documented in this
wiki.

Script files live in `plugins/StarScript/scripts/`. They're also discovered inside MythicMobs
packs (see [Pack Scripts](Skills-PackScripts)), so a script/targeter/compound-trigger/
extension bundle can ship alongside a pack's `Mobs:`/`Skills:`/etc. content instead of StarScript's
own data folder.

Mobs, items and MythicMobs skill files can call a script with `skill{s=ScriptName}`.
MythicMobs loads its files before StarScript registers scripts, so at startup and after
`/mm reload` it prints `Could not find MetaSkill ScriptName` for those lines. StarScript then
links them as soon as the scripts load and logs `Linked N MythicMobs skill{s=...} line(s) to
scripts [...]`. When that line names the script, ignore the earlier warning.


## Basic structure
```yaml
MyScript:
  Skills:
  - message{m="<aqua>Hello, <trigger.name>!"} @self ~onJoin
  - heal{amount=5} @self ~onRespawn
```

An optional top-level [`Configuration` header](Script-Configuration) binds prices, bounds,
commands, menus and other typed values from a separate `config.yml` before the script is
parsed. It is available in both editions; ordinary files do not need it.

- **`Skills:`**: a list of skill lines, exactly like a MythicMobs mob's `Skills:` section.
  Each line is `mechanic{config} @targeter ~trigger{config} ?condition{config}`.
  Trigger tokens follow the skill and targeter; inline conditions follow the trigger.
- **Triggers** (`~onX`) determine WHEN a line fires; see [Triggers](Skills-Triggers) for the full catalog.
  Lines sharing the same trigger token fire together on that event. A line with NO trigger token
  runs on every script event this script is bound to.
- **Targeters** (`@target`, `@trigger`, `@self`, etc.) determine WHO/WHAT the line acts on, using the
  full set of MythicMobs targeters, unchanged. See **`@self` vs `@trigger`** below:
  the two aren't interchangeable, and picking the wrong one is a common silent-no-op trap.
- **Conditions** (`?condition{config}`) gate whether a line fires; see [Conditions](Skills-Conditions) for
  StarScript's own additions on top of MythicMobs' built-in condition set.


## `Trigger:`: trigger the whole script
When every line of a script belongs to one event, put the trigger on the script instead of on
each line. This is the same `Trigger:` key MythicRPG spells use.

```yaml
beehive_harvest:
  Hidden: true
  Trigger: ~onInteract{action=RIGHT_CLICK_BLOCK;hand=HAND;block=[honey_level=5]}
  Conditions:
  - isplayer
  - sneaking false
  - (holding{i=GLASS_BOTTLE} || holding{i=shears} cast [ - swingarm @self ])
  Skills:
  - dropitem{i=EXPERIENCE 1to3} @origin
```

When the event fires, the script's `Conditions:` and `Cooldown:` are checked once, then every
line in `Skills:` runs. There is no wrapper `skill{s=[...]}` line and no second script to call.

- The value is an ordinary trigger token. It takes the same config and the same
  [universal options](#universal-trigger-token-options) (`cancel=`, `priority=`, `delay=`, `sync=`)
  as a token on a skill line.
- The `~` and the `on` are optional: `~onInteract`, `onInteract` and `interact` all work.
- Use a list to bind the script to several events:

```yaml
WelcomeBack:
  Trigger:
  - ~onJoin{delay=20}
  - ~onRespawn
  Skills:
  - message{m="<aqua>Welcome back, <trigger.name>!"} @self
```

- `Triggers:` and `Events:` are accepted as other spellings of the same key.
- Use either `Trigger:` or per-line `~onX` tokens in one script, not both. A script-level
  trigger runs every line, including lines that carry their own token, so StarScript logs a
  warning at load when a script mixes them.

The condition line with `cast [ ... ]` in the first example is a
[condition action](Skills-Conditions#condition-actions).


## `@self` vs `@trigger`
MythicMobs' entity targeters silently drop the caster from their resolved target set by
default: if a targeter resolves to an entity whose UUID equals the caster's, that entity is
removed with no error at any log level, and the mechanic then reports "no applicable targets"
and no-ops completely silently. **Only `@self` is exempt** from this filter; `@trigger` is not.

Most of StarScript's own built-in triggers (`~onJoin`, `~onBlockBreak`, `~onDamage`, and nearly
every other player-driven trigger) and every `Commands:`-bound script set the **caster and the
trigger to the same player**, so `@trigger` on any of these resolves to the same entity as the
caster, and gets silently self-filtered to zero targets.

**Rule of thumb: default to `@self`**, not `@trigger`, whenever you mean "the player/entity that
caused this event." Reserve `@trigger` for cases where it's genuinely a DIFFERENT entity from the
caster, mainly MythicMobs-bridge trigger tokens (any `~onX` that isn't one of StarScript's own,
e.g. `~onDamaged{mob=X}`), where caster is the MythicMobs mob and trigger is the attacking player.

```yaml
# WRONG - @trigger self-filters to zero targets here, message never sends.
BrokenWelcome:
  Skills:
  - message{m="Welcome!"} @trigger ~onJoin

# RIGHT - @self reaches the joining player directly, no filter to fight.
WorkingWelcome:
  Skills:
  - message{m="Welcome!"} @self ~onJoin
```


## `Commands:`: script-defined commands
```yaml
MyScript:
  Commands:
  - name: vip
    permission: starscript.vip
    cooldown: 10
  Skills:
  - message{m="<gold>VIP command used by <skill.var.sender-name>!"} @self
```
Registers a real Bukkit command that executes this script's `Skills:` list when run; see
[Custom Commands](Skills-CustomCommands) for every field (aliases, cooldown, console access,
tab completion) and the skill variables exposed to the script.

**Use `@self`, not `@trigger`, in a `Commands:`-bound script**; see `@self` vs `@trigger` above.
A command's caster and trigger are the same player object, so `@trigger` silently self-filters
to zero targets and the command runs with no visible effect at all, no error anywhere.

## `PreSkills:`: run skills before everything else

`PreSkills:` lines run first, before `Conditions:`, `Cooldown:`, `TriggerConditions:`,
`TargetConditions:` and `Skills:`. Use them to do setup work, such as setting variables or
picking the target the rest of the script works on, usually with
[skilltgt](Skills-Mechanics-skilltgt). The checks then run after them, `TargetConditions:`
against the new target, and `Skills:` runs on it.

Because PreSkills run on every trigger, even ones that would fail a condition or be on cooldown,
keep them cheap, or guard individual lines with a `?condition`.

To skip PreSkills while the script is cooling down, add `PreSkillsRespectCooldown: true`. The
`Cooldown:` check (and `OnCooldownSkill(s):`) then happens before PreSkills, and everything else
(`TriggerConditions:`, `Conditions:`, `TargetConditions:`) still happens after them.

```yaml
cmd_thing:
  PreSkills:
  - skilltgt{t=@uuid{u=<skill.var.focus>}} ?varisset{var=focus}
  TargetConditions:
  - entitytype{types=PLAYER}
  OnFailSkills:
  - message{m="<&c>That target can't be used."} @self
  Skills:
  - message{m="<caster.name> picked you."}
```

When `focus` is set, the target becomes that UUID. When it isn't, the target stays as it was.
If the checks fail, `OnFailSkill(s):` (or `OnCooldownSkill(s):` for a cooldown) runs as usual. PreSkills apply to every
`~trigger` group of the script.

## `Parameters:` and `Returns:`

Scripts can accept inputs through `Parameters:` and give back an answer with `Returns:`.
Use these when you want to reuse a calculation or ask another skill for a value.
See [Skills That Give Back a Result](Skills-Functions) for definitions and `skillresult`/`sendresult` examples.
[Lists and named values](Skills-Mechanics-collection) work on lists and maps in existing
skill variables. [Validation and tracing](Skills-Commands) help inspect configurations and casts.

## `Placeholders:`: script-defined placeholders
```yaml
MyScript:
  Placeholders:
    rank.display: "<gold><skill.var.rank></gold>"
```
Exposes `<script.rank.display>` (and `%starscript_rank_display%` via PlaceholderAPI); see
[Placeholders](Skills-Placeholders).


## `Menu:`: GUI scripts
```yaml
WarpMenu:
  Skills:
  - openstarmenu{name=WarpMenu} @self
  Menu:
    Display: "<gold>Warp Menu"
    Schema:
    - 'X X X X X X X X X'
    Icons:
      Border: {Mapping: X, Material: GRAY_STAINED_GLASS_PANE, Display: " "}
```
Turns a script into a GUI, opened with [`openstarmenu`](Skills-Mechanics-openstarmenu); see
[Menus](Skills-Menus) for the full schema, [Functional Archetypes](Skills-Menus-Archetypes) for
turning slots into a real furnace/anvil/crafting table/stonecutter/grindstone/brewing stand, and
[Augments & Storage](Skills-Menus-Augments) for dynamic archetype-swapping slots and persisted
free storage.


## Skill variables
Any mechanic or trigger that exposes contextual data does so as a skill variable, readable via
`<skill.var.NAME>` in later lines of the same cast (e.g. `<skill.var.event-item>` set by many
triggers, see each trigger's page for its exposed variables, or `<skill.var.coins>` set by
[getstorage](Skills-Mechanics-getstorage)).


## Universal trigger token options
Every `~onX{...}` token accepts these dispatch options on top of its own config, since they're handled by
StarScript's event dispatch itself rather than the trigger:

| Option           | Description                                                          | Default |
|-------------------|------------------------------------------------------------------------|---------|
| `priority`         | Bukkit `EventPriority` to listen at: `LOWEST`, `LOW`, `NORMAL`, `HIGH`, `HIGHEST`, or `MONITOR` | `NORMAL` |
| `ignorecancelled`   | If `true`, skip firing when the underlying event is already cancelled     | `false` |
| `cancel`            | If `true`, cancel a cancellable source event when the trigger's own filters match, before skill conditions run | `false` |
| `delay`             | Ticks to wait before running the skill (20 ticks = 1 second)              | `0` (run immediately) |
| `sync` / `inline`   | `true` keeps a synchronous native event inline; `false` defers the skill one tick. A positive `delay` still defers execution. | trigger-specific; `respawn`, `teleport`, `portal` and `worldChange` defer, other synchronous native events run inline |
| `restore`           | Opt in to a [supported restoration plan](Skills-Triggers-Restoration) for earlier native state changes when the source remains cancelled. Supported on `pistonRetract`, `blockLootDispense`, `notePlay` and `loveMode`. | `false` |

Asynchronous native events always schedule the skill onto the main server
thread, even with `sync=true`. This option cannot preserve an asynchronous
event's live mutation scope. Mechanics such as
[`setblockform`](Skills-Mechanics-setblockform) require a synchronous source
event and an inline binding with no delay.

```yaml
Skills:
- damage{amount=0} @self ~onDamage{cause=FALL;cancel=true}
```

**Other plugins and cancellation.** Listener priorities run from `LOWEST` through `MONITOR`.
`ignorecancelled=true` skips an event already cancelled when StarScript receives it; the default
`false` allows the script to observe cancelled events. A plugin that runs later can still cancel
an event your script already saw. A trigger callback is not proof of a completed transaction.

`cancel=true` is handled before the script's `Conditions:` and inline conditions. Put supported
filters inside the trigger token when using this option; adding a skill condition does not make
the token's cancellation conditional. Cancellation also requires a cancellable source event.
On Spigot, observed armor/item-use/sleep/tracking changes cannot be undone with `cancel=true`,
regardless of priority. See [Paper and Spigot](Paper-and-Spigot#trigger-differences).

**`delay=`: for events that fire before the player is fully ready.** `~onJoin` in particular
fires while the player's connection/session is still settling in; a `message{...}` line on it can
silently go nowhere even though the trigger dispatched correctly. Give it a tick or two:

```yaml
Skills:
- message{m="<green>Welcome to the server, <trigger.name>!"} @self ~onJoin{delay=20}
```

The delay only defers running the skill; it doesn't affect `cancel=`, which (correctly) always
happens synchronously in the event's own tick, before any delay. If the player disconnects during
the wait, the delayed skill is silently skipped rather than erroring on a stale entity.

**`ready=true`, a real alternative to guessing `delay=` on `~onJoin`/`~onFirstJoin`.** Instead of
a fixed tick count, the skill waits for the client's genuine "finished loading" packet (requires
PacketEvents; falls back to normal `delay=`/immediate timing otherwise, with a load-time warning).
A ~10s safety timeout covers a client that never sends the packet. Takes over timing completely:
`delay=` on the same binding is ignored once `ready=true` is set.

```yaml
Skills:
- message{m="<green>Welcome to the server, <trigger.name>!"} @self ~onJoin{ready=true}
```

See [`~onPlayerReady`](Skills-Triggers-playerReady) for the same underlying signal as its own
standalone trigger, and [`~onJoin`](Skills-Triggers-join)/[`~onFirstJoin`](Skills-Triggers-join)
for the full `ready=` config entry.


## Block matcher filters
Every trigger with a real target block (`~onBlockBreak`, `~onBlockPlace`, `~onBlockDamage`,
`~onBlockFertilize`, `~onBlockDropItem`, `~onBucketFill`, `~onBucketEmpty`, `~onDamageByBlock`,
`~onHarvestBlock`, `~onInteract`) accepts the same block-matching syntax on its `block=`
(aliases vary per trigger, see each page). StarScript uses MythicMobs' block parser and adds
the corrected partial-state comparison from its updated source, including when running
MythicMobs 5.13.0. This accepts the same filter forms as the `types=` field on Mythic's
`blockType`/`onBlock`/`triggerBlockType` conditions.

StarScript also accepts generic state checks alongside those native forms. Existing Mythic
filters keep their syntax; the generic entries below are an additional option in StarScript's
trigger block filters and [@nearestblock](Skills-Targeters-nearestblock).

`block=` is one comma-separated list; any one entry matching is enough (OR, not AND). Each entry
is classified by its own syntax:

| Entry syntax | Meaning | Example |
|--------------|---------|---------|
| `NAME` | Exact material name | `STONE` |
| custom block name | A custom block resolved by Mythic and its installed integrations | Your registered block name |
| `#tagname` | Vanilla block tag (namespace optional, defaults to `minecraft:`) | `#logs`, `#minecraft:logs` |
| entry containing `*` | Wildcard, expanded to every material name matching before/after the `*` | `*_log`, `oak_*` |
| `material[state=value,...]` | Full BlockData string, material plus bracketed states, matched by **partial** state comparison (only the states written in the brackets are checked; every other state on the real block is ignored) | `wheat[age=7]` |
| `[state=value,...]` | StarScript addition: checks state values on any block type; every named state must exist and match | `[age=7]`, `[facing=north,waterlogged=true]` |
| `[state]` | StarScript addition: checks whether a block has a state, regardless of its value; can be combined with value checks | `[waterlogged]`, `[facing,waterlogged=true]` |

For example, `wheat[age=7]` matches wheat specifically, while `[age=7]` matches any block
whose `age` state is `7`. A block without `age` does not match. `[waterlogged]` matches blocks
that expose that state even when its value is `false`; `[waterlogged=true]` requires `true`.
Generic state names and values are case-insensitive. Empty checks, missing values and repeated
state names are invalid and that entry is skipped. Invalid parsed entries produce a warning.
An unclosed bracket can invalidate the entire inline filter; it will not match every block.

Base Mythic's `blocktype{types=wheat[age=7]}` already supports ordinary state values such as
`age`. The material-free forms are StarScript additions; this does not change Mythic's native
`blocktype` condition. The existing [hasblockstate](Skills-Conditions-hasblockstate) and
[blockstatevaluematches](Skills-Conditions-blockstatevaluematches) conditions also remain available.

Commas inside state brackets stay within that entry. For example,
`oak_stairs[facing=north,half=top],STONE` matches either top-half north-facing oak stairs or
stone. The stairs' shape and waterlogged state are ignored. Commas between entries mean OR;
properties inside one bracket must all match. Invalid entries are logged by Mythic while
other valid entries remain usable. Reload scripts after changing custom block definitions.

**`#tag` entries and YAML comments.** An unquoted `#` preceded by whitespace starts a YAML
comment, so `block=#logs` (no space before the `#`) is fine, but `block=#logs, #stone` would drop
everything from the second `#` onward. StarScript auto-quotes a `#` like that when it's inside a
trigger's `{...}` config, so the script still works. A console warning names the line, and the
fix is in-memory only (the file on disk stays as written), so quote it yourself whenever
convenient to clear the warning. A trailing `# comment` outside any `{...}` block is real YAML and
is never touched.

```yaml
Skills:
- message{m="<green>You chopped a log!"} @self ~onBlockBreak{block=#logs}
- message{m="<green>You chopped a log!"} @self ~onBlockBreak{block=*_log}
- message{m="<gold>Wheat harvested!"} @self ~onHarvestBlock{block=wheat[age=7]}
- message{m="<gold>Matching stairs placed!"} @self ~onBlockPlace{block=oak_stairs[facing=north,half=top]}
- message{m="<gold>A block with age 7 was broken!"} @self ~onBlockBreak{block=[age=7]}
- message{m="<aqua>A log or waterlogged north-facing block was placed!"} @self ~onBlockPlace{block=#logs,[facing=north,waterlogged=true]}
```


## See Also
- [Triggers](Skills-Triggers): the full trigger catalog (`~onX` tokens).
- [Mechanics](Skills-Mechanics): StarScript's custom mechanics.
- [Conditions](Skills-Conditions): StarScript's custom conditions.
- [Menus](Skills-Menus): GUI scripts, the `Menu:` schema.
- [Extension Scripting](Skills-extensions): write your own mechanics/conditions/targeters in Java/JS, or call Java directly with `Imports:` (Premium).
- [Placeholders](Skills-Placeholders): StarScript's placeholders.

## Combining event filters

[Common Bukkit filters](Skills-Trigger-Filters) let event-backed bindings combine caster, trigger entity, origin world, and cancellation filters with their own parameters. In native MythicMobs mob skill lines, use [`?bukkittrigger{...}`](Skills-Conditions-bukkittrigger) after the trigger.
