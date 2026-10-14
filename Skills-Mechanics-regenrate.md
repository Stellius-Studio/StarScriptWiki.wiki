## Description

Sets the number of ticks between a player's vanilla food-based healing steps.
`saturated` applies with saturation and a food level of at least 20;
`unsaturated` applies without saturation and a food level of at least 18.
The setting does not control potion healing or peaceful-difficulty regeneration.

Requires the corresponding Paper regeneration API. An unavailable API returns
`INVALID_VERSION`. Targets must be players; without a targeter, uses the caster.
The mechanic runs synchronously and refuses direct off-main calls.

## Attributes

| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| mode | | `saturated` or `unsaturated`. | `saturated` |
| action | | `set` or `reset`. Reset restores the vanilla interval and ignores `ticks`. | `set` |
| ticks | t | Positive whole-number interval; supports runtime placeholders. | Required for set |

Reset uses 10 ticks for saturated healing and 80 ticks for unsaturated healing.
Invalid values fail before changing the player. These settings are not persisted
by StarScript; reapply them when needed after reconnecting or restarting.

## Examples

```yaml
SlowerFoodHealing:
  Skills:
  - regenrate{mode=unsaturated;ticks=120} @self
```

```yaml
RestoreFoodHealing:
  Skills:
  - regenrate{mode=unsaturated;action=reset} @self
```

## Aliases

None.
