## Description
Drops whole item stacks from selected slots of the **target entity's inventory** onto the
ground at that entity's feet, clearing those slots. Cast with no targeter to use the caster's
own inventory. Use an entity targeter such as `@self` or `@target`; location targeters are
not supported.

Choose the entity's main inventory, a player's ender chest, or their currently open top
inventory with `inv=`. For named script-persisted storage, see [dropstorage](Skills-Mechanics-dropstorage).


## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| `slots` | `slot`, `s` | Required slot selection: a single index, comma-separated list, or inclusive range, e.g. `0`, `0,4,9-17`, or `0-40`. Placeholders resolved. | (none; drops nothing) |
| `inv` | `inventory`, `i` | Inventory to use: `main`, `enderchest`, or `top` (see below). Case-insensitive; placeholders resolved. | `main` |
| `onDrop` | | Meta-skill to run once after dropping the selected stacks from each target inventory. The original caster casts it, with the successfully dropped item entities as its default targets. Placeholders resolved. | (none) |

### Inventories
| Inventory | Aliases | Description |
|-----------|---------|-------------|
| `main` | `player`, `inventory`, `bottom` | The target entity's own inventory. Supports players and other inventory-holding entities, such as chest minecarts, horses, and villagers. |
| `enderchest` | `ender`, `ec` | The target player's ender chest, slots `0-26`. |
| `top` | `open`, `container` | The target player's currently open top inventory, using that inventory's local slot indices. With no container open, this is the player's crafting inventory. |

For a player's `main` inventory:

| Slots | Contents |
|-------|----------|
| `0-8` | Hotbar |
| `9-35` | Backpack |
| `36` | Boots |
| `37` | Leggings |
| `38` | Chestplate |
| `39` | Helmet |
| `40` | Offhand |

Other inventory-holding entities use their own inventory's slot numbering.

Reversed ranges also work (`8-0` selects `0-8`). Overlapping ranges and repeated indices
drop each slot only once. Empty slots and out-of-bounds indices are skipped. An empty or
malformed selector drops nothing, even when part of the selector is valid. Unknown inventory
names and incompatible targets fail without dropping items.

### On-drop skill
The callback can be a normal MythicMobs meta-skill (including one in a MythicMobs pack)
or a StarScript skill. `dropslot` and `@droppeditems` are registered with MythicMobs directly;
neither requires a StarScript script wrapper. StarScript must be installed.

`onDrop=METASKILL` runs after the selected stacks have been dropped and their slots cleared.
It runs once per target inventory, with all successfully spawned item entities from that drop
as its entity targets. If nothing drops, the callback does not run. Normal meta-skill conditions
and cooldowns still apply.

The original skill caster, trigger, power, and variables are retained. Inside the callback:

- Entity mechanics with **no targeter** inherit the dropped items as their targets.
- `@self` targets the original caster.
- [`@droppeditems`](Skills-Targeters-droppeditems) (alias `@droppeditem`) explicitly targets the
  dropped item entities, even in a nested skill called with a different targeter.

The dropped-item context remains available through delays and nested meta-skills. Items that
have since been picked up, merged away, or removed are skipped by `@droppeditems`. A nested
`dropslot` callback receives its own dropped items without replacing the outer callback's set.


## Examples
```yaml
# Drop the player's entire inventory, including armor and offhand.
Skills:
- dropslot{slots=0-40;inv=main} @self
```

```yaml
# Drop selected slots from the player's ender chest.
Skills:
- dropslot{slots=0,4,9-17;inv=enderchest} @self
```

```yaml
# Drop only the target player's offhand stack.
Skills:
- dropslot{slots=40} @target
```

```yaml
# Drop the first nine slots of the player's currently open container.
Skills:
- dropslot{slots=0-8;inv=top} @self
```

```yaml
DropHotbar:
  Skills:
  - dropslot{slots=0-8;inv=main;onDrop=DecorateDrops} @self

DecorateDrops:
  Skills:
  # No targeter: apply to every dropped item.
  - setglowing{g=true}
  # Explicit targeter: also selects every item from this drop.
  - velocity{y=0.4} @droppeditems
  # The caster remains the player who cast DropHotbar.
  - message{m="Your hotbar items were dropped."} @self
```


## Aliases
`dropslots`


## See Also
- [droppeditems](Skills-Targeters-droppeditems): targets this callback's dropped item entities.
- [dropstorage](Skills-Mechanics-dropstorage): drops named script storage or an entity's own inventory.
- [openplayerinventory](Skills-Mechanics-openplayerinventory): view or edit another player's inventory.
- [openenderchest](Skills-Mechanics-openenderchest): view or edit another player's ender chest.

## Functional GUI stat slots

[StatBonus](Skills-Menus-StatBonus) slot previews are protected. Use the menu's transfer controls to remove the stored item.
