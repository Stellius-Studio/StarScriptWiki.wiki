## Description

True if the evaluated living entity currently has a value for the exact Bukkit
AI memory key. Boolean `false` and numeric zero are values and count as present.
Unknown keys, unsupported value types, and absent memories return false.

Supports the same location, UUID, boolean, integer, and long keys as
[entitymemory](Skills-Mechanics-entitymemory). Entity support varies, and
Minecraft AI can change or clear memories after the check.

Works on Paper and Spigot where the key is available. Unavailable APIs and
checks off the main thread return false; use a synchronous skill context.
Placeholder resolution also takes place only after the thread guard passes.
A mechanic line's `sync=true` alone is insufficient: its conditions may be
checked before that mechanic moves to the main thread.

## Attributes

| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| key | memory | Exact memory registry key; supports runtime placeholders. Omitted namespaces use `minecraft`. | Required |

## Examples

```yaml
HomeIsKnown:
  Conditions:
  - hasentitymemory{key=minecraft:home} true
  Skills:
  - entitymemory{key=minecraft:home;action=get;var=home} @self
```

`Conditions:` checks the caster; `TargetConditions:` checks each target entity.

## Aliases

None.
