## Description

Builds a MythicEnchants enchanted book. By default it gives the book to the
caster, dropping overflow at the player's location. A living caster without a
player inventory drops the book at its location.

Set `give=false;var=book` to create only an item snapshot. This mode changes no
inventory or world items and can feed a native `itemtransaction`.

Requires MythicEnchants. Use an [optional feature branch](Skills-Features) to
omit the mechanic before parsing when its provider is absent. The integration
and snapshot support are available in both Free and Premium in builds that
include Script Features and the updated Mench helpers.

## Attributes

| Attribute | Description | Default |
| --- | --- | --- |
| `enchants` | Placeholder-aware semicolon-separated `id:level` entries. Namespaced IDs use their final colon before the level. | empty, required |
| `give` | Give/drop the book. Set false for a strict item snapshot without delivery. | `true` |
| `var` | Bare skill-variable name for an ItemStack clone and `<var>_success`. Required when `give=false`. | empty |

For multiple entries, quote the whole `enchants` value or encode separators as
`<&sc>` so Mythic does not treat them as separate mechanic attributes.

## Give a book

```yaml
OptionalBookReward:
  Features:
    mythicenchants:
      Requires: plugin:MythicEnchants
      Skills:
      - createmenchbook{enchants=minecraft:unbreaking:1<&sc>minecraft:mending:1}
```

The default delivery path preserves its previous permissive parsing. Invalid
entries may be skipped by the provider. If `var=` is supplied, success records
that the helper created/delivered a book; it does not guarantee that every item
fitted in inventory or that every permissively parsed entry was present.

## Buy a validated snapshot

```yaml
OptionalBookPurchase:
  Features:
    mythicenchants:
      Requires: plugin:MythicEnchants
      Skills:
      - createmenchbook{enchants=minecraft:unbreaking:1;give=false;var=book}
      - cancel ?!variableequals{var=skill.book_success;value=true}
      - itemtransaction{give=var:book;currency=example.enchant.tokens;amount=2;var=purchase} @self
```

Each attempt first removes a previous `book` destination and writes
`<skill.var.book_success>` as `false`. In snapshot mode, every nonempty entry
must parse and the generated book must contain every requested registry ID at
its exact positive level. A missing enchant, invalid key or nonpositive level
fails without leaving a reusable stale item. Success stores the clone and
sets the flag to `true`.

The snapshot does not clamp positive levels to the enchant's configured maximum.
Configure the intended levels yourself. The server registry must already
contain custom enchant IDs; a newly generated datapack can need a full server
restart before they become available.

`itemtransaction` then checks the actual item, inventory room and token balance
before delivering the snapshot and deducting its cost together. The book helper
itself never spends currency.

## Variables

Use `var=book`, read its flag as `<skill.var.book_success>`, and pass the item
snapshot as `var:book`. An optional `skill.` prefix on `var` is normalized.
The destination starts with a letter or underscore and may contain letters,
digits, underscores, dots or hyphens, up to 101 characters after normalization.

## Aliases

None.

With `give=false` and `var=...`, snapshot creation also supports startup/non-living casters. No inventory or world drop occurs. Default `give=true` still requires a living caster. This allows validated enchant-book snapshots to become native recipe results.
