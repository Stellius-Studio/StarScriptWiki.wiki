## Description
Targets the item that triggered this script (the item just picked up, dropped, crafted, traded
for, and so on), so item-editing mechanics (`setitemname`, `setnbt`, `itemtooltip`, every
`set<Component>` mechanic) can edit it directly.

MythicMobs' own targeter API can only ever resolve to an entity or a location, never an item
directly, since there's no third targeter shape for that. `@triggereditem` works around this by
targeting the caster (so the skill line still resolves and casts normally), while item mechanics
independently read the real triggering item back out through their existing `slot=` config field.
In practice you never need to think about this: write `@triggereditem` and the item mechanic
just works, no `slot=` needed alongside it.

Only meaningful on a script bound to a trigger that actually has an item to hand over; see
[`event-item-object`](#which-triggers-set-event-item-object) below. On any other trigger it
behaves like targeting the caster with no triggering item available, and item mechanics fall back
to their normal `slot=hand` default.

The same targeting and `slot=` syntax works on Paper and Spigot. Spigot component mechanics
preserve the native item data and commit successful edits to the triggering stack or replace
the named item variable. A trigger still needs to expose an item object: furnace extraction
does not, and merchant event timing differs between platforms. See
[acquisition](Skills-Triggers-acquisition#paper-and-spigot) and
[Paper and Spigot](Paper-and-Spigot#items-conditions-and-saved-player-data).


## How every item mechanic's `slot=` field works
This is the single canonical explanation: every `set<Component>` mechanic, `setnbt`/`getnbt`/
`mergenbt`/`removenbt`, `itemtooltip`, `itemglint`, and `itemcolor` all share the exact same
`slot=` resolution, and all of them link back here instead of repeating it.

| `slot=` value | Resolves to |
|---------------|-------------|
| *(omitted)* | **Context-sensitive.** If the cast has a triggering item available (see below), uses it, same as `slot=trigger`. Otherwise falls back to `hand`. This is what makes `@triggereditem` need no companion `slot=` at all. |
| `hand` | The entity's main-hand item. Always means main-hand, even with a triggering item available, since an explicit value always overrides the automatic default. |
| `offhand` | The entity's off-hand item. |
| `head` / `chest` / `legs` / `feet` | The matching armor slot. |
| `trigger` | The triggering item, explicitly: same effect as omitting `slot=` when a triggering item is available, spelled out for clarity or to force it. |
| a number (e.g. `slot=9`) | On a **player**: Bukkit's own `PlayerInventory` index (`0`-`8` hotbar, `9`-`35` main storage, `36`-`39` boots→helmet, `40` offhand). On a **non-player entity** (a mob): `0`-`5` map onto hand/offhand/head/chest/legs/feet instead, since a mob has no numbered backpack, so anything outside `0`-`5` finds nothing. |

An unrecognized `slot=` value falls back to `hand`.


## Which triggers set `event-item-object`
A trigger has to explicitly hand over the item for `@triggereditem`/`slot=trigger`/the automatic
default to have anything to act on. Currently:

[`itemPickup`](Skills-Triggers-itemPickup), [`itemDrop`](Skills-Triggers-itemDrop),
[`craft`](Skills-Triggers-craft), [`enchantItem`](Skills-Triggers-enchantItem),
[`trade`](Skills-Triggers-trade), [`fish`](Skills-Triggers-fish) (`CAUGHT_FISH` state only),
[`bucketFill`](Skills-Triggers-bucketFill), and every branch of
[`acquisition`](Skills-Triggers-acquisition) except `furnaceExtract` (that one Bukkit event has
no `ItemStack` accessor at all to hand over).

On any other trigger, `@triggereditem` still targets the caster without error, but item
mechanics find nothing to act on via the automatic default and fall back to editing the caster's
main-hand item instead.


## Timing: why the item mutates before it "exists" in the inventory
Every trigger above fires *before* Bukkit finishes actually inserting the item into the player's
inventory. Item mechanics mutate the real `ItemStack` object in place at that point, and since
nothing re-clones or replaces it afterward, the edit is still there once Bukkit finishes putting
it away. This means the exact slot it lands in isn't knowable yet at the moment your `Skills:`
line runs.

If you need the real slot number, add `delay=1` (or more) on a second line reading it back.
StarScript automatically locates it one tick later and stores it for you:

```yaml
- getstorage{key=triggered-item-slot;var=landedSlot} @self delay=1 ~onAcquisition
```

`triggered-item-slot` is a normal per-player storage key (same system as
[`setstorage`](Skills-Mechanics-setstorage)/`getstorage`), and it's overwritten by the next
trigger-item mutation, so read it back promptly on the very next relevant line rather than
holding onto it indefinitely.


## Examples
```yaml
Skills:
- setitemname{name="<gold>Lucky Find!"} @triggereditem ~onPickup
- setnbt{key=source;value="pickup";type=string} @triggereditem ~onPickup
```

```yaml
# slot=trigger spelled out explicitly - identical effect to the two lines above, just more
# verbose (useful if a line ALSO needs a real entity targeter for something else on the same cast).
Skills:
- setitemname{name="<gold>Lucky Find!";slot=trigger} @self ~onPickup
```

```yaml
# explicit slot= always wins over the automatic default, even with @triggereditem present.
Skills:
- setitemname{name="<red>Always Hand";slot=hand} @triggereditem ~onPickup
```


## Aliases
None.


## See Also
- [`acquisition`](Skills-Triggers-acquisition): the trigger most commonly paired with `@triggereditem`.
- [`setstorage`/`getstorage`](Skills-Mechanics-setstorage): the persistence layer `triggered-item-slot` uses.
- [Targeters](Skills-Targeters): how built-in and custom targeters work together.
