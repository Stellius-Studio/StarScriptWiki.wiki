## Description

Checks if an unexpired flag or a value under its map path exists. The implicit actor for this skill condition is the caster. Use `owner=` to check a particular player explicitly.

Uses `scope`, `key` / `k`, `keyparts`, `keyprefix`, `foldkey`, `group`, `npc`, `owner`, `path` / `pathsegments`, `pathseparator`, and `foldpath` from [scriptflag](Skills-Mechanics-scriptflag). `fresh=true` requests a fresh read. `nonempty=true` requires a list or map with at least one entry. Both default to `false`.

```yaml
Conditions:
- hasscriptflag{scope=player;key=workshop;path=access} true
```
