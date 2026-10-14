## Description

Sets a weather override for the evaluated player, or restores the world's weather. This changes
the player's view without changing world weather. Runs on Paper and Spigot.

## Attributes

| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| type | weather | `CLEAR`, `DOWNFALL` (or `RAIN`), `RESET` (or `DEFAULT`); supports placeholders. | CLEAR |

## Examples

```yaml
Skills:
- clientweather{type=DOWNFALL} @self
- delay 100
- clientweather{type=RESET} @self
```

Thunder is not a player-weather override type. Mythic's `ThunderLevel` supplies a separate sky
effect. See [clientweatheris](Skills-Conditions-clientweatheris) to query an override's type.

## Aliases

None.
