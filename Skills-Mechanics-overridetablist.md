## Description
Temporarily replaces the caster's/target's tablist header or footer. It sits on top of whatever the
tablist is showing: a [tablist layout](Skills-Tablists), text from [settablistheader](Skills-Mechanics-settablistheader)
and [settablistfooter](Skills-Mechanics-settablistfooter), or nothing at all. The text underneath keeps
updating while it is covered and returns when the override ends.

Without `text`, the mechanic removes the override instead.


## Attributes
| Attribute | Aliases    | Description | Default |
|-----------|------------|-------------|---------|
| mode      | m          | `header`, `footer`, or `both`. Required with `text`. When removing, leaving it out clears both. | none |
| text      | string, s  | MiniMessage text to show. Placeholders resolve again on every update. | none (removes the override) |
| duration  | d, time, t | Ticks before the override ends. `0` keeps it until it is removed. | 0 |
| update    | u          | Ticks between text updates. | 20 |

`<caster.*>` and `<skill.var.*>` come from the skill that cast the mechanic, as they were at that moment.
`<target.*>` and PlaceholderAPI use the player viewing the tablist.

A new override replaces the earlier one in the same position. Overrides also end when the player
leaves, on [cleartablist](Skills-Mechanics-cleartablist), and when StarScript reloads. PacketEvents is not required.


## Examples
Show server performance in the footer for a minute, over any layout:
```yaml
PerformanceCheck:
  Skills:
  - overridetablist{mode=footer;text="<gray>TPS <white>%server_tps_1% / %server_tps_5% / %server_tps_15% <gray>Ping <white>%player_ping%ms";duration=1200} @self
```

Keep an event header until the event ends:
```yaml
EventStart:
  Skills:
  - overridetablist{mode=header;text="<gold><bold>Double XP"} @onlineplayers

EventEnd:
  Skills:
  - overridetablist{mode=header} @onlineplayers
```


## Aliases
modtablist
