## Description
Deletes one dotted key path from a JSON file, leaving the rest of the document intact.


## Attributes
| Attribute | Aliases | Description                    | Default |
|-----------|---------|-----------------------------------|---------|
| file      |         | Path to the JSON file               | none (required) |
| path      |         | Dotted key path to delete           | none (required) |


## Examples
```yaml
RemoveJsonKey:
  Skills:
  - removejsonkey{file=data.json;path=options.Settings.example} @trigger
```


## Paths built from placeholders
`file=` may contain placeholders, resolved on every cast, for example `data/<caster.uuid>.yml`.
The resolved path may point anywhere in the server's file space: the server folder and the
folder above it, or `FileOps.Root` from `config.yml` when that is set. It does not have to stay
in the folder the path starts in. A value that leads outside that space is refused: the mechanic returns `CONDITION_FAILED`
and a warning is logged. This stops text a player typed from pointing the script at files elsewhere on the
machine. A path written out in full, with no placeholder, is used exactly as written.

If the file exists but cannot be parsed (a syntax error from a hand edit, for example), it is left
untouched: reads return nothing and writes to it are refused until it loads again. It is checked
again when it changes on disk, so fixing the file is enough.


## Aliases
None.


## See Also
- [writejson](Skills-Mechanics-writejson): write a JSON file.
- [removeyamlkey](Skills-Mechanics-removeyamlkey): the YAML equivalent.
