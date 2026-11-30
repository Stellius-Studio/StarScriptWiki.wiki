## `Storage:`
A sibling of [`Menu:`](Skills-Menus)/`Skills:` declaring a persisted free-storage region: every
slot not already claimed by a functional archetype or by a decorative-only `Icons:` entry becomes
a real, player-fillable, persisted inventory slot.

```yaml
Storage:
  Key: my-chest
  Personal: true
```

| Field | Description | Default |
|-------|-------------|---------|
| `Key` | The persistence key (the database row id). Required; the section is ignored without one. | (required) |
| `Personal` | `true` scopes storage to each individual player; `false` is one shared chest every viewer sees the same contents of. | `false` |

`Menu: Storage:`/`Menu: Personal:` (fields directly on the `Menu:` section itself) are the older,
still-supported equivalent; `Storage:` (this sibling section) is preferred and takes priority
when both are present on the same script.

A shared chest (`Personal: false`) is open to one player at a time. Anyone else who tries to open
it while it is in use is told it is already being viewed and can open it once the first player
closes it. This also applies when two different scripts use the same `Key`.

Note: `Key:` (this section's persistence identity) is distinct from the optional `Id:` field
every functional section (including this one) can carry: `Id:` is an [Augments](#augments)
target identity, not a storage key. See below.


## Augments
Augments turn a slot (or group of slots) into a dynamic switch: inserting a specific item
activates a chosen functional archetype in that space, and removing it hands the slots back to
plain storage. Useful for a menu that starts as a blank multi-tool bench and becomes a furnace,
an anvil, or a brewing stand depending on what upgrade item a player slots in.

```yaml
Menu:
  Schema:
  - 'A . . . .'
  Icons:
    AugmentSlot: {Mapping: A, Material: BARRIER, Display: "<gray>Insert an upgrade"}

Augments:
  Slots:
  - Slot: A
    Accepts:
    - Item: FURNACE
      Activates: [furnace:0]
    - Item: BREWING_STAND
      Activates: [brewing:0]

Furnace:
  Id: furnace:0
  Storage: bench-furnace
  Groups:
  - {Input: FI, Fuel: FF, Output: FO}

Brewing:
  Id: brewing:0
  Storage: bench-brewing
  Groups:
  - {Ingredient: BI, Fuel: BF, Bottles: [B1, B2, B3]}
```

| Field | Description | Default |
|-------|-------------|---------|
| `Slots` | One or more augment slots. | (none) |

**Per-slot fields:** `Slot` (an `Icons:` `Mapping:` reference, required), `Accepts` (one or more
item→activation rules, required, at least one valid entry).

**Per-`Accepts:` entry:** `Item` (the item that triggers this rule, required; same rich item
token format `addvillagertrade`'s `item1=` etc. use, see its page), `Activates` (a list of
functional-section `Id:` values to switch on, required, at least one), `Conditions` (skill
condition lines, checked against the inserting player before the rule matches).

### `Id:`: naming an augment target
Every functional section (`Furnace:`, `Anvil:`, `Workbench:`, `Storage:`, `Stonecutter:`,
`Grindstone:`, `Brewing:`) accepts an optional `Id:` field, which is what an `Activates:` entry
above refers to. Without an explicit `Id:`, a section auto-assigns one by archetype+index (e.g.
the first `Furnace:` group is `furnace:0`), so give sections referenced by `Activates:` an explicit
`Id:` so the reference stays stable and readable regardless of section order.

A section named by an `Activates:` entry is **never built eagerly** when the menu opens: its
slots start out as plain storage (a small internal holding region) instead, and only become the
real functional region once its matching item is actually inserted.


## Activation & deactivation behavior
- **Only one match per slot at a time**: the first `Accepts:` entry whose `Item:` (and
  `Conditions:`, if any) matches what's currently in the slot wins; its `Activates:` list is what
  becomes active.
- **Removing the item deactivates** whatever it activated, unless doing so would discard
  progress. A target that's currently non-empty (has real items sitting in its slots) or mid-cook
  (a furnace/brewing group actively processing) **blocks the click that would remove the augment
  item outright**: the item never leaves the slot, so there's nothing to lose. This is the normal
  path in ordinary play.
- **A forced deactivation** (reached some other way, past that normal guard) still never silently
  deletes anything: it evacuates, trying another free slot in the same menu first, then the
  triggering player's own inventory, then dropping the item at their feet as a last resort.
- **Shared vs. personal**: a non-personal `Furnace:`/`Brewing:` target activated by one player is
  visible to every other viewer of that same (shared) menu; the augment slot's own state is
  shared the same way the archetype's contents already are. A `Workbench:`/`Anvil:`/
  `Stonecutter:`/`Grindstone:` target, or a *personal* `Furnace:`/`Brewing:` target, is always
  per-viewer instead.


## See Also
- [Menus](Skills-Menus): the `Menu:`/`Icons:` visual schema.
- [Functional Archetypes](Skills-Menus-Archetypes): the sections an `Activates:` entry can name.
- [`addvillagertrade`](Skills-Mechanics-addvillagertrade): the same rich item-token format `Accepts: Item:` uses.
