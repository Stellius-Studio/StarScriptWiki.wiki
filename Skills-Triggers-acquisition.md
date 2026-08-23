## Description
Fires whenever a player gets a new item, covering every real acquisition path at once instead of
just one: world pickup (`EntityPickupItemEvent`), hopper pickup into a player inventory
(`InventoryPickupItemEvent`), crafting (`CraftItemEvent`), taking output from a furnace
(`FurnaceExtractEvent`), enchanting (`EnchantItemEvent`), villager/wandering-trader trades
(`PlayerTradeEvent`), trades with a standalone merchant GUI (`PlayerPurchaseEvent`), catching an
item while fishing (`PlayerFishEvent`, `CAUGHT_FISH` state only), filling a bucket
(`PlayerBucketFillEvent`), and a hopper/container moving an item into a player's inventory
(`InventoryMoveItemEvent`).

This fires *alongside* the existing single-purpose triggers ([`itemPickup`](Skills-Triggers-itemPickup),
[`craft`](Skills-Triggers-craft), [`enchantItem`](Skills-Triggers-enchantItem),
[`trade`](Skills-Triggers-trade), [`fish`](Skills-Triggers-fish),
[`bucketFill`](Skills-Triggers-bucketFill), [`furnaceExtract`](Skills-Triggers-furnaceExtract)) —
it doesn't replace them. Use `~onAcquisition` when you want one token that reacts to "the player
got something new" regardless of how; use the specific trigger when you only care about one path.

Every branch except `furnaceExtract` (see below) sets `event-item-object`, letting item mechanics
(`setitemname`, `setnbt`, ...) edit the acquired item directly via
[`@triggereditem`](Skills-Targeters-triggereditem) — no `slot=` needed.

`furnaceExtract` has no `ItemStack` accessor available at all on the underlying Bukkit event
(only a material type and amount) — that one branch sets `event-item`/`event-item-amount` only,
with no `event-item-object` and nothing for `@triggereditem` to act on.

Creative-mode "pick block/entity" (middle-click to grab an item into your hotbar) is
deliberately **not** covered — that event exposes no `ItemStack` at all (only a source/target
hotbar slot and the block/entity picked), so there's nothing usable to attach. Likewise
`InventoryClickEvent`/`InventoryDragEvent`/creative-inventory item spawning aren't covered —
those move items a player already owns around, they don't introduce a new item.


## Performance note
A player clearing a mob farm or walking through an item explosion can pick up dozens of items in
one second — if your `~onAcquisition` script does anything even a little heavy (particles,
sounds, database writes), set `Acquisition.Throttle.Enabled: true` in `config.yml` to coalesce a
burst into one delayed execution instead of running once per item. Off by default; see the
comments above that block in `config.yml` for the full explanation and the `CooldownTicks` option.

When throttling is on, the fired context is different: `event-item-count` (how many items were
collected) and `event-item-names` (comma-joined material names) instead of one item's worth of
variables, and `event-item-object` is the *last* item in the batch, not every item.


## Config
None — `~onAcquisition` has no filter config of its own; filter with `Conditions:`/inline
condition gating on the resulting item's variables instead.


## Skill Variables
| Variable            | Description                                                              |
|----------------------|----------------------------------------------------------------------------------|
| `event-item`          | The acquired item's material name. Set on every branch, including `furnaceExtract`. |
| `event-item-object`   | The actual `ItemStack` — lets item mechanics with `@triggereditem` edit it. Absent on the `furnaceExtract` branch (no `ItemStack` accessor exists on that Bukkit event). |
| `event-item-amount`   | Item amount — only set on the `furnaceExtract` branch.                          |
| `event-item-count`    | Only set when `Acquisition.Throttle.Enabled` is true — how many items were batched. |
| `event-item-names`    | Only set when throttling is on — comma-joined material names of everything batched. |


## Examples
```yaml
Skills:
- setitemname{name="<gold>Lucky Find!"} @triggereditem ~onAcquisition
- message{m="<green>You got a <white><skill.var.event-item></white>!"} @self ~onAcquisition
```

Read back the real inventory slot an acquired item landed in (see
[`@triggereditem`](Skills-Targeters-triggereditem) for why this needs a delay):
```yaml
Skills:
- setitemname{name="<gold>Lucky Find!"} @triggereditem ~onAcquisition
- getstorage{key=triggered-item-slot;var=landedSlot} @self delay=1 ~onAcquisition
- message{m="<green>Landed in slot <skill.var.landedSlot>"} @self delay=1 ~onAcquisition
```


## See Also
- [`itemPickup`](Skills-Triggers-itemPickup) — world-pickup-only equivalent, if you don't need every acquisition path.
- [`@triggereditem`](Skills-Targeters-triggereditem) — edit the item this trigger fired for.
- [Triggers](Skills-Triggers) — the full trigger catalog.
