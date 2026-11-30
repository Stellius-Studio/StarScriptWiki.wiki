## Description
Functional menu regions can match item metadata and typed persistent data (PDC), keep an
ingredient instead of consuming it, and edit its data when used. Put these options inside
the item token, after the material or custom item ID. Quote the complete token in YAML.

```yaml
Input: 'DIAMOND_PICKAXE{meta.durability=0-10}'
Combine: 'IRON_INGOT{pdc.int.myserver:quality=2-5}'
Output: 'input{meta.durability=150-200}'
```

This recipe only matches a pickaxe with 0-10 **remaining** durability and an ingot with a
`myserver:quality` integer between 2 and 5. Its output copies the input pickaxe, retaining
its enchantments and custom data, and sets remaining durability to a random integer from
150 through 200. Recipes are checked in order, so list specific outcomes before broad ones.


## Item tokens
The existing item providers work with the same rules:

| Prefix | Example |
|--------|---------|
| Vanilla | `DIAMOND_PICKAXE`, `minecraft:diamond_pickaxe` |
| MythicMobs | `MythicItem:MinerPick` |
| MythicCrucible | `Crucible:MinerPick` |
| Nexo | `Nexo:miner_pick` |
| ItemsAdder | `ItemsAdder:tools:miner_pick` |

Custom items match their provider identity before metadata is checked. A missing provider
does not fall back to a vanilla material with a similar name. `*{...}` matches any item
that satisfies the rules. Provider prefixes are case-insensitive.


## Properties
| Property | Meaning |
|----------|---------|
| `meta.durability` | Remaining durability, including Mythic/Crucible and ItemsAdder custom durability. |
| `meta.damage` | Raw Bukkit damage already taken; distinct from custom remaining durability. |
| `meta.max-durability` | Maximum durability. |
| `meta.unbreakable` | Boolean unbreakable flag. Explicit recipe costs still apply to unbreakable items. |
| `meta.display-name` | Legacy display-name string. |
| `meta.custom-model-data` | Legacy integer custom model data. |
| `meta.item-model` | Item-model resource key. Aliases: `meta.item_model`, `meta.itemmodel`. Can be created with `SET` or cleared with `REM`/`RESET`. |
| `meta.<serialized-path>` | Another field from Bukkit `ItemMeta.serialize()`. Nested maps use dot-separated paths, for example `meta.repair-cost`. |
| `pdc.<type>.<namespace:key>` | A typed persistent-data value, for example `pdc.int.myserver:charges`. |
| `consume` | `true` consumes the recipe's normal quantity; `false` keeps the ingredient. Defaults to `true`. |
| `use.meta.<property>` / `use.pdc.<type>.<namespace:key>` | Edit applied to the ingredient when the operation succeeds, rather than a match condition. |

PDC types: `byte`, `short`, `int` (alias `integer`), `long`, `float`, `double`, `string`,
`boolean`, `bytes`, `ints`, and `longs`. Array values use YAML lists, such as `[1,2,3]`.
Plugin-specific PDC adapters must be addressed using their underlying supported type.

All match properties must pass. Values can be exact numbers, strings, booleans, or numeric
inclusive ranges (`0-10` or `0..10`). `exists` and `missing` check whether a property is present.
Quote a string value internally when it resembles a number, range, or boolean.

On an output, numeric ranges roll a value. On an ingredient, `use.` edits treat signed
numbers (`+5`, `-5`) as numeric adjustments and unsigned numbers as absolute assignments.
Legacy `+=N` / `-=N` adjustments remain supported. Use edits do not accept random ranges.

### Operations
`operation` applies to the token's metadata/PDC properties regardless of field order.
With an operation, bare metadata names such as `durability` are shorthand for `meta.durability`.
These operations run on successful ingredient use, independently of `consume`.

| Operation | Example fields | Effect |
|-----------|----------------|--------|
| `use` | `operation=use;durability=-5` | Subtract five remaining durability. `+5` adds five; `5` sets five. |
| `add` | `operation=add;durability=5` | Add a signed numeric amount to an existing numeric field. Negative amounts subtract. |
| `sub` | `operation=sub;durability=5` | Subtract a signed numeric amount from an existing numeric field. |
| `set` | `operation=set;pdc.int.myserver:charges=-5` | Assign an absolute value, including a negative value where supported. |
| `remove` | `operation=remove;pdc.int.myserver:charges=true` | Delete the PDC key. The value is ignored; `true` is a readable placeholder. |

```yaml
Combine: 'Nexo:repair_hammer{consume=false;operation=use;durability=-10}'
# Equivalent existing alias:
Combine: 'Nexo:repair_hammer{consume=false;use.meta.durability=-10}'
```

Prefix forms `use.meta.*`, `add.meta.*`, `set.meta.*`, and `remove.meta.*` (also `pdc.*`)
override the token-wide operation for that field. To combine matching and mutation, omit the
token-wide operation and use explicit prefixes, for example
`{meta.durability=10-250;consume=false;use.meta.durability=-10}`.

`remove` clears removable metadata fields such as display name, custom model data, or serialized
metadata fields, and deletes PDC keys regardless of their current stored type. An absent field
is a no-op. Removing `unbreakable` resets it to false; removing `max-durability` clears the custom
maximum. Computed remaining durability and raw damage cannot be removed: use `set` instead.
Unsupported removal paths reject the operation. All operations require an unstacked ingredient.

### Nested property operations
You can also group successful-use edits under `meta=` or `pdc=`. Separate property blocks
with dots, and give each property one operation:

```yaml
ReagentRule: 'Nexo:enchanting_focus{consume=false;meta=durability{add=-5}.maxdurability{sub=1}}'
Combine: 'Nexo:catalyst{consume=false;pdc=int.myserver:charges{sub=1}.string.myserver:temporary{remove=true}}'
```

`maxdurability` aliases `max-durability`. Blocks also support the complete
[item-data action syntax](Skills-Mechanics-itemdata), including multiplication, division,
absolute value, reset, symbolic aliases, and typed inputs. `remove` deletes the field; `sub` does
numeric subtraction. Blocks run in written order. The last two closing braces close the final
property block and the outer item rule. Duplicate edits to the same property are rejected.

The first example subtracts five remaining durability, then reduces the Bukkit maximum-damage
component by one. Changing that maximum retains the item's current raw damage, so it can also
reduce remaining durability. This component is separate from plugin-specific custom durability
counters. All edits still obey the existing field bounds and successful-use checks.

```yaml
# A reusable hammer loses ten durability per use.
Combine: 'Crucible:RepairHammer{consume=false;use.meta.durability=-10}'

# A reusable catalyst loses one PDC charge.
Combine: 'Nexo:catalyst{pdc.int.myserver:charges=1-100;consume=false;use.pdc.int.myserver:charges=-1}'
```

Items with `use.` edits must be unstacked (amount 1), so editing a catalyst does not also
change unused items in the same stack. Match-only rules and `consume=false` without edits
can use normal stacks. A durability cost cannot take an item below zero. An exhausted kept
item remains in its slot, but cannot pay another durability cost. Recipe costs are exact;
they do not roll Unbreaking or fire normal gameplay item-damage events.

Generic serialized metadata edits require an existing field. The named properties above and
PDC edits can create their supported fields. Keep namespaced custom-item identity data intact
unless changing that identity is intentional.


## Region support
| Region | Where to configure ingredient rules |
|--------|-------------------------------------|
| Anvil | Recipe `Input` and `Combine`. |
| Furnace | Recipe `Input` and `Fuel`; fuel edits occur when a fuel unit is ignited. |
| Brewing | Recipe `Input` (bottle), `Combine` (ingredient), and `Fuel`. The first matching bottle recipe supplies the batch's shared ingredient cost. |
| Workbench | Each of the nine recipe `Grid` tokens. |
| Stonecutter / Grindstone | Recipe `Input`; Grindstone also supports `Combine`. |
| Smithing / Loom / Cartography | Recipe `Input`, `Combine`, and `Addition` where the station has those slots. |
| Station | Each `Ingredients` token and recipe `Fuel`. Existing `Return: keep` also applies `use.` edits. |
| Enchanting | Group `ItemRule` and `ReagentRule`, using the same item-token syntax. |

Storage and decorative regions have no crafting consumption step. These rules apply to
scripted regions, not `vanilla=true` native windows or server-registered Bukkit recipes.

Brewing replaces bottles in place: when the bottle's rule has `consume=false`, the bottle is
retained and its `use.` edits are applied instead of replacing it with `Output`. Enchanting
always keeps its input item and applies `ItemRule` edits after successful enchanting. Its existing
`Charge: false` and creative-mode behavior still waive reagent costs.

When MythicEnchants is installed and its custom table is enabled, it still computes offers
from the original item and reagent, resolves its reagent pools and table power, and applies
the selected enchantments through its API. `ItemRule` and `ReagentRule` add StarScript-side
eligibility checks and successful-use edits; they do not replace MythicEnchants' selection
or application logic. Omitting both rules preserves the existing enchanting behavior.

```yaml
Enchanting:
  Groups:
  - Item: I
    Reagent: C
    Offers: [A, B, D]
    ReagentRule: 'Nexo:enchanting_focus{consume=false;use.meta.durability=-5}'
```

`Output: 'input{...}'` copies the primary input in Anvil, Furnace, Brewing, Stonecutter,
Grindstone, Smithing, Loom, and Cartography. Workbench and Station have multiple ingredient
inputs; use a concrete output token there. Anvil keeps one rolled preview until its inputs
change. Other regions resolve output values when producing the result.


## Anvil repair amounts
Use `Repair` instead of `Output` to repair the input **in place**. The `Result` slot acts
as a preview and repair button. Take the item from the input slot when finished.

```yaml
Anvil:
  Groups:
  - Input: I
    Combine: C
    Result: R
    Recipes:
    - Input: 'Crucible:MinerPick'
      Combine: 'ItemsAdder:materials:repair_ingot'
      Repair: 150-200
      Cost: 1
      ItemCost: 1
    - Input: 'Crucible:MinerPick'
      Combine: 'Nexo:repair_hammer{consume=false;use.meta.durability=-10}'
      Repair: 150-200
      Cost: 1
```

- `Repair` is a positive integer or inclusive ascending integer range. It **adds** remaining
  durability, capped at the target's maximum. This differs from `Output`'s absolute setter.
- The input must be a single damageable item. Full-durability items offer no repair and pay
  no reagent, durability, or XP cost.
- A normal click performs one step. Shift-click repeats at most 64 steps, stopping when full,
  out of reagents/XP, or no recipe matches. Each completed step rolls its own amount.
- The repair target is retained, preserving custom item identity and other data. `consume=false`
  on the reagent keeps it; `use.` edits can charge its durability or another value.
- `Time` defaults to `0` for repair recipes. With a positive `Time`, the first click starts
  the wait and a later click applies one completed repair. Changing inputs resets the wait.
- This explicitly configured repair mode does not import Crucible/Nexo/ItemsAdder anvil recipes.
  Their items can be used directly as targets and reagents.


## See Also
- [Artisan Workshop](Skills-Menus-ArtisanWorkshop): downloadable enchanting and anvil example, not bundled with the plugin.
- [Functional Archetypes](Skills-Menus-Archetypes): region layouts and recipe fields.
- [Menus](Skills-Menus): menu schema and icon mappings.

## Live conditions and completion callbacks

Item predicates work alongside a recipe's existing `Conditions` field, which is checked
live and again before completion. `OnPreview`, `OnSuccess` and `OnFailure` call named
metaskills with item snapshots and completion cost variables. Enchanting supports these
fields on the group and continues to use MythicEnchants' offer API.

See [Recipe Conditions and Callbacks](Skills-Menus-RecipeCallbacks) and the complete
[Stellius Forge example](Examples-StelliusForge).

## Matching a Mythic item type

In a [StatBonus](Skills-Menus-StatBonus) slot's `Accepts` list, use `MythicType:RING` to match the Mythic type stored on the stack. For a Crucible item, this type comes from `Options.SkillType`. Use `Crucible:RoyalRing` to require a specific item ID. Either form can include the metadata and PDC checks above.

Item rules match real stacks. A StatBonus slot shows a copy of the stored item. Move the item out of the slot before using it as an ingredient.
