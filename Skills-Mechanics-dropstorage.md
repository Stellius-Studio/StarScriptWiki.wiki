## Description
Empties a stored inventory and scatters its contents on the ground **at wherever the skill's
targeter points**: a `@location`-family targeter (`@SelfLocation`, `@TargetLocation`, …) drops
there; an entity targeter drops at that entity's feet.

Two sources, chosen by whether `name=` is given:

- **`name=<storageId>`**, a **script-persisted inventory**: every region row saved under that
  `Storage:` / `Furnace: Storage:` / `Brewing: Storage:` / `Station: Storage:` key (see
  [Augments & Storage](Skills-Menus-Augments)), across however many regions share it. Read the
  rows, drop the items, then delete the whole storage id (`clear=false` to leave it intact and
  drop copies instead). If any player currently has that exact storage open, it's force-closed
  first so its live contents are flushed before the read.
- **no `name=`**, the **target entity's own live inventory**, for entities that carry one: a
  horse / donkey / mule / llama's saddle + chest, a chest boat / chest minecart, a villager, a
  player. Its contents are dropped and (unless `clear=false`) the inventory cleared.

Nothing is ever destroyed: every item is dropped as a real ground item.


## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| `name`    | `storage`, `id` | The storage id to spill (a `Storage:`/`Furnace: Storage:`/… key). Placeholders resolved. Omit to spill the **target entity's** own inventory instead. | (none) |
| `scope`   |         | `player` (keyed to the caster's UUID, matches a `Personal: true` storage) or `global`/`shared` (the shared row, matches `Personal: false`). Only used with `name=`. | `player` |
| `region`  | `regionid` | Restrict to one region id (e.g. `storage:0`, `furnace:0`). Default: every region under the storage id. | (all) |
| `slot`    | `slots` | Restrict to specific slot(s): a single number, a comma list, or `a-b` ranges, e.g. `slots=0,4,9-17`. For an **entity target** the named tokens `saddle` (slot 0), `armor`/`decor` (slot 1), and `cargo`/`chest` (everything from slot 2 on, a horse/donkey/mule/llama's actual bag) also work, e.g. `slots=cargo`. With `clear=true` only the selected slots are emptied. Default: every slot. | (all) |
| `clear`   | `consume`, `delete` | `true` empties the storage after dropping; `false` drops copies and leaves it untouched. | `true` |
| `velocity`| `spread` | Random spread `0.0`–`1.0` applied to the dropped items so they don't stack in one spot. | `0.2` |
| `onitem`  | `ondrop`, `skill`, `s`, `foreach` | A meta-skill name, **or** an inline `;`-separated line list, run once per dropped item **with that item's dropped `Item` entity as caster + target**, so `@self` in those lines is the item. Two skill variables are bound: `<skill.var.dropped-slot>` (the slot it came from) and `<skill.var.dropped-amount>` (stack size). | (none) |


## Examples
```yaml
# Spill a player's saddle-bag storage on the ground where they died.
DeathSaddleBag:
  Skills:
  - dropstorage{name=saddle-<caster.uuid>;scope=global} @SelfLocation ~onDeath
```

```yaml
# A /dropbank command that scatters a shared guild-vault's contents at the caster's feet
# without emptying it (a "show everyone what's in the vault" gag).
PeekGuildVault:
  Commands:
  - name: dropbank
    permission: myserver.admin
  Skills:
  - dropstorage{name=guild-vault;scope=global;clear=false;velocity=0.4} @self
```

```yaml
# Punch a chest-horse / llama with an empty hand to dump JUST its cargo (keep the saddle & armour).
RaidTheMule:
  Skills:
  - 'dropstorage{slots=cargo} @target ~onAttack'
```

```yaml
# Drop just the first row (slots 0-8) of a personal vault, leaving the rest.
DropTopRow:
  Skills:
  - dropstorage{name=vault;region=storage:0;slots=0-8} @self
```

```yaml
# Per-item hook. The tidy way: point onitem= at a named meta-skill, so there's no quoting to get wrong,
# and @self inside it is the dropped Item entity.
FancySpill:
  Skills:
  - dropstorage{name=loot-<caster.uuid>;scope=global;onitem=OnLootDrop} @SelfLocation
OnLootDrop:
  Skills:
  - setglowing{g=true} @self
  - velocity{y=0.6} @self
  - effect:particles{p=crit;amount=15} @self
  - 'message{m="<gold>Dropped from slot <skill.var.dropped-slot> x<skill.var.dropped-amount>"} @world'
```

An inline list also works: `onitem=[- line ; - line]`, `;`-separated. Braces, `=`, `"` and `-`
are all fine unquoted here; only a few characters actually upset the YAML parser inside the value,
so there are two ways to handle those:

```yaml
# a) wrap the whole Skills: line in 'single quotes'
QuickSpill:
  Skills:
  - 'dropstorage{name=loot-<caster.uuid>;scope=global;onitem=[- setglowing{g=true} @self ; - message{m="From slot <skill.var.dropped-slot>"} @world]} @SelfLocation'
```

```yaml
# b) leave it unquoted and escape ONLY the characters that would otherwise break parsing:
#      <&co> for a literal ": " (colon-space; YAML reads it as a map key)
#      <&sc> for a literal ";"  (that's the list separator between entries)
#      <&cm> / <&rb> for a literal "," or "]"  (both would close the inline [ ] list early)
#    Everything else, including { } = " - < > and the rest, is fine as-is.
BossVaultBurst:
  Skills:
  - dropstorage{name=boss-vault;scope=global;onitem=[- setglowing{g=true} @self ; - message{m="Loot<&co> slot <skill.var.dropped-slot>"} @world]} @SelfLocation
```


## Aliases
`spillstorage`, `dumpstorage`


## See Also
- [setstorage](Skills-Mechanics-setstorage) / [getstorage](Skills-Mechanics-getstorage): the string key-value store (unrelated; those don't hold items).
- [Augments & Storage](Skills-Menus-Augments): how `Storage:` regions persist, and their ids.
- [openstorage](Skills-Mechanics-openstarmenu): opens a `Storage:` region as a GUI.
