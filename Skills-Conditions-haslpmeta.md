## Description
Checks the caster's LuckPerms meta value for `key=` (a value set via LuckPerms' meta nodes,
usually per-group — e.g. `rank-weight`, `discord-color`).

With no `value=`: true if the key has any value at all (presence check).
With `value=`: true only if the stored value equals it (case-sensitive).

False (not an error) if the caster isn't a real connected player, or isn't a LuckPerms-tracked
user.

### Requirements
Needs the [LuckPerms](https://luckperms.net/) plugin installed alongside StarScript (soft
dependency).


## Attributes
| Attribute | Aliases | Description                                                   | Default |
|-----------|---------|---------------------------------------------------------------------|---------|
| key       | k       | The LuckPerms meta key to check                                       | none (required) |
| value     | v       | If set, the meta value must equal this exactly (case-sensitive)       | (unset — presence-only check) |


## Examples
```yaml
# Presence check
Skills:
- message{m="<gray>You have a custom rank color set."} @trigger ?haslpmeta{key=discord-color}

# Value check
Skills:
- message{m="<gold>Elite tier confirmed!"} @trigger ?haslpmeta{key=tier;value=elite}
```


## Aliases
None.


## See Also
- [islpgroup](Skills-Conditions-islpgroup) — check group membership instead of an arbitrary meta value.
- [lpmeta.KEY](Skills-Placeholders) — read the actual meta value into text, rather than just checking it.
