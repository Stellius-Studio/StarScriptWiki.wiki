## Description

Changes the pending material of a natural water/lava stone or cobblestone
formation during [`~onBlockForm`](Skills-Triggers-blockForm). Available in
**StarScript Free and Premium starting with 1.1.3.6**. No optional addon or
Java reflection is required.

The mechanic edits the event's proposed block state before Minecraft applies
it. It does not place a block immediately, call `BlockState.update`, cancel
the event or undo a protection plugin's cancellation. A later listener can
still cancel the formation.

## Attributes

| Attribute | Aliases | Description | Default |
| --- | --- | --- | --- |
| `material` | type, m, mat, block, b, t | Replacement Bukkit material name. Supports MythicMobs placeholders. Must be a solid, non-gravity block. | empty; supply a valid material |

There are no mechanic-name aliases. This is a no-target mechanic; no targeter
is needed. It always uses the current formation event, rather than a targeted
location.

`IRON_ORE`, `COAL_ORE`, `GOLD_ORE` and `COBBLESTONE` are valid replacements.
Air, liquids, items, unknown material names and gravity blocks such as sand
or gravel are rejected. Material names resolve through Bukkit
`Material.matchMaterial`; custom item IDs and full BlockData strings are not
supported by this attribute.

## Event requirements

The call must run synchronously inside the active StarScript `onBlockForm`
binding, before that binding returns. The event must be an uncancelled,
ordinary `BlockFormEvent`, its current world block must be `WATER` or `LAVA`,
and its pending result must still be `STONE` or `COBBLESTONE`. Its chunk must
already be loaded.

Use `sync=true`, `ignorecancelled=true` and normally `priority=HIGHEST` on the
trigger. Block formation already runs inline by default; specifying
`sync=true` makes that requirement explicit. Leave `delay` at zero and omit
`cancel=true`. Trigger cancellation happens before the skill runs, so a
cancelled event cannot be modified by this mechanic. Use `HIGHEST` for this
mutation rather than the observation-only `MONITOR` priority.

A synchronous nested metaskill can apply the change while the binding is
still active. A delayed skill, `sync=false` binding, asynchronous task or
saved event reference used in a later cast cannot. Concrete hardening, ice,
entity-caused formation and block spreading do not satisfy this mechanic's
generator requirements.

The trigger has no player actor. Resolve an island from
`<skill.var.event-block-world>`, `<skill.var.event-block-x>` and
`<skill.var.event-block-z>`, then check its purchased generator tier and
protection rules in pack YAML. A player's UUID is not supplied as the owner
of a natural formation event.

## Examples

### Replace matching generator output

```yaml
IronGenerator:
  Skills:
  - setblockform{material=IRON_ORE} ~onBlockForm{block=WATER,LAVA;result=COBBLESTONE,STONE;priority=HIGHEST;sync=true;ignorecancelled=true}
```

This changes every eligible formation observed by that binding. Add your
world, island and progression checks before using it as a purchased island
upgrade.

### Weighted output in one world

```yaml
SkyblockGeneratorEvents:
  Skills:
  - skill{s=SkyblockGeneratorRoll} @origin ~onBlockForm{block=WATER,LAVA;result=COBBLESTONE,STONE;priority=HIGHEST;sync=true;ignorecancelled=true}

SkyblockGeneratorRoll:
  Conditions:
  - stringmatches{value=<skill.var.event-block-world>;pattern="^skyblock$"} true
  Skills:
  - randomskill{skills=SkyblockGeneratorCommon 90,SkyblockGeneratorOre 10} @origin

SkyblockGeneratorCommon:
  Skills:
  - setblockform{material=COBBLESTONE}

SkyblockGeneratorOre:
  Skills:
  - setblockform{material=IRON_ORE}
```

Replace `skyblock` with the loaded world's name. The two weights select
cobblestone 90% of the time and iron ore 10% of the time. Edit the materials,
weights and skill conditions in YAML. This example filters only the world;
an island pack should also resolve the affected island and gate the roll on
its own generator upgrade.

The `material` attribute can also read a value prepared earlier in the same
inline metaskill, for example
`setblockform{material=<skill.var.generator_material>}`. Resolve and validate
the tier's material before calling the mechanic.

## Results and event variables

| Skill result | Meaning |
| --- | --- |
| `SUCCESS` | The pending state's material was changed. A later event cancellation can still prevent the block from forming. |
| `CONDITION_FAILED` | The event is missing, expired, cancelled, not the exact supported event class, outside its inline scope, off the main thread, in an unloaded chunk, or no longer has the required liquid source and stone/cobblestone result. |
| `INVALID_CONFIG` | The replacement material is unknown or is not an allowed solid, non-gravity block. |

These are mechanic return results; the mechanic does not create result
variables. Event eligibility is checked before replacement validity.

The trigger provides `event-block-form-object` for the live event and
`event-new-state-object` for its mutable pending state. `event-new-block`,
`event-new-data` and scalar existing-block values are snapshots taken when
the trigger context was extracted; they do not refresh after the mechanic
runs. `event-block-object` is a live Bukkit block reference, while
`event-new-state-object` is the proposed state awaiting application. Once the
pending result becomes an ore, another `setblockform` call in that event
will fail its stone/cobblestone check.

## See Also

- [`~onBlockForm`](Skills-Triggers-blockForm): filters, timing and event variables.
- [`withinworldborder`](Skills-Conditions-withinworldborder): check proposed island bounds against the current world border.
- [`swapblock`](Skills-Mechanics-swapblock): change an existing world block's material.
- [Scripts](Skills-Scripts): shared trigger options and conditions.
