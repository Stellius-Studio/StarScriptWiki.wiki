## Description
Reads Bukkit metadata (set via `setmetadata`) on the caster or targeted entity into a skill
variable. Prefers a value this same plugin set; falls back to another plugin's value under the
same key if present, since `Metadatable` allows multiple plugins to stack values under one key.


## Attributes
| Attribute | Aliases | Description                          | Default |
|-----------|---------|-----------------------------------------|---------|
| key       |         | The metadata key name                     | none (required) |
| var       |         | Skill-variable name to store the result in   | the value of `key` |
| default   |         | Fallback string if the key isn't set          | "" (empty string) |


## Examples
```yaml
Skills:
- getmetadata{key=lastAction;var=lastAction;default=never} @self
- message{m="<gray>Last action: <skill.var.lastAction>"} @self
```


## Aliases
None.
