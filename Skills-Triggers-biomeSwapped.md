## Description
Fires whenever [changebiome](Skills-Mechanics-changebiome) actually mutates real world biome
data, covering both the initial apply AND a temporary change's later rollback. Not
[setplayerbiome](Skills-Mechanics-setplayerbiome)'s client-only illusion, which never fires this
(no real world data changes for that one).

Not a Bukkit event; driven directly by `BiomeChangeService` whenever it applies or rolls back a
change.


## Config
| Attribute | Description                                                                  | Default |
|-----------|-------------------------------------------------------------------------------------|---------|
| from      | Only fire when the previous biome matches (e.g. `plains`). On the initial apply this is always `(varied)` since the affected area's original biome can differ column to column, so filtering on `from=` only ever matches a rollback's real single restored-to biome. | (any) |
| to        | Only fire when the new biome matches. On a rollback this is always `(restored)`. | (any) |


## Skill Variables
| Variable | Description |
|----------|-------------|
| event-from | The previous biome's key, or `(varied)` on an initial apply |
| event-to | The new biome's key, or `(restored)` on a rollback |
| event-permanent | `true`/`false`: whether this was a permanent changebiome application (always `false` for a rollback fire, since only temporary changes ever roll back) |


## Examples
```yaml
AnnounceBiomeChange:
  Skills:
  - broadcast{m="<gold>The land shifts..."} @trigger ~onBiomeSwapped
```

```yaml
LogRollbacks:
  Skills:
  - consolemessage{m="Biome change rolled back: <skill.var.event-to> restored"} @trigger ~onBiomeSwapped{to=(restored)}
```


## See Also
- [changebiome](Skills-Mechanics-changebiome): the mechanic that fires this.
