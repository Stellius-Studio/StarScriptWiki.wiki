## Description

Checks the evaluated player's weather override. `DEFAULT` means no override is set and normal
world weather applies; it does not mean the world is clear. `CLEAR` and `DOWNFALL` identify explicit
overrides. `Conditions:` checks the caster; `TargetConditions:` checks target players.

## Attributes

| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| type | weather | `CLEAR`, `DOWNFALL`, or `DEFAULT`, case-insensitive; supports placeholders. | DEFAULT |

## Examples

```yaml
Conditions:
- clientweatheris{type=DOWNFALL} true
```

[hasclientweather](Skills-Conditions-hasclientweather) checks only whether any override exists;
[clientweather](Skills-Mechanics-clientweather) creates or resets it.

## Aliases

None.
