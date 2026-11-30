## Description
Reads a YAML file into a skill variable. With `path=` (a dotted key path, e.g.
`options.Settings.example`), reads just that one value; without it, reads the entire file as
YAML text.

Files may be located at any path the script provides; there is no sandboxing to the plugin's
data folder. Reads are served from an in-memory cache after the first access.

For operator settings that must configure constructor-parsed command/menu fields, use the
native [Configuration header](Script-Configuration). It binds typed YAML data at script
load time. `readyaml` remains a cast-time cached read and returns text; the two features
have different reload and validation boundaries.


## Attributes
| Attribute | Aliases | Description                                                | Default |
|-----------|---------|----------------------------------------------------------------|---------|
| file      |         | Path to the YAML file                                            | none (required) |
| path      |         | Dotted key path within the file to read. Omit to read the whole file | (whole file) |
| var       |         | The skill variable name to store the result in                   | none (required) |
| default   |         | Fallback value if the path/file doesn't resolve                   | (empty) |


## Examples
```yaml
ReadYamlValue:
  Skills:
  - readyaml{file=data.yml;path=options.Settings.example;var=example;default=missing} @trigger
  - message{m="<aqua>example -> <skill.var.example>"} @trigger
```

```yaml
ReadWholeYamlFile:
  Skills:
  - readyaml{file=data.yml;var=whole} @trigger
```


## Paths built from placeholders
`file=` may contain placeholders, resolved on every cast, for example `data/<caster.uuid>.yml`.
The resolved path may point anywhere in the server's file space: the server folder and the
folder above it, or `FileOps.Root` from `config.yml` when that is set. It does not have to stay
in the folder the path starts in. A value that leads outside that space is refused: the mechanic returns `CONDITION_FAILED`
and a warning is logged. This stops text a player typed from pointing the script at files elsewhere on the
machine. A path written out in full, with no placeholder, is used exactly as written.


## Aliases
None.


## See Also
- [writeyaml](Skills-Mechanics-writeyaml): write a YAML file.
- [removeyamlkey](Skills-Mechanics-removeyamlkey): delete a key from a YAML file.
- [readjson](Skills-Mechanics-readjson): the JSON equivalent.
