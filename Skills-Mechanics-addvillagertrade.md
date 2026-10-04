## Description
Adds a new trade to a villager's offer list. Takes one or two ingredient items and a result item;
every item slot (`item1=`, `item2=`, `result=`) resolves through the SAME rich item system, so
a trade's ingredients or result can be vanilla materials, [Nexo](https://nexomc.com)/
[Crucible](https://github.com/Mythic-Server/MythicCrucible)/
[ItemsAdder](https://www.spigotmc.org/resources/itemsadder.73355/) custom items, vanilla-enchanted
items, or MythicEnchants-enchanted equipment/books, not just a plain material name.

### Item token format
Each item slot has up to four related fields: `item1=`/`item1enchants=`/`item1nbt=`/
`item1attribute=` (and the same pattern for `item2`/`result`, with `result` also accepting the
unprefixed `enchants=`/`nbt=`/`attribute=` as shorthand). Only the base item is required; the
other three layer additional data on top, applied in this order:

1. **Base item** (`item1=`/`item2=`/`result=`): a vanilla material name (`DIAMOND_SWORD`), or a
   prefixed custom-item id: `Nexo:id`, `Crucible:id`, `ItemsAdder:id`, `MythicItem:id`.
2. **Enchants** (`...enchants=`): a `|`-separated list of `namespace:id:level` triples, e.g.
   `minecraft:sharpness:5|mythicenchants:flame_wreath:1`. `minecraft:`-namespaced entries apply
   as plain vanilla enchants; any other namespace routes through MythicEnchants (skipped, not a
   hard failure, if MythicEnchants isn't installed; other entries in the same list still apply).
3. **NBT** (`...nbt=`): a raw SNBT compound string merged onto the item, e.g.
   `{CustomModelData:5,display:{Name:'"My Sword"'}}`.
4. **Attributes** (`...attribute=`): a `|`-separated list of `attribute:slot:operation:amount`
   quadruples, e.g. `generic_attack_damage:mainhand:add_number:5`. `slot` is an
   [equipment slot group](https://jd.papermc.io/paper/1.21.4/org/bukkit/inventory/EquipmentSlotGroup.html)
   name (`mainhand`, `offhand`, `hand`, `feet`, `legs`, `chest`, `head`, `armor`, `body`, `any`).
   `operation` is `add`/`add_number`, `add_scalar`/`multiply_base`, or `multiply`/
   `multiply_scalar_1`/`multiply_total`.

An unresolvable `item1=`/`result=` fails the whole mechanic (`INVALID_CONFIG`); a malformed
individual `enchants=`/`attribute=` entry is skipped rather than failing the whole trade, so one
typo doesn't blank out an otherwise-valid item.

### `tradeslot=`
A villager caps at 10 trades (5 profession levels × 2 each at vanilla max). `tradeslot=` (1-10)
addresses a specific offer slot, stable across add/remove, NOT the raw list position, which
would shift unpredictably. Omit it to auto-assign the next free slot; give it explicitly to
insert or replace at that exact slot (replacing whatever trade, if any, was already there).
`getvillagertrades` reports trades by this same slot numbering.

### Custom usage limits
`playerlimit=`/`totallimit=` set an OPTIONAL usage cap, entirely independent of (and in addition
to) vanilla's own `maxuses=` restock bookkeeping:

- `playerlimit=N`: each individual player can use this trade at most N times, ever.
- `totallimit=N`: the trade can be used at most N times total, across every player, ever.
- Both are **permanent**: they never reset on restock, villager death/despawn, or server
  restart (unlike `maxuses=`, which vanilla restocks on its own schedule). Persisted per
  `config.yml`'s `VillagerTradeLimits.Storage` setting.
- Neither field is required. **A trade with neither set is completely untouched by this system:
  it restocks and behaves exactly like a plain vanilla trade.** The limit-checking listener is a
  true no-op for any trade that never opted in.
- Setting either field engages both independently: whichever cap is hit first blocks the trade
  (the click is cancelled, the player is told they've hit the limit), while vanilla's own
  `maxuses=`/restock cycle for that same trade keeps running normally alongside it.


## Paper and Spigot

On Spigot, a trade with `playerlimit=` or `totallimit=` must be bought with a normal left/right
result click. Shift-click and other click modes are rejected with an explanatory message.
StarScript reserves the purchase until the native recipe-use counter confirms ingredient
consumption on the next tick. Failed or cancelled clicks release the reservation without
spending a limit. Moving, dropping or returning the result immediately does not bypass the count.

Trades without these custom limits retain vanilla click handling. Paper enforces limits through
its native per-trade event and does not need the Spigot click-mode restriction.
[`~onTrade`](Skills-Triggers-trade) and merchant [`~onAcquisition`](Skills-Triggers-acquisition)
on Spigot are click-attempt notifications; use the built-in limit fields rather than counting
those callbacks yourself. See [Paper and Spigot](Paper-and-Spigot#smithing-menus-and-villager-trades).

## Attributes
| Attribute | Aliases | Description                                    | Default |
|-----------|---------|---------------------------------------------------|---------|
| item1     |         | First ingredient's base item. Required.             | none (required) |
| item1enchants |     | First ingredient's enchants (see above).            | (none) |
| item1nbt  |         | First ingredient's raw NBT (see above).             | (none) |
| item1attribute |    | First ingredient's attribute modifiers (see above). | (none) |
| item1amount |       | First ingredient's stack size.                      | `1` |
| item2     |         | Second ingredient's base item. Optional, omit for a one-ingredient trade. | (none) |
| item2enchants / item2nbt / item2attribute / item2amount | | Same shape as `item1`'s equivalents. | (none) / (none) / (none) / `1` |
| result    |         | The result item. Required.                          | none (required) |
| resultenchants | enchants | Result's enchants (see above).                 | (none) |
| resultnbt | nbt      | Result's raw NBT (see above).                       | (none) |
| resultattribute | attribute | Result's attribute modifiers (see above).      | (none) |
| resultamount |      | Result stack size.                                  | `1` |
| tradeslot |         | 1-10, addresses a specific offer slot. Omit to auto-assign the next free slot. | (auto) |
| maxuses   |         | Vanilla restock cap: how many times before the trade needs to restock. | `12` |
| experience | xp     | Villager experience awarded per use.                | `1` |
| rewardexperience |  | Whether using this trade grants the villager XP at all. | `true` |
| pricemultiplier |   | Vanilla's demand-based price scaling multiplier.    | `0` |
| playerlimit |       | Custom permanent per-player use cap. `0`/unset = no cap. | (none) |
| totallimit |        | Custom permanent total use cap. `0`/unset = no cap. | (none) |


## Examples
```yaml
# Plain vanilla-equivalent trade - no custom limit, restocks normally.
SellDiamonds:
  Skills:
  - addvillagertrade{item1=EMERALD;item1amount=5;result=DIAMOND;resultamount=1;maxuses=12} @trigger
```

```yaml
# Enchanted book trade with a permanent per-player cap - each player can only buy this ONCE, ever.
SellRareEnchant:
  Skills:
  - addvillagertrade{item1=EMERALD;item1amount=32;result=BOOK;resultenchants=minecraft:mending:1;tradeslot=3;playerlimit=1} @trigger
```

```yaml
# Custom weapon result with a MythicEnchants enchant and a bonus attribute, capped server-wide at 5 uses total.
SellLegendarySword:
  Skills:
  - addvillagertrade{item1=DIAMOND;item1amount=10;item2=EMERALD_BLOCK;item2amount=3;result=NETHERITE_SWORD;resultenchants=minecraft:sharpness:5|mythicenchants:flame_wreath:2;resultattribute=generic_attack_damage:mainhand:add_number:3;tradeslot=1;totallimit=5} @trigger
```


## See Also
- [removevillagertrade](Skills-Mechanics-removevillagertrade): removes/locks a trade by `tradeslot=`.
- [getvillagertrades](Skills-Mechanics-getvillagertrades): inspect current trades and their slots.
- [clearvillagertrades](Skills-Mechanics-clearvillagertrades): removes every trade.
