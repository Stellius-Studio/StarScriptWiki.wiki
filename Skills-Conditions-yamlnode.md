## Description
Checks whether a dotted path exists in a YAML file, with an optional type check.
It reads the same cached document as [readyaml](Skills-Mechanics-readyaml) and
[writeyaml](Skills-Mechanics-writeyaml), including accepted writes that have not
finished saving to disk.

`file`, `path` and `type` resolve placeholders each time the condition is checked.
The file uses the same paths as `readyaml`; `FileOps.Enabled` is not required.

## Attributes

| Attribute | Description | Default |
|-----------|-------------|---------|
| `file` | Path to the YAML file. | Required |
| `path` | Nonempty dotted path inside the document. | Required |
| `type` | `exists`, `list`, `section`, `string`, `boolean`, `number`, `integer` or `double`. | `exists` |

`number` accepts integer and decimal numbers. `integer` accepts whole-number
types; `double` accepts decimal-number types. A quoted number such as `"5"` is a
string, and a decimal such as `5.0` is not an `integer`.

A missing node, YAML `null`, blank path, or unknown type returns false. On first
access, a missing or unreadable file is represented by an empty cached document.
Later accepted writes or previously cached values can still be inspected even
when the disk file is missing. The condition checks cached content rather than
refreshing external disk edits after the file has been loaded.

Literal file, path and type values can be checked on either thread. When any of
them uses a placeholder, the check must run on the server's main thread. An
asynchronous check returns false without resolving those placeholders; this
condition does not schedule a thread handoff.
The condition can be evaluated before the mechanic's handoff, so setting
`sync=true` on that mechanic alone does not ensure a synchronous condition check.

## Examples

```yaml
ShowShopNames:
  Skills:
  - yamlkeys{file=plugins/StarScript/data/shops.yml;path=shops;var=shop_names} ?yamlnode{file=plugins/StarScript/data/shops.yml;path=shops;type=section}
```

```yaml
CheckPlayerFlags:
  Skills:
  - message{m="Your rewards list is ready."} @self ?yamlnode{file=plugins/StarScript/data/<caster.uuid>.yml;path=rewards;type=list}
```


## Paths built from placeholders
`file=` may contain placeholders, resolved on every cast, for example `data/<caster.uuid>.yml`.
The resolved path may point anywhere in the server's file space: the server folder and the
folder above it, or `FileOps.Root` from `config.yml` when that is set. It does not have to stay
in the folder the path starts in. A value that leads outside that space is refused: the condition is false
and a warning is logged. This stops text a player typed from pointing the script at files elsewhere on the
machine. A path written out in full, with no placeholder, is used exactly as written.


## Aliases

None.

## See Also

- [yamlkeys](Skills-Mechanics-yamlkeys): read keys from a YAML section.
- [yamlsize](Skills-Mechanics-yamlsize): count section children or list entries.
- [readyaml](Skills-Mechanics-readyaml): read a node's value.
