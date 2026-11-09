# Scenario Lab

Scenario Lab is a **Premium** tool for testing StarScript and MythicMobs skills.
Use **Simulation** to see what a skill does with test players, mobs and stored
values. Use **Live skill** to cast a loaded skill on your server and record it.
Open **Diagnostics → Debugging**, then choose
**Scenario Lab** in the **Debugging tool** dropdown.

You can open a simulation trace in the editor's **Visual graph** view to highlight
the lines that ran. If your current draft has changed, Studio opens an unsaved
copy of the tested source.

## Choose a test mode

**Simulation** runs a copy of your YAML against fixtures: the entities, variables,
storage and other test data you supply. It calculates the result using a clock you
control. Assertions are optional comparisons against that result.

Attach a MythicMobs or StarScript file, choose an **Attached skill**, set
**Observe (ticks)** and click **Simulate skill**. Attaching a file leaves your suite
unchanged. For a multi-step test, choose **Your script** and **Load starter**, or try
**Combat encounter**, **Metaskill combo**, **Status effects**, **Server script** or
**Mythic variables & conditions**. These examples work without assertions.

Use **Live skill** to execute a currently loaded StarScript or MythicMobs skill
through the real server runtime. For example, the stock `SmashAttack` uses a mob's
current target, teleportation, radius selection and knockback. Select its actual
Mythic mob as the caster when testing that behavior. A player or location caster
does not reproduce the mob's AI and threat state.

Simulation changes test data and records requested effects. A sound or summon
entry shows what the skill requested; use a live cast to hear the sound or check
the spawned mob. Throw and knockback move simulated entities only when those
entities have a physics profile. The report flags behavior it cannot simulate.
**Test loaded skill** opens the matching live skill for you to cast.

## Test an existing MythicMobs file

1. Open the file in **Editor**, then open **Scenario Lab → Simulation**.
2. Under **Script sources**, choose **Current editor file** and click **Attach
   snapshot**. Use **Workspace files and open drafts** when the skill calls skills
   from other files. Every referenced skill must be present in the snapshot.
3. Choose an **Attached skill**, such as `SmashAttack`. Set the caster, target
   fixtures and **Observe (ticks)**, then click **Simulate skill**. Use **Edit
   fixtures** to open **Advanced suite & optional assertions**. The quick run uses
   the chosen scenario's fixtures without replacing your edited suite or running
   its assertion checks.
4. Inspect the calculated health and position changes, replay events and final
   fixture state. No assertion is required. For a multi-step scenario, edit its
   suite and use **Run suite**; advance the clock explicitly after delays.
   **Validate suite** reports source and simulation coverage issues before a run.
5. Add optional assertions and use **Run suite** to check expected results after
   later edits. **Unsupported** means the simulator could not calculate part of
   the skill. Review the reported gap before relying on that result.
6. For a real test, save the source and use **Reload MythicMobs** first. Open
   **Live skill**, choose the MythicMobs skill, an actual caster and an observation
   window, then explicitly click **Cast skill**.

## Cast a live skill

1. Select **Live skill**. **Refresh skills and players** reads the server's loaded
   StarScript and MythicMobs skill names, online players, loaded Mythic mobs and
   loaded worlds.
2. Choose a **Loaded skill** and a caster. Use **Online player** for a player caster,
   **Mythic mob** for an existing loaded mob, or **Location** with a loaded world
   and X/Y/Z coordinates. Selecting a world
   fills its spawn coordinates; change them before casting if needed.
3. Optionally choose an online **Initial target**. Player casts default to the caster; a location cast
   can run without an entity target. Enter optional named parameters, one
   `name=value` per line. **Skill variables** accepts a JSON object when typed
   variables are needed, for example `{"damage":10}`.
   Native targeters still choose targets according to the skill. In particular,
   `@target` can read the caster mob's existing target; selecting an explicit
   target here does not change its AI target or threat table.
4. Set the observation duration and click **Cast skill**. The server casts it once,
   using its normal conditions, cooldowns and side effects.
   The player and target must still be available when dispatch begins.
   Only the **Cast skill** button casts; pressing Enter in a field does not. The
   first cast of a skill, caster and target asks you to confirm, and repeating
   that same cast does not ask again.
5. Inspect the dispatch result and execution log, or **Download observation** to JSON.

Live casts can change players and the world. They use the currently loaded server
definition. Save and reload editor changes first; simulation sources and unsaved
drafts are not loaded by a live cast.

Select an existing mob to use its current state as the caster. Selecting it does
not spawn another mob or change its target. The mob list reports when its limit
leaves out additional loaded mobs.

The API accepts loaded skill names, including `mythic:Name` and `starscript:Name`
shorthand. When you also specify a provider, a loaded skill with that exact name
takes precedence over shorthand. Conflicting shorthand is rejected. Inline skill
source cannot be cast through this mode.

The report shows whether the cast is dispatching, dispatched, blocked or in error.
**Observation window ended** means the capture finished; delayed work may still
be running. **Stop observing** stops capture only and does not cancel or undo the
skill. There is no automatic pass/fail assertion attached to a live cast.

Check **Capture coverage** to see how much detail was recorded. Depending on the
available hooks, the report may include StarScript chain checkpoints, selected
native skill checkpoints or just the dispatch result. Nested native skills can
have less detail. A warning explains when detailed hooks are unavailable; the
skill still runs normally.

If the cast response is lost, Studio marks the result as uncertain. Use **Check
request** to look up the original request. Studio does not resend it automatically:
a second click on **Cast skill** is a new cast, and a missing receipt does not
prove the first cast had no effects.

Request receipts prevent duplicate casts with the same request ID and input for
15 minutes. They can outlive the detailed report, logout or an editor listener
stop, but a plugin restart clears them. Up to 8,000 receipts are kept globally,
with a limit of 1,000 per owner.

Live capture retains up to 300 native trace entries with up to 500 detail characters
per entry, for 1–120 seconds (the configured limit may be lower). Capture limits
are shown with the result. One observation can be active per credential, with up
to 20 retained reports. Inputs are limited to 32 KiB and 64 named parameters and
variables each; parameter strings are limited to 4,096 characters. Runtime-reserved
names are rejected. These are real runtime observations, so fixtures, seeded time,
simulation assertions and JUnit reports belong to **Simulation**.

Direct skill variables accept strings, 32-bit integers, finite decimals and JSON
collections. Top-level null, boolean and 64-bit integer variables are rejected by
the native variable bridge. Use named parameters with the skill's declared types,
or explicit strings, for those inputs.

Live casting requires `read`, `debug` and `write` scopes, enabled editor writes,
and `ScenarioLab.LiveExecution.Enabled: true`. `ScenarioLab.LiveExecution.MaxSeconds`
controls the observation maximum, capped at 120. Without write access, Simulation
remains available. Both modes require Premium and `ScenarioLab.Enabled`; neither
depends on `LiveDebug.Enabled`.

## Run a suite

1. Load **Combat encounter**, **Server script** or **Mythic variables & conditions**
   to see calculated results without assertions.
   **Reward once**, **Controlled time**, **Inventory-safe purchase** and
   **Stubbed HTTP** demonstrate optional automated checks. These starters attach their own
   source snapshots. Loading a starter replaces the current suite and attachments;
   export a draft first if you want to keep it.
2. For your own script, select **Your script**. Choose **Current editor file** or
   **Workspace files and open drafts**, then click **Attach snapshot**. Workspace
   snapshots include saved script files and replace matching files with their open
   editor drafts. Inspect the attached sources before running.
3. Define fixtures and action steps in **Suite YAML**. Omit `assert` or use
   `assert: []` to observe the result without checks. Set the
   random seed and UTC clock in **Run settings**.
4. Click **Validate suite**, then **Run suite**. Validation checks the YAML and
   warns about unsupported mechanics. Running the suite shows which parts of the
   skill execute and which checks can be completed.
5. Select a scenario to inspect its **Simulation outcome**, arena replay, calculated changes,
   final fixture state and full trace. Optional assertion results are separate.
   Trace search covers all retained entries, displayed in pages of 50. Export the
   complete report as JSON or JUnit XML.

Runs use attached snapshots until you explicitly attach newer content. **Replay
inputs** repeats a selected run's captured suite, sources, seed and clock, including
after the current editor draft changes. **Set baseline** compares later runs by
scenario ID. The comparison reports status, assertion and final-state changes.
When both reports contain playback, the comparison also shows timing and outcome
changes. A playback difference alone is not counted as a regression; removing a
previously passing scenario is. Check timing or provider behavior on a live server
when your change depends on them.

## Built-in starters

Choose a starter and click **Load starter**, then **Run suite**. The run executes
its configured events and action steps. **Simulate skill** casts only the selected
skill against the fixtures for the chosen observation window.

**Combat encounter** combines conditions, placeholders and scoped variables in
one combat simulation. **Run suite** executes four independent cases:

| Case | Calculated outcome |
| --- | --- |
| Teleport and delayed damage | All gates allow the attack. The boss spends ten energy, teleports and deals three damage followed by five damage ten ticks later. The player and nearby ally finish at twelve health and two hits each; the distant player stays at twenty health and zero hits. |
| Out of range | The current target is thirty blocks away, so the distance gate blocks the attack. |
| Not ready | The boss's boolean readiness variable blocks the attack. |
| Low energy | Five available energy fails the requirement of at least ten. |

Blocked attacks leave health, energy and hit counters unchanged. Select a case to
inspect its conditions, variable changes and timeline. Conditions after the one
that blocked the attack are skipped. The starter has no assertions.

The first damage value comes from
`<caster.var.power>*<global.var.damageScale>`. The follow-up uses
`<skill.var.openingDamage>+2`. Per-target messages resolve `<caster.name>`,
`<target.name>`, the damage variable and `<target.var.hits>` against each selected
player. Playback shows those resolved messages alongside targeting, teleport,
health changes and the requested sound, throw and visual explosion. Use **Edit
fixtures** to change the variables, or attach your own skill snapshot and use the
same fixtures. **Simulate skill** uses the selected scenario's fixtures; **Run
suite** evaluates all four cases.

**Server script** includes a join event and a player visit counter. The
event increments storage, sets a skill variable, sends a welcome message and
schedules a second message twenty ticks later. **Run suite** replays that declared
join event with test data. Real player data is unchanged. The observation window
is twenty ticks and assertions are optional.

**Mythic variables & conditions** supplies a boss with typed power, rage and
enraged variables plus a global multiplier. It calculates eight damage from
`<caster.var.power>*<global.var.multiplier>`, increments the boss's rage and calls
a strike guarded by three variable conditions. **Run suite** runs both independent
cases: the enraged boss hits the player for eight health, while the calm boss's
strike is blocked by its boolean condition. The wrapper still completes in the
calm case because its variable updates ran. The condition results identify the
blocked child skill; the player stays at twenty health. No assertions are needed.

**Metaskill combo** calls a named opening hit, an inline hit and a branched
follow-up repeated on a five-tick interval. It shows that child parameter overrides
leave parent parameters intact and that branched skill-variable changes leave the
parent's shared counter intact. Its three cases observe the full combo, block
named hits through the caster's readiness condition, or stop observation after
the first follow-up with more work pending. Select a call in **Metaskill calls**
to inspect its place in the timeline.

**Status effects** applies timed effects, filters a child skill through target
conditions and calculates percentage damage and healing. Compare its early and
later observation windows to see active effects expire or be cleared. No assertions
are required. The status table shows the initial and final effects; replay shows
the remaining lifetime at the selected tick.

## Timed status effects and health mechanics

Use `potion` to apply a supported effect, `haspotioneffect` to test for it and
`potionclear` to remove it. An effect's
duration counts controlled ticks: an effect applied at tick zero for ten ticks
is absent when a delayed skill resumes at tick ten. An infinite duration uses
`duration=-1`. Levels are zero-based, matching MythicMobs: `level=1` represents
level II. The native defaults are SLOW, 100 ticks and level zero.

For example, attach this ordinary skill source and observe it for ten ticks:

```yaml
MarkedStrike:
  Skills:
  - potion{type=GLOWING;duration=10} @target
  - skill{s=StrikeWhileMarked} @target
  - delay 10
  - skill{s=StrikeWhileMarked} @target
StrikeWhileMarked:
  TargetConditions:
  - haspotioneffect{type=GLOWING} true
  - isplayer true
  Skills:
  - damagepercent{percent=0.25}
```

A target starting at twenty health takes five damage from the first child call.
The second child is blocked because the mark has expired. The report shows
when the mark was applied, when it expired and which conditions ran. Target conditions inspect each
candidate entity, so an unmarked nearby player can be filtered from a radius
selection independently.

Fixtures can also start with active effects:

```yaml
fixtures:
  player:
    potionEffects:
      SLOWNESS: {level: 1, durationTicks: 100}
```

Final entity state includes `potionEffects` keyed by canonical effect name, with
`level`, `durationTicks`, `remainingTicks`, `expiresAtTick` and the configured
`ambient`, `particles` and `icon` flags. Infinite effects report remaining ticks
as `-1` and expiry as `null`. Up to 32 effects are allowed per entity. The optional
`statuses` capability list describes supported effects and replacement behavior.
The modeled types are SPEED, SLOWNESS, HASTE, MINING_FATIGUE, JUMP_BOOST, NAUSEA,
BLINDNESS, NIGHT_VISION, INVISIBILITY, GLOWING, DARKNESS, LUCK, UNLUCK,
DOLPHINS_GRACE, WATER_BREATHING, POISON, WITHER, REGENERATION, RESISTANCE and
ABSORPTION. Native legacy names such as SLOW are accepted.

`overwrite=true` replaces an existing effect. Without it, reapplying an effect can
extend its duration at the same level or keep an existing stronger effect.
Combinations that depend on native hidden-effect stacking or flag merging stop
with an explanation. Use an explicit overwrite when you want replacement.

POISON, WITHER and REGENERATION calculate periodic health changes. RESISTANCE and
ABSORPTION need a combat profile, while Speed and Slowness affect chase speed.
Invisibility does not change native AI visibility, and the preview does not render
effect particles or icons. Unsupported health effects are reported.

Change effects through `potion` and `potionclear`. A `set` step cannot edit them,
because their expiry and playback records must stay in sync.

`damagepercent{percent=0.25}` subtracts a quarter of maximum health;
`currentHealth=true` uses current health instead. `healpercent{multiplier=0.1}`
restores a tenth of maximum health, and `sethealth{amount=10}` sets health within
the entity's health bounds. Percentage damage and healing skip dead targets.
These operations use fixture health. Optional combat profiles add mitigation,
absorption and damage immunity; Bukkit damage or healing events require a live cast. Reviving a dead target
through `sethealth` is unsupported. Health-changing percentages must be nonnegative;
overhealing and advanced damage options require live testing.

## Combat, movement and Model Engine previews

Choose **In-game encounter**, load the starter and run the suite. Its observation
windows show a modeled sentinel pursuing a target, an attack animation and
knockback, and a longer encounter with periodic potion damage. Assertions are
optional. The fixture arena and 3D preview read the same calculated entity state.

### Combat profiles and potion ticks

By default, damage is subtracted directly from health. Add a `combat` profile to
the target to include armor, protection, absorption and damage immunity:

```yaml
fixtures:
  player:
    combat:
      armor: 14
      toughness: 2
      protection: 2
      resistance: 0
      absorption: 2
      maximumNoDamageTicks: 20
```

Armor and toughness reduce an ordinary hit, then resistance and generic
protection reduce it further. Absorption is consumed before health. `protection`
is the combined applicable enchantment protection value, rather than an armor
inventory. During the first half of the damage immunity window, an equal or
weaker hit is blocked and a stronger hit contributes its excess damage. The
report retains the requested amount, each reduction stage, absorbed amount and
calculated health change. Mythic's supported ignore flags are checked separately.

POISON, WITHER and REGENERATION use their effect durations and zero-based levels
to schedule controlled health pulses. Damage and healing use the same fixture
health as ordinary skills. Resistance and absorption effects participate in an
explicit combat profile. This does not fire native damage events or reproduce
arbitrary plugin, equipment, species or damage-type modifications.

### Fixture movement and AI

Enable a movement profile on each entity that should physically move. Supply
solid unit cubes to define floors and obstacles; an empty block list is empty
space, rather than an implicit Minecraft world.

```yaml
fixtures:
  solidBlocks:
  - {world: arena, x: 0, y: 63, z: 0}
  entities:
    boss:
      location: {world: arena, x: 0.5, y: 64, z: 0.5}
      target: player
      physics:
        enabled: true
        width: 0.6
        height: 1.8
        velocity: {x: 0, y: 0, z: 0}
      ai:
        enabled: true
        speed: 0.1
        range: 1.8
        damage: 2
        cooldown: 20
```

On each simulated tick, the movement profile calculates gravity, drag, collisions,
landing and fall damage. Supported velocity and throw mechanics move entities
with a profile; for other entities, the report records the request.

An AI profile without selector lists follows its current living target in a
straight line and tries melee attacks within its range and cooldown. Combat
profiles determine the resulting damage. Each case allows up to 2,000 movement
ticks, 64 entities and 256 solid blocks.

To test authored Mythic AI, supply `ai.goals` and `ai.targets` using the native
priority-prefixed selector syntax. For example:

```yaml
fixtures:
  entities:
    boss:
      type: ZOMBIE
      location: {world: world, x: 0, y: 64, z: 0}
      physics: {enabled: true, onGround: true}
      ai:
        enabled: true
        speed: 0.12
        range: 1.8
        damage: 3
        cooldown: 20
        followRange: 24
        goals: [clear, '1 meleeattack', '2 randomstroll']
        targets: [clear, '1 players', '2 hurtbytarget']
```

Selectors choose among the living entities in your fixtures. Define floors and
obstacles with `solidBlocks`; the simulator does not read your world's terrain.
An empty goal list, or a list containing only `clear`, leaves the mob without a
melee goal. `enabled: false` pauses AI while physics and scheduled skills continue.
Set `owner` to another fixture entity's ID and use `team` to group allies. The
simulator does not read native faction relationships.

AI uses repeatable approximations of the supported goals and target selectors.
The report records target choices, active goals and routes around obstacles.
Minecraft's native brain, species defaults, fluid navigation and complex collision
shapes need a live test. Unsupported selectors and attributes appear in coverage.
The [Mythic AI reference](https://wiki.mythiccraft.io/mythicmobs/Mobs/Custom-AI)
describes the configuration syntax. Check the simulator's capability list for
supported options and their limitations.

Choose **Custom AI encounter** to compare routing
around a wall, an open route and a skill-controlled AI pause. Its AI panel shows
the selected target, active goal, path status and measured work counters. The
X/Z arena shows the wall's position. The starter needs no assertions.

The simulator covers 31 goal types, including four conditional variants, and
14 target selector types:

| Family | Selectors |
| --- | --- |
| Pursuit and melee | `meleeattack`, `zombieattack`, `spiderattack`, `movetowardstarget`, `movewithindistanceoftarget` |
| Following and routes | `gotolocation`, `gotoowner`, `gotoparent`, `gotospawnlocation`, `followroute`, `patrolroute` |
| Avoidance | `fleeconditional`, `fleefaction`, `fleegolems`, `fleeplayers`, `fleevillagers`, `fleewolf`, `horrified`, `panic` |
| Other goals | `donothing`, `randomstroll`, `randomlookaround`, `randomnod`, `lookatplayer`, `lookattarget`, `leaptowardstarget`, `float` |
| Conditional goals | `gotolocationconditional`, `meleeattackconditional`, `movetowardstargetconditional`, `movewithindistanceoftargetconditional` |
| Target selectors | `players`, `villagers`, `irongolems`, `monsters`, `hurtbytarget`, `nearestconditionaltarget`, `nearestotherfaction`, `nearestotherfactionmonsters`, `nearestspecificfaction`, `nearestspecificfactionmonsters`, `ownerhurtby`, `ownertarget`, `parenthurtby`, `parenttarget` |

Selector priorities, `clear`, target `reset` and supported aliases work in the
fixtures. Each selector list accepts at most 32 entries. `runaigoalselector`,
`runaitargetselector`, `setai` and `setspeed` can change the fixture's AI during a
skill. Speed changes multiply its configured base speed. Supported conditional
selectors use the runner's ordinary entity condition evaluator.

Ranged weapon goals and projectile aiming, door interaction, breeding, creeper
swelling, grass eating, sun/village behavior, random flying and navigation to
native block/fluid features require a live test. They are listed as unsupported
goals. Specify the selectors you want to test; the simulator does not add a
species' default AI.

Simulation runs on an editor HTTP worker, with at most two runs at once and a
three-second limit per suite. It also limits operations, pathfinding and report
size. Simulated mobs never enter the live world. Browser playback uses the saved
decisions and positions, so replaying a result does not rerun the AI.

Start with one or two moving mobs and a 200-tick window. Increase the encounter
size gradually and check the work counters. Movement and decision records share
a 1 MiB playback text limit per case; many moving entities can reach it before
2,000 ticks. Reaching a limit stops the run with an explanation and keeps the
recorded portion. Shorten the window or reduce the number of mobs to continue.

### Animated model and camera views

Open **Textures**, then choose **Animation preview** in the **Texture view**
dropdown. Import a `.bbmodel` or choose a server model, then select one of its
animations. Custom states appear alongside idle, walk and attack when the model
includes them. The preview uses the model's bones, pivots, textures and supported
animation tracks. Play, change speed or scrub through ticks to inspect it.
Unsupported animation features are listed with the model.

Choose **World sky** or **Studio** for the background and **Day** or **Night** for
lighting. These settings travel with the exported draft, even without block
textures. They change the preview's appearance; simulation time and conditions
use the suite's clock. The world sky is procedural. Weather, client shaders and
biome lighting need an in-game check.

Textures set to the Blockbench **Emissive** render mode (`render_mode: emissive`)
are drawn the way Model Engine draws them: every face using the texture glows at
full light, day or night. Set the mode in [Model Studio](Model-Studio#make-a-texture-glow)
or in Blockbench. **Emissive textures** under Preview settings chooses the look,
matching Model Engine's `Model-Generator.Emissive-Mode`:

- **Vanilla** (`VANILLA`, the default): glowing faces keep Minecraft's face shading.
- **Fullbright** (`FULLBRIGHT`): glowing faces are flat and fully lit, like the
  Blockbench preview. In game this needs `Create-Shader: true` and a 1.21.6 or
  newer client; 1.21.2 to 1.21.5 clients still see the Vanilla look.

The choice is a preference for this browser, shared with Model Studio. It is not
stored in the draft and does not read or change the server's setting. Cubes with
`light_emission` from 0 to 15 receive an approximate minimum self-light level;
Model Engine does not import that field. Emissive parts do not light nearby
blocks. Model Engine builds without emissive texture support ignore the render
mode. Check glow outlines, custom glow metadata, PBR channels and additive
materials in game. Bloom and dynamic lights are not rendered.

Each image is limited to 4 megapixels and 4,096 pixels per side. Model PNGs share
an 8-megapixel decoded-image budget. Terrain images and grass tinting use a
separate 8-megapixel budget. Identical model PNGs reuse one decoded image to
reduce browser and GPU memory use.

**Export GIF** renders the selected camera, model, textures and animation range
into an animated GIF in the browser. Exports support up to ten seconds, 200
frames, a 640-pixel longest side and a 20 MiB output. Progress and cancellation
are available. When rendering finishes, choose **Download GIF** to save the
result. The link stays available for another download until a new render
replaces it or the preview closes. Export reuses captured inputs and does not
run a server skill.

Choose **Export to simulator** to open a Scenario Lab draft with the model,
animation settings and terrain textures. Run the draft when you are ready.
Only drafts exported from Animation preview show a 3D view; ordinary starters
use the outcome tables, timeline and X/Z arena. The exported suite and run history
keep their model assets. GIFs hide the 3D helper grid; interactive previews keep it.

Export also checks Mythic mob sources for that model ID, including model
mechanics reached through named skills. Select the matching mobs to include;
up to eight mobs can be exported as separate scenario cases. The export captures
their definitions and called skills from the server again before preparing the
draft. The source archive keeps the original YAML. The simulation copies include
conditions, variables, targeters and trigger bindings. Export reports missing
skills, ambiguous names, dynamic references and sources that exceeded its limits.

Imported mob fixtures use literal health, damage, movement speed, follow range and
NoAI values when available. Explicit `AIGoalSelectors`/`AIGoals` and
`AITargetSelectors`/`AITargets` lists carry into their AI fixture, including
priorities and clearing. Spawn, timer, melee attack, damaged and death bindings
fire at the corresponding points in the simulated encounter. Other triggers,
species defaults, remaining mob Options and level scaling need live testing.
Timer intervals start from the scenario clock and can differ from the server's
current timer phase. Unsupported bindings appear in coverage. If no matching
mob is found, you can choose an animation-only export.

In an exported simulation, select an entity/model slot and a camera view: orbit
for inspection, caster or target eye views, or chase. Playback and tick scrubbing
share the simulation clock, so camera positions, facing and animation progress
follow the calculated encounter. This viewer follows recorded skill states;
animation inspection and render export live in the Textures workspace.

The selected entity and model slot render their full textured mesh. Other actors
appear as simple bodies using their fixture dimensions. Eye views assume a
standing player's eye height of 1.62 blocks; mob eye height is approximated as
90% of the configured body height. These camera offsets do not reproduce every
entity species, pose or native eye-height adjustment.

Model Engine `model`, `state`/`animation` and visual `scale` mechanics change
the recorded model state. `state` supports speed, loop/hold/once, lerp-in/out,
force restart and removal. Native frame timing includes the initial transition
tick and rendered endpoint; a twenty-tick once clip with zero lerps is retained
through tick twenty-one and removed at tick twenty-two. Default idle, walk and
death clips follow modeled movement and health when present.
Default idle/walk transitions use five-tick fades. Animation speed follows the
source runtime's frame updates. A clip calculation stops after 200,000 updates;
very slow or long clips can reach this limit.

Define animation lengths and loop settings under `fixtures.models`:

```yaml
fixtures:
  models:
    lab_sentinel:
      animations:
        idle: {lengthTicks: 40, loop: loop}
        attack: {lengthTicks: 20, loop: once}
        death: {lengthTicks: 20, loop: hold}
```

Attach the matching model asset in Animation preview, or select a source model
through the server model browser. Runs and exports keep a copy of the attached
model and textures. The browser renders geometry; the server calculates the
animation state used by the simulation. Missing textures,
unsupported animation expressions and unsupported model features are reported.
Bezier keyframes, global-space rotation tracks, Molang expressions and animation
effect or script timelines produce warnings, and affected animation clips are
omitted. The browser does not execute Molang or model scripts.

The server model finder lists `.bbmodel` files from installed providers,
including Model Engine blueprints and models in Mythic packs. Search by model ID
or source path, select the source, then attach it to the selected fixture entity.
The suggested Model Engine ID is the lowercase filename without its final
extension. Folders and the Blockbench document name do not change that ID.
Different files with the same ID remain separate choices and produce a warning.
The list shows readable files, which may include models that are not loaded in
Model Engine. A server with only its generated resource pack still needs the
original `.bbmodel` to preview its authored bone animations.

Ground textures can use the server-version Minecraft assets or a selected server
resource-pack folder. The preview provides grass block, dirt, stone, oak planks,
cobblestone and sand presets, with separate top, side and bottom faces. Grass uses
a default tint; it does not sample a live world's biome. The selected material
changes the appearance of fixture blocks, while their collision stays a full
unit cube. These presets do not evaluate arbitrary blockstates or pack shaders.
Missing pack faces fall back to vanilla when available and are reported.

Minecraft textures come from the version-matched asset cache configured under
`LocalEditor.VanillaAssets`; they are not bundled in StarScript.
Selected texture images and source information are captured with the browser's
suite, history and exports. Browser playback can reuse those captured images
without requesting the server every frame. Terrain images and model geometry are
not sent to the isolated simulation runner.

Check the final appearance in game with your resource pack. Display-entity
packets, shaders, client interpolation, custom render behavior and procedural IK
are outside this preview. Visual model scale does not change collision dimensions;
set `physics.width` and `physics.height` separately. Model hitbox scaling is unsupported.

## Reusable metaskills

Attach every file used by a skill chain. Named calls such as `skill{s=Strike}`,
`metaskill{s=Strike}` and `skill:Strike` execute the captured definition and inherit
the selected targets unless the calling line supplies another targeter. Inline
skill lists can contain further named or inline calls:

```yaml
Combo:
  Skills:
  - setvariable{var=skill.hits;type=INTEGER;value=0}
  - skill{s=Strike;damage=3;label=Opening} @target
  - skill{s=[
      - delay 5
      - skill{s=Strike;damage=2;label=Follow-up}
      ]} @target

Strike:
  Skills:
  - damage{amount=<skill.damage>;ignorearmor=true}
  - variableadd{var=skill.hits;amount=1}
  - message{m="<skill.label>: <target.name> takes <skill.damage> damage; hit <skill.var.hits>"}
```

With a boss caster and a player target starting at twenty health, `Combo` applies
three damage immediately and two damage at tick five. The inline delay suspends
its own list; other lines in the parent can continue. Observe at least five ticks
to include the follow-up. Nothing in this example requires an assertion.

Custom call attributes become parameters read with `<skill.parameter>`. Each
child receives a copy of its parent's parameter map; an override belongs to that
child and its descendants. Parameters are separate from `<skill.var.name>`
variables. Ordinary calls share skill variables with their chain.

A named metaskill checks its conditions with the inherited parameters, then uses
the call's overrides for its mechanics. When these values differ, the calls table
shows both the condition inputs and execution inputs. Calls that combine
parameter overrides with child `TargetConditions` are unsupported because their
native target filtering is not modeled.

Use `branch=true` or `fork=true` to copy the current skill-variable registry into
a separate branch. It starts with the caller's values, but its later skill-variable
changes do not overwrite the caller. Entity, world and global variables and entity
health remain shared: branching does not create a separate fixture world.

The **Metaskill calls** table shows each call's parent, status, targets, resolved
parameters and variable branch. You can follow the same call or branch through
delays in the timeline. Inline calls link to their calling line.

The final skill-variable view belongs to the most recent top-level cast. Check a
branch's events and calculated changes for its own values; they are kept separate
from the parent's values.

### Mechanic timing

`delay 10` pauses the remaining lines in that skill list. The universal attribute
`damage{amount=2;delay=10}` schedules only that mechanic; the next line can run
immediately. Pending work stays visible when the observation window ends early.

For a positive `repeatInterval`, `repeat=2;repeatInterval=5` executes once at the
initial time, then twice more at five-tick intervals. With a ten-tick delay, those
executions occur at ticks ten, fifteen and twenty. When `repeatInterval=0`, Mythic's
different rule applies: `repeat=2` executes twice immediately, and that immediate
repeat form ignores the mechanic delay. The `repeatI` alias is also accepted.

Repeated and delayed mechanics use the same simulation clock and skill context.
A targeter runs when its scheduled mechanic executes, using positions and the
mob's current target at that tick. Inherited targets keep their captured IDs.
Delayed work checks whether the caster is alive and records cancellation when
the caster has died, subject to the supported event-cause rules.

Unsupported reserved attributes are reported as unsupported rather than passed through
as custom parameters. Dynamic skill names, server threading and world physics
need live testing.

Timing modifiers combined with a nonzero mechanic `cooldown` are unsupported;
the native runtime checks that cooldown on every scheduled execution. A
metaskill's own `Cooldown` and `OnCooldownSkill` remain supported. Iteration values
are skill variables, read as `<skill.var.itr>` and `<skill.var.interval>`.

## Observe a skill without assertions

The simulator runs supported skill lines with your test data.
For example, a player with 20 health hit by `damage{amount=5}` ends with 15 health
in the fixture model. An assertion is only needed if you want an automatic check
that this result stays unchanged after later edits.

Each case includes an ordered playback from its initial entities to the final
calculated state. Use **Play timeline** or the timeline slider to inspect targeting, movement,
health changes, condition gates, cooldown blocks and delayed continuations.
The condition table shows the subject, value, type, expected result and decision
for each condition that ran. Conditions after an earlier block are skipped.
Sound, particle and summon entries record requested effects. Throw changes
velocity for entities with a physics profile and records the request for others.

Execution outcomes describe what ran:

| Outcome | Meaning |
| --- | --- |
| Completed | The supported execution finished within the chosen clock window. |
| Blocked | The initial calls were stopped by conditions or cooldowns. Their call counts can still increase even though no mechanics ran. |
| Pending | Delayed work remains. The result includes the pending count and next due tick; advance the observation window to inspect it. |
| Unsupported | Execution reached behavior the fixture model cannot calculate. Earlier recorded changes remain available as partial results. |
| Error | Invalid fixtures or a work/output limit stopped execution. Earlier recorded changes remain available as partial results. |

Checks separately show **not requested**, **passed**, **failed** or **incomplete**.
Incomplete means execution stopped before every declared check could run. A failed
check does not change the simulated entity state or force a different outcome.

## Define fixtures and optional assertions

Save the following source as a script, or attach equivalent editor content:

```yaml
LabClaimReward:
  Conditions:
  - hasstorage{key=claimed;value=true} false
  Skills:
  - setstorage{key=claimed;value=true}
  - skill{s=LabReward}
LabReward:
  Skills:
  - incrementstorage{key=coins;amount=10}
  - message{m="Reward granted"} @self
```

Use this suite to check that repeating the claim only pays once:

```yaml
version: 1
name: Reward can only be claimed once
seed: 42
clock: '2026-01-01T00:00:00Z'
fixtures:
  storage:
    claimed: false
  player:
    name: TestPlayer
    online: true
scenarios:
- id: claim-twice
  name: Repeated reward claim
  steps:
  - cast: LabClaimReward
  - cast: LabClaimReward
  assert:
  - path: storage.claimed
    equals: true
  - path: storage.coins
    equals: 10
  - path: calls.LabReward
    equals: 1
```

Each scenario starts with fresh fixtures. Its own `fixtures` override matching
values from the suite, including values inside nested maps. An empty map leaves
the inherited entries in place.

Set the suite's optional `repeat` value to repeat its cases with derived random
seeds. Each case report includes the seed used. The UI seed and clock take
precedence over the YAML values and are included in exports. A final `assert`
list is optional and can be empty; an intermediate `assert` step needs at least
one check.

### Caster and target fixtures for Mythic skills

Use `player` for a single test player. Add named `entities` when a
skill needs a mob caster, another target or nearby players. `caster`, `target`
and `trigger` reference fixture entity IDs; `player` is the ID of the player
fixture. Positions are explicit and include a world name. A fixture mob's
`target` is its current AI target. The suite or cast step's `target` supplies the
skill's initial target list; it does not change a mob's AI target. `@target` and
`targetwithin` read the fixture mob's own current target.

With the stock MythicMobs `ExampleSkills.yml` attached, this suite checks the
delayed damage and teleportation in `SmashAttack`:

```yaml
version: 1
name: SmashAttack against a nearby player
fixtures:
  caster: boss
  target: player
  player:
    name: TestPlayer
    health: 20
    online: true
    location: {world: arena, x: 5, y: 64, z: 0}
  entities:
    boss:
      kind: mob
      name: TestBoss
      health: 100
      maxHealth: 100
      location: {world: arena, x: 0, y: 64, z: 0}
      target: player
scenarios:
- id: delayed-smash
  steps:
  - cast: SmashAttack
  - advance: 10
  assert:
  - {path: calls.SmashAttack, equals: 1}
  - {path: player.health, equals: 15}
  - {path: entities.boss.location.x, equals: 5}
  - {path: pendingTasks, equals: 0}
```

Here `advance: 10` means ten simulated ticks, or half a second. Without that step,
the skill is still waiting at `delay 10` and its damage has not occurred. The
health and position assertions check the calculated result. This example has no
physics profile, so knockback is recorded without moving the target. Summons and
visual/audio effects are also recorded requests. Check them with a live cast.

| Fixture | Purpose |
| --- | --- |
| `state` | Arbitrary test state that steps can inspect and change. |
| `storage`, `globalStorage`, `skillStorage` | Isolated storage values for the corresponding storage scopes. |
| `customStorage` | Custom storage groups, for example `{market: {balance: 10}}`. |
| `variables` | Typed Mythic skill, global, world and entity variable registries. See below. |
| `vars` | Legacy skill-variable fixture shorthand; `variables.skill` overrides matching names. |
| `player` | One fixture player's identity, health, maximum health, level, online state, permissions and material inventory. |
| `entities`, `caster`, `target`, `trigger` | Up to 64 named fixture entities, including `player`, with explicit identity, health and positions for native target selection. |
| `http` | Explicit external-response fixtures; the runner makes no network request. |

Additional entities have their own identity, health and targeting state.
Player/skill storage, inventory transactions and non-global HTTP fixtures require
the primary `player` as caster. Using another entity for those operations produces
an unsupported result. The simulator does not create separate player accounts
for fixture entities.

Final state includes `vars`, `variables`, `calls`, `effects`, `http`, `tick`, `time`,
`pendingTasks` and `nextTaskTick` alongside fixture state. Storage mechanics persist
strings; numeric assertions accept numeric strings, and boolean assertions accept
`true`/`false` strings. Calls count entries into a supplied skill, including calls
that are later skipped by a condition or cooldown.

### Mythic variables and condition gates

Put starting values under the scope that owns them. Caster and target scopes read
the corresponding entity's variables when the skill runs. They share that entity's
values rather than keeping separate copies.

```yaml
fixtures:
  caster: boss
  target: player
  player:
    health: 20
  entities:
    boss:
      kind: mob
      target: player
  variables:
    skill:
      label: {type: STRING, value: "charged"}
    global:
      multiplier: {type: DOUBLE, value: 2}
    world:
      world:
        difficulty: {type: INTEGER, value: 1}
    entities:
      boss:
        power: {type: DOUBLE, value: 4}
        enraged: {type: BOOLEAN, value: true}
      player:
        marked: {type: BOOLEAN, value: false}
```

Supported scalar types are `INTEGER`, `LONG`, `FLOAT`, `DOUBLE`, `BOOLEAN` and
`STRING`. Use explicit types when numeric precision or comparison behavior matters.
Names are simple keys of up to 128 characters. Each registry allows 1,024 entries,
with up to 16 Ki characters per value. Plain scalar fixture values infer their
type; this shorthand is specific to fixtures.

An entry can also declare `expiresAfterTicks` and `save`. Expiry uses the scenario
clock. The report includes save metadata, but no variables are saved to the server.
A positive expiry sets Mythic's savable timestamp marker even with `save: false`.
A temporary variable without expiry cannot be saved.

Use Mythic variable mechanics and placeholders in your attached skill:

```yaml
LabVariableHit:
  Conditions:
  - variableequals{var=caster.enraged;value=true} true
  Skills:
  - setvariable{var=skill.damage;type=DOUBLE;value="<caster.var.power>*<global.var.multiplier>"} @self
  - damage{amount=<skill.var.damage>} @target
  - setvariable{var=target.marked;type=BOOLEAN;value=true} @target
```

`setvariable`, `variableadd`, `variablesubtract` and `variableunset` use the
selected mechanic targets, including native aliases. A caster- or global-scoped
increment targeted at several entities can therefore run several times. Skill
variables start fresh for each top-level cast or declared event, using the skill
fixture seed. Normal nested calls and delayed work retain that chain's registry.
Entity, global and world values persist between actions within the same case;
each case starts from fresh fixtures. Transaction callbacks copy skill variables.
Mechanic expiry accepts `duration`, `d`, `expire` or `e` as a fixed integer tick
count from zero to 10,000,000. Zero with `save=false` means temporary without
expiry. Adding or subtracting without a positive duration preserves the existing
deadline; a positive duration refreshes it from the current tick.

Placeholders include `<skill.var.name>`, `<caster.var.name>`,
`<target.var.name>`, `<global.var.name>` and `<world.var.name>`. Missing values
resolve to `UNDEFINED`; use a fallback such as `<caster.var.power|4>` when needed.
Fallbacks cover a missing entry in an available registry. A registry unavailable
in that evaluation context still resolves to `UNDEFINED`.
Legacy `<mob.var.name>`, `<player.var.name>` and `<dropper.var.name>` resolve
through caster scope, following Mythic's source rewrite.
There is no separate Mythic trigger-variable scope. Use `TriggerConditions` to
test a trigger entity's caster/target-scoped registry.

Numeric variable inputs support arithmetic with parentheses,
unary signs and `+`, `-`, `*`, `/`, `%`, `^`. Function calls and external parsers
are not evaluated, and a leading `=` is unsupported. Expressions are limited to
1,024 characters, with limits on parser work and nesting.

Some negative `LONG` literals are unsupported in skill input. Set those values
with typed fixtures. Arithmetic on a missing variable is also unsupported;
define it first.

Supported variable conditions are `variableequals`, `variableisset` and
`variableinrange`, including native aliases and `scope`/`s` overrides. Evaluation
keeps Mythic's context differences:

| Gate | Variable lookup |
| --- | --- |
| `Conditions` | Uses caster metadata; `target` variable scope refers to the caster entity passed to the condition. |
| `TargetConditions` | Filters inherited targets. Equality/range checks retain metadata; `variableisset` uses the entity-only lookup, so skill variables are unavailable there. |
| `TriggerConditions` | Uses the trigger entity without skill metadata. Caster/target variable scopes refer to that entity; skill variables are unavailable. |

Supported entity gates also work in `TargetConditions` and `TriggerConditions`:
health, player identity, death, online state and supported potion presence.
These conditions inspect the supplied target or trigger entity. Validation and
run reports identify unsupported condition contexts. Trigger health and potion
conditions accept literal values only: their native checks run without the
original skill metadata. `isplayer` also requires the fixture player to be online.
Mythic's range condition reads the registry through a float conversion: an absent
value, or a `LONG` variable unsupported by that native getter, compares as zero.
Use typed equality when checking a `LONG` value. The condition report retains
the stored value and the numeric comparison details.

Cooldown checks run before target, trigger and caster conditions. Conditions use
their actual boolean result and the requested `true`/`false` action. Unsupported
actions or conditions stop with an explicit unsupported result. A target filter
that removes every target blocks the skill by default; `CancelIfNoTargets: false`
allows remaining work to continue.

Final `variables` contains raw values under `skill`, `global`, `world` and
`entities`, plus a matching `metadata` tree with each variable's `type`, `save`
and `expiresAtTick`. `vars` remains the raw skill-variable view for compatibility.
Calculated changes and playback use paths such as
`variables.entities.boss.rage`; these paths also work in optional assertions.
`LONG` values outside the browser's safe integer range are shown as decimal
strings, with `LONG` retained in their type metadata. The legacy `vars` view uses
numbers. Use these paths to inspect results or write assertions. Set starting
values in fixtures and change them through variable mechanics.

Assertions use one operator and a `path`. Supported operators are `equals`,
`notEquals`, `exists`, `contains`, `count`, `gte`, `lte`, `gt` and `lt`. Paths support
map keys and list indices, such as `effects.message.0`. `contains` checks a map key,
list value or text substring. `count` checks an existing collection, map or string;
use `exists: false` for an effect that has not been created. An optional `message`
provides the failure text.

## Control time and record actions

Supported action steps are:

```yaml
steps:
- cast: LabStart
- event: join
  script: LabWelcome
  fields:
    example: value
- set:
    path: storage.coins
    value: 10
- assert:
  - path: effects.message
    exists: false
- advance: 20
```

An event step needs an attached script with a matching trigger binding, such as
a skill line ending in `~onJoin`. Its `fields` supply the test event data. It does
not fire a Bukkit event, and trigger modifiers require live testing.

`advance` moves the virtual clock in ticks, with 20 ticks per second. A `delay 20`
suspends the rest of that skill until the clock advances far enough. For example,
cast a skill containing `delay 20` followed by a message, assert that the message
does not exist, advance 19 ticks, assert again, then advance one tick and check the
message count. Delayed work is not automatically drained at the end of a case.
Inspect `pendingTasks` and `nextTaskTick` or assert that no work remains.

The **Action recorder** builds up to 200 explicit fixture actions for a selected
scenario: casts, declared events, clock advances, fixture updates and intermediate
assertions. For **Check assertion**, enter the path and one JSON comparison such as
`{"count":1}` or `{"exists":false}`. **Insert steps** appends the recorded sequence
to the scenario YAML. **Replay recording** runs the sequence appended to a captured
copy of the suite. Existing steps remain in that copy. Recording actions does not
observe gameplay; **Live capture** shows observations from actual executions.

## Inventory and external-response checks

The **Inventory-safe purchase** starter checks `itemtransaction` with room for an
item and with a full inventory. The model counts plain material identifiers and
uses `player.inventorySlots` plus explicit `player.stackSizes`, defaulting to 64
items per stack. For example, `STONE: 2304` fills 36 slots when its stack size is 64.
It checks balance, levels, material costs, capacity and the resulting status.
Custom items, item components, native material validity and actual inventory event
behavior require a live server.

HTTP fixtures match method and URL, and optionally exact `requestBody`. Example:

```yaml
fixtures:
  http:
  - method: GET
    url: https://example.invalid/offer
    status: 200
    body: available
    times: 1
    delayTicks: 2
```

Use `httprequest{id=offer;url=https://example.invalid/offer;method=GET}` in a supplied
skill, advance two ticks, then invoke a skill using
`webresult{id=offer;field=body;variable=body}`. Assert `vars.body` equals `available`.
An unmatched request produces **unsupported** without opening a connection.
Set `verifyStubs: true` on a scenario to fail if expected fixture responses remain
unused. Without `delayTicks`, matched responses are available immediately.

## Supported simulation and limits

Open **Fixtures and supported simulation** for the capability list, also available
through the API. Check the supported options as well as the mechanic name.
Unsupported arguments, placeholders, targeters and script settings produce an
**unsupported** result when they run.

| Area | Supported subset |
| --- | --- |
| Storage | `setstorage`, `getstorage`, `removestorage`, `incrementstorage`, `decrementstorage`; isolated player/global/skill/custom scopes. `decrementstorage` retains the runtime alias behavior: the supplied amount keeps its sign. |
| Variables and calls | Typed skill/caster/target/world/global variables through `setvariable`, `variableadd`, `variablesubtract`, `variableunset` and native aliases; captured named and inline metaskills, call parameters and branched skill variables; unweighted `randomskill` choices and the graph-generated boolean `switch` shape (`case true=NamedSkill case default=NamedSkill`, in that order, with `uniqueresult=true`). |
| Effects and time | Messages; health changes through `heal`, `damage`, `healpercent`, `damagepercent` and `sethealth`; cooldowns; delayed skills and mechanic `delay`/`repeat`/`repeatInterval` scheduling within the work limits below. |
| Entity state | Separate entities, optional combat profiles, potion effects through `potion`/`potionclear`, optional movement/AI, model animation state, zero-spread teleport, `targetwithin`, strict radius selection and per-caster cooldowns. Native damage events and custom provider changes need live testing. |
| Recorded effects | `sound`/`effect:sound`, `particles`/`effect:particles`, visual `effect:explosion` and `summon` record requested effects. Throw changes velocity when its target has a physics profile, otherwise it records the request. Native spawned mobs and plain damaging `explosion` are unsupported. |
| Transactions | `itemtransaction`/`payandreward` with fixture materials, levels and player/global currency storage. |
| HTTP | `httprequest`, `httpget`, `webrequest` and `webresult` against explicit fixtures. |
| Conditions | `hasstorage`, `storageequals`, `variableequals`, `variableisset`, `variableinrange`, `haspermission`, `permission`, `isplayer`, `isdead`, `isonline`, `health`, `haspotioneffect`, `chance`, `stringequals`, `comparevalues`. Supported entity gates can filter targets and check the trigger. |
| Targeters | `@self`, `@caster`, `@trigger`, `@target`/`@t`, and `@PlayersInRadius`/`@PIR` against positioned fixture players. Unsupported selector/filter options are reported. |
| Placeholders | Mythic scalar variables in skill/caster/target/world/global scopes with fallbacks, `<skill.parameter>` call parameters, supported caster/mob/target/trigger identity and health fields, `<&co>`, declared event fields, `scenario.tick`, `scenario.time` and seeded `scenario.random`. |

Each top-level `cast` or `event` starts with fresh skill variables. Nested normal
skill calls share their chain's variables; delayed continuations retain that
chain's registry. The final `vars` view belongs to the most recent top-level
cast; older delayed work and separate branches do not replace it. Transaction
callbacks receive a copied registry. Persistent fixture storage
remains available across actions in the same scenario.

Some supported mechanics have narrower options here. `stringequals` is case-sensitive
and requires both operands; `ignorecase` is unsupported. `variableequals` requires
`value`, `val` or `v`. `setvariable` defaults to `INTEGER`; numeric types keep
their native precision and overflow behavior. Boolean addition/subtraction uses
OR/AND, and string addition/subtraction appends/removes text. Collections, vectors,
locations, variable property extractors and plugin-defined variable types require
live testing. Unsupported math functions or syntax remain explicit. A `randomskill`
target with conditions or a cooldown is unsupported because native eligibility and
retry behavior are outside this model.

Delay lines accept `delay 20` or `delay{ticks=20}`. HTTP request options `headers`,
`type` and `timeout` require live testing and are unsupported here. Responses start
as `PENDING` and become `COMPLETE` when their fixture completion runs. An
HTTP fixture request must use an absolute HTTP(S) URL with a host and no user info
or fragment, and a native supported HTTP method. Host allowlists and DNS behavior
still require live testing. A fresh database read is unsupported;
`getstorage` uses its literal `default` value, and
`incrementstorage` takes a fixed numeric amount. Large numeric exponents and
expanded decimal values have size limits to keep calculations and output manageable.

Use a live server to test world behavior, scheduling, packets, real databases,
SQL, provider internals, custom items and unlisted mechanics. A completed
simulation covers the supported behavior described here. JUnit marks unsupported
cases as skipped; the CI runner returns a failing exit status for them.

| Limit | Budget |
| --- | --- |
| Suite YAML | 256 KiB. |
| Sources | 1–128 files; 2 MiB total encoded source records. |
| Source validation | Up to 1,000 named skills and 200 findings per skill; names and individual lines up to 16 Ki characters, with 1 Mi characters of warning text. A run also checks each path it executes. |
| Fixture entities | Up to 64, including `player`. |
| API request | Up to 8 MiB, including any baseline; server configuration may lower this limit. |
| Cases | 100 including repeats. |
| Steps / final assertions | Up to 1,000 of each per case. |
| Intermediate assertions | Up to 1,000 per assertion step. |
| Simulation work | 10,000 operations and 4,000 trace entries per case; nested calls up to 32; three seconds per suite. |
| Playback | Up to 4,000 ordered events and 1 Mi characters per case, also subject to the final report budget. Overflow stops execution visibly; events are not sampled. |
| Controlled clock | Up to 10 million ticks. |
| Value and output size | Values up to 16 Ki characters; state and trace up to 1 Mi characters each per case; all case reports must fit within the 8 MiB final response. |
| Browser history | Up to 12 runs within 16 MiB, retaining the current report for export. |
| Local recovery | 1 MiB per workspace, up to five workspaces and five saved runs per workspace; results are pruned first, then oversized source attachments. |
| Server history | Per credential, up to 20 runs within 8 MiB; sessions expire after 15 minutes without a Scenario Lab request. |

Reaching a simulation limit stops the run with a failure; trace entries are not
dropped to make it fit. Download important suites and reports before closing the
browser; saved local data can be unavailable or evicted by the browser. **Clear local recovery**
removes this workspace's saved data and disables further writes until reconnecting.
Disconnecting keeps the in-memory suite and attachments available for export and
hides results. A different workspace login starts a separate view. If local
recovery cannot keep the source attachments, Studio asks you to export the full
suite before switching or disconnecting. **Cancel request** stops waiting in the
browser and ignores late responses. It does not interrupt the server's work.

## Enable access and use CI

Scenario Lab needs Premium, `ScenarioLab.Enabled: true`, and both `read` and `debug`
scopes. It does not require `write` or `reload`, and it works independently of
`LiveDebug.Enabled`. A plain read-only login with only `read` cannot run scenarios;
a token with `[read, debug]` can run them without file-write access.

The API also works when `LocalEditor.Enabled` is false and the Editor API listener
is enabled. All Scenario Lab routes require the same edition and scopes.

The source repository's `tools/scenario-lab.mjs` runner requires Node.js 22 or
newer. It sends snapshots to the listener and writes `report.json` and `junit.xml`.
Store credentials in your CI secret environment:

```powershell
$env:STARSCRIPT_EDITOR_URL = 'http://127.0.0.1:8766'
# Supply STARSCRIPT_EDITOR_TOKEN through your secret environment.
node tools/scenario-lab.mjs --suite quest-suite.yml --sources scripts --out results
node tools/scenario-lab.mjs --bundle starscript-scenario-suite.json --out results
node tools/scenario-lab.mjs --bundle starscript-scenario-suite.json --baseline results/report.json --out comparison
```

`--validate` writes `validation.json` without executing cases. `--source` attaches
one file; `--sources` recursively collects YAML while skipping symlinks, `.git`,
`node_modules`, `.gradle` and `build`. `--url` overrides the URL environment setting.
An exported Studio bundle contains suite YAML, captured sources and seed/clock
overrides. Runs without assertions print their execution outcomes. API clients
can read `cases[].playback.outcome` for execution and check status; the legacy
`status` field is also available.
Exit status `0` means a nonempty supported run without failed checks or baseline
regressions, `1` means invalid validation, failed/unsupported cases or regressions,
and `2` means an input or API error. A running Premium API listener is required;
the runner does not boot a server or cast skills in-game.

See [Editor API](Editor-API) for authentication and connection settings.

## Particle skill preview

In **Premium 1.1.6.0+**, open **Textures → Animation preview → Skill effects** to capture
a skill from the editor or workspace and replay its particles with a model or by themselves.
Scenario Lab reports containing particle events also offer this 3D preview. Colors, delays,
repeats and geometry/image targeters share the same timeline as model animation.

[Particle Skill Preview](Particle-Skill-Preview) covers sprite capture from the existing
Minecraft assets, image masks, coverage limits, GIF export and saved replay snapshots.
**Open skill simulation draft** carries captured inputs back here without running or casting.
