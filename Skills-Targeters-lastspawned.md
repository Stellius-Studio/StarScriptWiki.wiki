## Description

Selects the most recently spawned entity from the current skill execution. Spawn history follows
the cast into nested meta-skills and across delays. A separate cast starts with an empty history,
even when it uses the same caster.

Tracked spawns include MythicMobs `dropitem`, `summon`, and `summoni`, including summoned
displays and configured Mythic mobs. StarScript also tracks entities produced by
[`dropslot`](Skills-Mechanics-dropslot), [`spawnentitysnapshot`](Skills-Mechanics-spawnentitysnapshot),
[`spawnfirework`](Skills-Mechanics-spawnfirework), and the zombie created by
[`convertvillager`](Skills-Mechanics-convertvillager).

A cancelled spawn leaves the previous selection in place. If the latest matching entity was
picked up, merged away, or otherwise removed, the targeter selects nothing.

## Attributes

| Attribute | Description | Default |
|-----------|-------------|---------|
| type | A Bukkit entity type such as `ITEM` or `TEXT_DISPLAY`. Namespaced IDs such as `minecraft:item` also work. | Any entity type |

`@lastSpawned{type=ITEM}` selects the latest dropped item even when a display or mob spawned
after it. `ITEM` matches any dropped item entity, including diamonds and gold ingots.

## Examples

Launch a diamond and give each dropped item its own particle trail.

```yaml
DroppedItemTrails:
  Skills:
  - dropitem{i=DIAMOND} @origin
  - velocity{m=ADD;x=0;y=1;z=0} @lastSpawned
  - skill{s=DiamondDropTrail} @lastSpawned
  - dropitem{i=GOLD_INGOT} @origin
  - skill{s=GoldDropTrail} @lastSpawned{type=ITEM}

DiamondDropTrail:
  Skills:
  - particle{t=SOUL_FIRE_FLAME;a=1;s=0;repeat=10;repeati=4}

GoldDropTrail:
  Skills:
  - particle{t=FLAME;a=1;s=0;repeat=10;repeati=4}
```

A repeating mechanic with an explicit `@lastSpawned` re-evaluates it on every run. In this
example, each `skill` line selects its item once and the repeating particle mechanic inherits
that target, so the diamond trail stays on the diamond after the gold ingot spawns.

## MythicMobs compatibility

`@lastSpawned` is available in StarScript Free and Premium. It works in StarScript scripts
and in native MythicMobs skills and packs. On MythicMobs 5.13.0, run `/mm reload` once after
server startup to enable tracking in native MythicMobs skills loaded during startup.

## See Also

- [`@droppeditems`](Skills-Targeters-droppeditems) selects the item entities associated with a drop event or `dropslot` callback.
- [Targeters](Skills-Targeters) lists the built-in targeters.
