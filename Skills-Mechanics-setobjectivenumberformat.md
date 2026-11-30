## Description
Sets how an objective's scores are displayed on the scoreboard.

Available on Paper and Spigot. Spigot uses native blank, fixed and styled number formats;
these are separate from the legacy-text limitation on its objective display names and team
prefixes/suffixes. See [Paper and Spigot](Paper-and-Spigot#text-and-server-list-display).


## Attributes
| Attribute  | Aliases | Description                                                                 | Default |
|------------|---------|---------------------------------------------------------------------------------|---------|
| objective  |         | The objective's id                                                                | none (required) |
| format     |         | `blank` (hide numbers), `fixed` (literal text), or `styled` (styled number)       | fixed   |
| value      |         | Required for `fixed`/`styled`: literal text for `fixed`, MiniMessage style for `styled` | none |


`objective=` and `value=` are resolved each time the mechanic runs, so they accept placeholders
such as `<caster.name>` or `<skill.var.x>`.


## Examples
```yaml
Skills:
- setobjectivenumberformat{objective=kills;format=fixed;value=" kills"}
```

```yaml
Skills:
- setobjectivenumberformat{objective=kills;format=blank}
```


## Aliases
None.
