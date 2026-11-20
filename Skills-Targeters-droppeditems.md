## Description
Targets the dropped **item entities** from the enclosing drop/death event or
[`dropslot`](Skills-Mechanics-dropslot) `onDrop=METASKILL` callback. If several stacks were
dropped, this selects all of their successfully spawned items.

The callback is cast by the original caster. `@self` still targets that caster; entity
mechanics without a targeter inherit the dropped items by default. Use `@droppeditems`
to explicitly select the drop's items, including inside nested skills called with other targets.

The context follows the callback through delays and nested meta-skills. The targeter skips
items that are no longer valid, such as items already picked up or merged away. Nested
`dropslot` callbacks get their own item sets; the outer callback retains its original set.

Outside a supported drop context or its nested skills, this targeter selects nothing.

### Inventory drops and death loot
| Context | Selected items | Timing |
|---------|----------------|--------|
| [`~onItemDrop`](Skills-Triggers-itemDrop) | The player's dropped item entity: hotbar Q/Ctrl-Q, dropping from inventory slots, dropping the cursor stack outside the window, and other player inventory actions that fire `PlayerDropItemEvent`. | Available during the drop event; use `delay=1` for effects that require the item to be in the world. |
| [`~onEntityDropItem`](Skills-Triggers-entityDropItem) | The item created by a non-player entity's `EntityDropItemEvent`, such as a villager throwing an item. | Same timing as player drops. |
| [`~onDeath`](Skills-Triggers-death), `~onKill`, `~onEntityKill`, [`~onEntityLootGenerate`](Skills-Triggers-entityLootGenerate) | Actual spawned items from the death event's loot list. | **Wait at least one tick**, because the death event runs before ground items spawn. |
| MythicMobs mob `~onDeath` | Real item entities spawned from its death-event loot list. | Call a meta-skill and put `delay 1` before the targeter. |

These events retain their normal caster and default targets; explicitly use `@droppeditems`
to affect their drops. Only `dropslot`'s `onDrop` callback changes default targets to the items.
Cancelled drops, cancelled deaths, kept items that never spawn, and removed item entities are
excluded. The context is specific to the event; it does not scan nearby items or select another
entity's loot. Client-only loot visuals and arbitrary plugin drops that bypass these events are
not included. A later inventory click, timer, or unrelated skill has no inherited drop context.

```yaml
# StarScript: all normal player inventory drop actions.
GlowInventoryDrops:
  Skills:
  - setglowing{g=true} @droppeditems ~onItemDrop{delay=1}

# StarScript: a player's death inventory.
GlowDeathInventory:
  Skills:
  - setglowing{g=true} @droppeditems ~onDeath{delay=1}

# StarScript: vanilla mob death loot, even when there is no player killer.
GlowMobLoot:
  Skills:
  - setglowing{g=true} @droppeditems ~onEntityLootGenerate{delay=1}
```

```yaml
# MythicMobs mob configuration.
LootZombie:
  Type: ZOMBIE
  Drops:
  - DIAMOND 1
  Skills:
  - skill{s=GlowDeathLoot} ~onDeath
```

```yaml
# MythicMobs Skills/ file. Delay before selecting the newly spawned items.
GlowDeathLoot:
  Skills:
  - delay 1
  - setglowing{g=true} @droppeditems
```

### MythicMobs compatibility
`@droppeditems` and `@droppeditem` register directly with MythicMobs while StarScript is
installed. They work in normal MythicMobs meta-skills under `plugins/MythicMobs/Skills/`
and in MythicMobs packs, as well as StarScript scripts. No StarScript script wrapper is required.

For example, put this in `plugins/MythicMobs/Skills/DropSkills.yml` and call `DropTargetHotbar`
with a player as the inherited target:

```yaml
DropTargetHotbar:
  Skills:
  - dropslot{slots=0-8;inv=main;onDrop=MythicDropEffects}

MythicDropEffects:
  Skills:
  - setglowing{g=true} @droppeditems
  - velocity{y=0.4}
```

Both effect lines act on the dropped items. The original MythicMobs caster remains the caster
of `MythicDropEffects`, even when another player's inventory supplied the items.


## Attributes
None.


## Examples
```yaml
DropAndGlow:
  Skills:
  - dropslot{slots=0-8;inv=main;onDrop=GlowDrops} @self

GlowDrops:
  Skills:
  - setglowing{g=true} @droppeditems
  - message{m="Your dropped items are glowing."} @self
```

```yaml
# A nested skill can select the dropped items even when called on the caster.
GlowDrops:
  Skills:
  - skill{s=LaunchDrops} @self

LaunchDrops:
  Skills:
  - velocity{y=0.4} @droppeditems
```


## Aliases
`droppeditem`


## See Also
- [dropslot](Skills-Mechanics-dropslot): drops inventory slots and invokes the callback.
- [`@lastSpawned`](Skills-Targeters-lastspawned) selects the latest entity spawned by the current cast.
- [Targeters](Skills-Targeters): built-in and custom targeters.
