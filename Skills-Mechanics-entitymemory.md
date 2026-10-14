## Description

Reads, sets, or clears a living entity's exact Bukkit AI memory key. The key's
declared value type determines how `value` is interpreted. Only keys exposed by
the server's `MemoryKey` API are accepted; arbitrary brain/NBT paths are not.

Supports location, UUID, boolean, integer, and long memories. Entity support
varies: a villager home memory is not a general property every mob has. An absent
memory returns `CONDITION_FAILED` on read and preserves the output variable.
Set verifies the resulting value and returns `CONDITION_FAILED` if the server
silently ignores it. Clear is idempotent when the memory is already absent.
Minecraft AI can subsequently change or clear memories as it runs.

Works through the shared Paper/Spigot memory API. Unsupported APIs return
`INVALID_VERSION`. Targets must be living entities; without a targeter, uses the
caster. Runs synchronously and refuses direct off-main calls.

## Attributes

| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| key | memory | Exact memory registry key; supports runtime placeholders. An omitted namespace uses `minecraft`. | Required |
| action | | `get`, `set`, or `clear`. | `get` |
| value | | New value, interpreted using the memory's declared type. Supports runtime placeholders and exact typed variable references. | Required for set |
| var | variable | Destination skill variable for get; preserves the memory's value type. | Required for get |

Boolean values must be `true` or `false`. Integer/long values must be whole
numbers within that type's range. UUID values use canonical `8-4-4-4-12` spelling.
Location text uses `x,y,z` in the target's world, or `x,y,z,world` in another loaded
world. Vanilla location memories store block coordinates and discard rotation;
fractional coordinates are floored. No chunk is loaded for a memory location.

Exact `$variable` or `<skill.var.variable>` references retain existing typed
values, including locations and UUIDs. Reading locations produces independent
copies. Missing values, wrong types, unknown keys, and invalid variable names
fail without replacing the destination variable.

## Examples

```yaml
MoveVillagerHome:
  Skills:
  - entitymemory{key=minecraft:home;action=set;value=100,64,100} @self
```

```yaml
ReadHome:
  Skills:
  - entitymemory{key=minecraft:home;action=get;var=home} @self
```

```yaml
RestoreSavedHome:
  Skills:
  - entitymemory{key=minecraft:home;action=set;value=$home} @self
```

```yaml
ForgetHome:
  Skills:
  - entitymemory{key=minecraft:home;action=clear} @self
```

## Aliases

None.

## See Also

- [hasentitymemory](Skills-Conditions-hasentitymemory)
