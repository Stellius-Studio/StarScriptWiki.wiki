## Description

Targets entities stored in a skill variable. Accepts an entity/player, UUID, UUID string,
or list of these. Omits offline players without a live entity and removes duplicates.
Maps are not traversed. Available in StarScript and MythicMobs/Crucible skill lines.

## Attributes

| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| var | variable | Skill variable containing the target value. | `value` |

Mythic's normal target filters apply. Add `targetself=true` when the caster should also
be included if present in the variable.

## Example

```yaml
Skills:
- 'message{m="You were selected."} @Value{var=arg-recipient;targetself=true}'
```

This resolves a typed command's `recipient` player argument. Use `param-recipient` for
a function parameter, or a result variable such as `winner` for a returned player value.

## See Also

- [Custom Commands](Skills-CustomCommands)
- [Skills That Give Back a Result](Skills-Functions)
- [Lists and named values](Skills-Mechanics-collection)
