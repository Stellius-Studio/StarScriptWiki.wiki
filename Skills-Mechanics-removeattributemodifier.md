## Description

Removes entity attribute modifiers whose namespaced key exactly matches `key`.
Other modifiers and base attribute values are preserved. Removing a key that is
absent succeeds without changing anything.

Targets must be living entities. Without a targeter, uses the caster. Works with
modern keyed attribute APIs on Paper and Spigot; unsupported APIs return
`INVALID_VERSION`. Runs synchronously and refuses direct off-main calls.

This operates on entity attributes. It does not edit modifiers on inventory items.

## Attributes

| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| key | | Exact namespaced modifier key; supports runtime placeholders. | Required |
| attribute | attr | Attribute registry key, or `*` to check all attributes. Supports runtime placeholders. | `*` |

Keys without a namespace use `minecraft`. Use the modifier's actual key; an old
UUID or display name is not a key. Unknown attribute names or invalid keys fail
before removing anything.

## Examples

```yaml
RemoveSpeedBuff:
  Skills:
  - removeattributemodifier{key=starscript:speed_buff;attribute=minecraft:movement_speed} @self
```

## Aliases

None.
