## Description
Stores a YAML list's entry count or a section's direct child count in an integer
skill variable. Omit `path` to count the document's root keys. Children inside
nested sections do not increase a section's direct count.

It reads the same cached document and file paths as
[readyaml](Skills-Mechanics-readyaml). `file` and `path` resolve placeholders on
each cast. Accepted [writeyaml](Skills-Mechanics-writeyaml) edits are visible
before disk saving finishes; external disk edits do not refresh this cache.

Literal file and path values can run on either thread. File or path placeholders
make this mechanic require synchronous execution.

## Attributes

| Attribute | Description | Default |
|-----------|-------------|---------|
| `file` | Path to the YAML file. | Required |
| `path` | Dotted path of a list or section. Omit to select the root. | Root |
| `var` | Integer skill variable receiving the count. | Required |

An empty list or section returns `0`. On first access, the root of a missing or
unreadable file returns `0`, following the YAML cache's empty-document behavior.
Accepted writes or previously cached content may be available even when the disk
file is missing. A named
path that is missing or a scalar returns `CONDITION_FAILED` and leaves the
output variable unchanged. This mechanic does not measure string length or file
size.

## Examples

Given this file:

```yaml
rewards:
  - bread
  - apple
shops:
  food:
    price: 5
  weapons:
    price: 20
```

```yaml
CountRewards:
  Skills:
  - yamlsize{file=plugins/StarScript/data/shops.yml;path=rewards;var=reward_count}
  - yamlsize{file=plugins/StarScript/data/shops.yml;path=shops;var=shop_count}
  - message{m="<skill.var.reward_count> rewards and <skill.var.shop_count> shops."} @self
```

Both counts are `2`. Selecting `shops.food` returns `1`, and omitting `path`
returns `2` for the root keys `rewards` and `shops`.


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
- [yamlkeys](Skills-Mechanics-yamlkeys): read section keys as a JSON string list.
- [readyaml](Skills-Mechanics-readyaml): read the node's value.
