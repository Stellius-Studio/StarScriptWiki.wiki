## Description
Makes an item look like it has a different client-side model, shown ONLY to a chosen audience,
via PacketEvents. Purely client-side: the real item on the server is never changed — the target's
inventory, `/data get entity`, other plugins, and item pickup all still see the genuine item. Only
the players in `audience=` have their client render something else.

Two independent things are being chosen here, easy to mix up:
- **The holder** — whose item is faked. Chosen by the skill line's own targeter (`@self`, `@trigger`,
  or any entity targeter) plus `slot=`.
- **The audience** — who sees the fake. Chosen by `audience=`, completely separate from the skill
  line's targeter.

`itemfakemodel{model=x;audience=nonself} @trigger` fakes the **trigger's** held item, shown to
**everyone in the world except the caster**.

The illusion persists — it survives durability ticks, re-tracking, hotbar scrolls, and (depending
on `track=`) equipment swaps — until it's explicitly ended with
[itemrestoremodel](Skills-Mechanics-itemrestoremodel) or [itemrestorematerial](Skills-Mechanics-itemrestorematerial),
a `duration=` expires it, or the item it's attached to changes (default `track=item`). It is NOT a
one-shot packet; nothing needs to repeat-cast it to keep it visible.

Creative-mode players are skipped from the audience by default — set `targetcreative=true` to
override, but be aware creative pick-block/interaction prediction reads the client's copy, so a
creative viewer can pick-block the *fake* item as if it were real.

Requires the PacketEvents plugin installed alongside StarScript (soft dependency) — see
[Requirements](Skills-Triggers-resourcePackResponse#requirements).


## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|--------------|---------|
| model | m | Model to show: a namespaced item-model key (e.g. `mynamespace:custom_sword`) or a legacy numeric custom-model-data id (e.g. `5`). Required. | none (required) |
| slot | s | Which equipment slot on the holder to fake: `hand`, `offhand`, `head`, `chest`, `legs`, `feet`, `body`, `saddle` | hand |
| audience | | Who sees the fake: `self`/`caster`, `target`/`trigger`, `world`, `nonself`/`nonselfworld`, `tracked`/`trackedplayers`, `nearby`/`nearbyplayers`, or `@SomeTargeter` (any native or custom targeter expression, without the `@`). Unset uses the skill line's own resolved targets. | unset (skill's own targets) |
| radius | r | Radius for `audience=nearby` | 32 |
| targetcreative | | If `false`, creative-mode players are always skipped from the audience even if otherwise matched | false |
| track | | How the fake decides it still applies: `item` (follows the same *kind* of item, ignoring durability — a different item of the same type does NOT inherit it), `exact` (like `item`, but bound to the exact physical stack via a PDC UUID stamped on the real item), `slot` (pinned to the slot itself — survives ANY equipment change, including an emptied slot) | item |
| base | | `track=slot` only: the material the pinned display renders as. Unset defaults to the material present at cast time. | unset |
| duration / ticks / dura | | Ticks until the fake auto-restores. `0` means persistent (until item change, explicit restore, or server stop). | 0 |


## Examples
```yaml
# Show everyone but the caster a disguised weapon; the caster still sees their real one.
DisguiseBlade:
  Skills:
  - itemfakemodel{model=stellius:cursed_blade;slot=hand;audience=nonselfworld} @self
```

```yaml
# Preview a cosmetic helmet to nearby players without granting it.
PreviewHelmet:
  Skills:
  - itemfakemodel{model=5;slot=head;audience=nearby;radius=16} @self
```

```yaml
# Exact-stack tracking so the fake stays on this one sword even among identical copies.
DisguiseThisSword:
  Skills:
  - itemfakemodel{model=stellius:gilded_blade;slot=hand;track=exact;audience=world} @self
```

```yaml
# Slot-pinned: the hand always renders as a torch, regardless of what's really held.
HandDisguise:
  Skills:
  - itemfakemodel{model=stellius:eternal_torch;slot=hand;track=slot;base=torch;audience=world} @self
```

```yaml
# Self-expiring after 5 seconds (100 ticks) — no explicit restore line needed.
FlashDisguise:
  Skills:
  - itemfakemodel{model=stellius:flash;slot=hand;duration=100;audience=world} @self
```


## See Also
- [itemfakematerial](Skills-Mechanics-itemfakematerial) — the material-spoofing sibling of this mechanic.
- [itemrestoremodel](Skills-Mechanics-itemrestoremodel) / [itemrestorematerial](Skills-Mechanics-itemrestorematerial) — ends the illusion.
- [setitemmodel](Skills-Mechanics-setitemmodel) — the real-mutation counterpart (changes the actual item for everyone, permanently).
- [setfakeblock](Skills-Mechanics-setfakeblock) — the block equivalent of a client-only illusion.
