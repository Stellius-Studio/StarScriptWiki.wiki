## Description

Reads the evaluated player's displayed time or mode into a skill variable. Runs on Paper and
Spigot. Set/reset personal time with Mythic's `time{personal=true;mode=SET|ADD|RESET}` mechanic.

## Attributes

| Attribute | Description | Default |
|-----------|-------------|---------|
| field | `time` for displayed ticks, `offset` for the player's time offset, or `relative` for `true`/`false`. | time |
| var | Skill variable receiving the string result. | playertime |

## Examples

```yaml
Skills:
- getplayertime{field=offset;var=old-offset} @self
- getplayertime{field=relative;var=old-relative} @self
- |-
  message{m="Client time offset: <skill.var.old-offset>"} @self
```

Unknown fields fail without writing a result.

## Aliases

None.
