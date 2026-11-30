## Description

Reads or edits a typed list in the same cache used by
[readyaml](Skills-Mechanics-readyaml) and [writeyaml](Skills-Mechanics-writeyaml).
List indices are zero-based. Available in both editions. Files use those YAML
mechanics' unrestricted paths; `FileOps.Enabled` is not required.

## Attributes

| Attribute | Description | Default |
|-----------|-------------|---------|
| `file` | YAML file path; resolves placeholders on each cast. | Required |
| `path` | Nonempty dotted list path; resolves placeholders. | Required |
| `op` | `read`, `get`, `set`, `append` or `remove`. | `read` |
| `index` | Zero-based entry for `get`, `set` or `remove`; resolves placeholders. | `0` |
| `value` | New entry for `set` or `append`; resolves placeholders. | Empty text |
| `type` | `string`, `number`, `boolean` or `json` for the new entry. | `string` |
| `var` | Output JSON text. Required for reads; optional for edits. | None |

`read` returns the whole list. `get` returns the selected entry as JSON, so a
text entry includes JSON quotation marks. Edits return the resulting list when
`var` is supplied. `append` can create a missing list and parent sections; it
refuses to replace a scalar parent or a non-list node. Other operations require
an existing list. Removing an entry shifts later indices.

`string` preserves numeric-looking text. `number` accepts finite numeric values;
`boolean` accepts `true` or `false`. `json` supports plain nested lists/maps,
scalars, and explicit null. Read values must be JSON-compatible; Bukkit objects
and YAML maps with non-string keys are rejected. Input/output are limited to
1 MiB, 10,000 value nodes and depth 32.

Validation, copying and result encoding finish before a cache-locked edit is
accepted. Invalid input or indices leave both the list and output unchanged.
Accepted edits are immediately visible in the cache and save in the background.
Literal attributes can run on either thread; placeholders require synchronous
execution.

## Example

```yaml
EditRewards:
  Skills:
  - yamllist{file=plugins/StarScript/data/rewards.yml;path=rewards;op=append;value=bread;type=string}
  - yamllist{file=plugins/StarScript/data/rewards.yml;path=rewards;op=append;value=5;type=number}
  - yamllist{file=plugins/StarScript/data/rewards.yml;path=rewards;op=read;var=rewards_json}
```

Starting with no list, `rewards_json` becomes `["bread",5]`.

## See Also

- [yamlnode](Skills-Conditions-yamlnode)
- [yamlsize](Skills-Mechanics-yamlsize)
- [filecache](Skills-Mechanics-filecache): deliberately reload clean cached documents.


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

