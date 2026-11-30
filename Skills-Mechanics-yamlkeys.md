## Description
Reads a YAML section's keys into a skill variable as a JSON list of strings.
Keys are sorted alphabetically and are relative to the selected section.
With `deep=true`, the list also includes nested section names and their dotted
child paths.

It uses the same cached document and file paths as
[readyaml](Skills-Mechanics-readyaml). `file` and `path` resolve placeholders on
each cast. Accepted [writeyaml](Skills-Mechanics-writeyaml) edits are visible
before disk saving finishes; external disk edits do not refresh this cache.

Literal file and path values can run on either thread. File or path placeholders
make this mechanic require synchronous execution.

## Attributes

| Attribute | Description | Default |
|-----------|-------------|---------|
| `file` | Path to the YAML file. | Required |
| `path` | Dotted path of a section. Omit to select the root. | Root |
| `var` | Skill variable receiving the JSON string list. | Required |
| `deep` | Include all descendant key paths. | `false` |

An empty section returns `[]`. On first access, the root of a missing or
unreadable file returns `[]`, following the YAML cache's empty-document behavior.
Accepted writes or previously cached content may be available even when the disk
file is missing. A named path
that is missing, a scalar, or a list returns `CONDITION_FAILED` and leaves the
output variable unchanged. Use [yamlnode](Skills-Conditions-yamlnode) to check a
named path before reading it.

## Examples

Given this file:

```yaml
shops:
  weapons:
    price: 20
  food:
    price: 5
```

```yaml
ReadShopKeys:
  Skills:
  - yamlkeys{file=plugins/StarScript/data/shops.yml;path=shops;var=keys_json}
  - collection{op=list;var=shop_keys;type=string;value=<skill.var.keys_json>}
  - collection{op=foreach;var=shop_keys;skill=ShowShopKey}

ShowShopKey:
  Skills:
  - |-
    message{m="Shop: <skill.var.entry>"} @self
```

`keys_json` is `["food","weapons"]`. Adding `deep=true` returns
`["food","food.price","weapons","weapons.price"]` instead.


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

- [yamlnode](Skills-Conditions-yamlnode): check node existence and type.
- [yamlsize](Skills-Mechanics-yamlsize): count section children or list entries.
- [collection](Skills-Mechanics-collection): process the returned keys.
