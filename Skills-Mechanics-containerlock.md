## Description
Sets, clears or reads a vanilla container lock on the block at a target location.
Use `key=` to require an item with a particular custom name, or `item=` to require
a particular item and its explicitly set components. The key is not consumed.

The block must support locks and its chunk must already be loaded. Examples include
chests, barrels, shulker boxes, furnaces, hoppers, dispensers and droppers.

## Attributes

| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| operation | action, mode | `set` / `lock`, `clear` / `remove` / `unlock`, or `get` / `read`. | `set` |
| key | name | Required custom item name. Use exactly one of `key` and `item` when setting a lock. | none |
| item | i, material, mat, m, type, t | Required item token: vanilla, `MythicItem:id`, `Crucible:id`, `Nexo:id`, or `ItemsAdder:namespace:id`. Custom items require their provider plugin. | none |
| var | variable | Skill variable receiving `true` when locked, otherwise `false`, after any successful operation. | `containerlocked` |

`operation`, `key` and `item` support placeholders resolved at cast time.

## Examples

```yaml
LockVault:
  Skills:
  - containerlock{key="Vault Key"} @Location{world=world;x=100;y=64;z=200}

LockWithCustomKey:
  Skills:
  - containerlock{item=Crucible:vault_key} @Location{world=world;x=100;y=64;z=200}

UnlockVault:
  Skills:
  - containerlock{operation=clear} @Location{world=world;x=100;y=64;z=200}

InspectVault:
  Skills:
  - containerlock{operation=get;var=locked} @Location{world=world;x=100;y=64;z=200}
  - consolemessage{message="Vault locked=<skill.var.locked>"}
```

## Notes

- This uses Minecraft's container lock rules. It does not protect the block from
  breaking, stop hopper transfers, or prevent other plugins from opening inventories.
- `key=` matches a custom name without restricting the key's material. `item=` also
  requires the resolved material and explicitly set item components; extra components
  on the held key are allowed by vanilla matching. Randomly generated custom items
  must produce matching required components to act as the same key.
- Locks apply to the targeted block state. Target both halves when configuring a
  double chest.
- Empty or unresolved keys fail without removing an existing lock. Use `operation=clear`
  to unlock deliberately.

## Aliases

- [x] setcontainerlock

## See Also

- [`containerlid`](Skills-Mechanics-containerlid)
- [`setblocknbt`](Skills-Mechanics-setblocknbt)
- [Paper lock API](https://jd.papermc.io/paper/1.21.11/org/bukkit/block/Lockable.html)
