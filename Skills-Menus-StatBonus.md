## Description

Add `StatBonus:` alongside `Menu:` to give a Functional GUI configurable item slots. Slots can store an item per player, mirror a vanilla equipment slot, or hold an Elytra for flight. The item itself supplies Mythic stat bonuses.

## Example

```yaml
Accessories:
  Menu:
    Display: "Accessories"
    Schema:
    - 'R H _ _ _ _ _ _ _'
    Icons:
      Ring:
        Mapping: R
        Material: GOLD_NUGGET
      Helmet:
        Mapping: H
        Material: IRON_HELMET
  StatBonus:
    Key: accessories
    Slots:
      ring:
        Slot: R
        Accepts: ['Crucible:RoyalRing']
        Unique: true
      helmet:
        Slot: H
        Type: HEAD
```

`openstarmenu{name=Accessories} @self` opens the viewer's slots. `owner=` accepts an online player name or UUID for inspection. Add `edit=true` to allow transfers in the other player's view. Inspection and editing use the configured permissions.

## Region settings

| Key | Description | Default |
| --- | --- | --- |
| Enabled | Enable this region. | `true` |
| Key | Stable storage key unique across loaded scripts. | Required |
| Slots | Map from stable slot IDs to slot definitions. Declare at least one slot or player button. | Empty |
| PlayerButtons | Maps player inventory indices 9–35 to decorative menu icons. | Empty |
| InspectDisplay | Title for another player's view. | Menu display |
| InspectPermission | Permission to view another player's slots. | `starscript.statbonus.inspect` |
| EditPermission | Additional permission to edit another player's slots. | `starscript.statbonus.edit` |
| DropOnDeath | Default death policy for stored slots. | `false` |
| ApplyStats | Default Mythic bonus policy for stored slots. | `true` |
| ShiftEquip | Default shift-click policy. | `true` |
| Elytra.FallDistance | Minimum fall distance for the stored Elytra flight behavior. | `4.0` |
| Elytra.SkipSlowFalling | Skip the fall-based behavior while Slow Falling is active. | `true` |

## Slot settings

| Key | Description | Default |
| --- | --- | --- |
| Slot | Symbol in the menu schema. | Empty |
| PlayerSlot | Optional reserved player inventory index from 9–35 for a stored slot. | Empty |
| PlayerIcon | Menu icon mapping used for the reserved player-inventory slot. | Same as `Slot` |
| Type | `ITEM`, `ELYTRA`, `HEAD`, `CHEST`, `LEGS`, `FEET`, `HAND`, or `OFF_HAND`. | `ITEM` |
| Accepts | Item matcher tokens. Supports [item rules](Skills-Menus-ItemRules) and `MythicType:TYPE` to match the Mythic type on the stack. | Any |
| Conditions | Mythic condition lines checked with the slot owner as caster. | Empty |
| Lore | Lore text requirements. | Empty |
| LoreMatch | `EQUALS`, `CONTAINS`, `STARTS_WITH`, or `ENDS_WITH`. | `EQUALS` |
| Unique | Prevent a duplicate across the player's stored StatBonus slots. Mythic items compare by provider identity. Vanilla items compare material and item metadata. | `false` |
| MaxAmount | Largest stack accepted, from 1 through 99, within the item's own stack limit. Armor mirrors and Elytra accept one. | `1` |
| DropOnDeath | Per-slot death override. | Region setting |
| ApplyStats | Per-slot Mythic stats override for stored items. | Region setting |
| ShiftEquip | Per-slot shift-click override. | Region setting |

Use `Slot`, `PlayerSlot`, or both for stored slots. Vanilla mirror slots use `Slot` and the player's real equipment. Keep `Key` and the slot IDs stable when moving icons. Use 1–64 letters, digits, underscores, or hyphens in keys and slot IDs. StarScript normalizes them to lowercase. Each slot needs a distinct menu mapping. Player slots and buttons also need distinct indices.

In `Conditions`, `$stat-bonus-item` is the candidate item and `<skill.var.stat-bonus-slot>` is its slot ID. The view title can use `<statbonus.owner>`; PlaceholderAPI values in that title are evaluated for the owner.

Plugins can listen for `MenuStatBonusAttemptEvent` to veto a transfer or `MenuStatBonusChangeEvent` to observe a committed change. Both expose the owner, actor, region key, slot ID, and previous and new item snapshots.

## Transfer controls

Left and right clicks exchange the cursor item with the slot. Shift-clicking a stored item moves it to the first free inventory slot. Shift-clicking a player item can place it in an empty eligible slot when `ShiftEquip` is enabled. Hotbar keys and the offhand swap key also exchange items with the slot. In an inspection view, the owner's slots can be edited only when the opener and permissions allow editing.

The displayed stack represents the stored item. [setslot](Skills-Mechanics-setslot) and [dropslot](Skills-Mechanics-dropslot) skip that display stack.
