## Description

Reloads a clean cached YAML or JSON document after an external file edit.
Parsing finishes before replacing the cached document. Missing, oversized or
invalid files preserve its previous content. Available in both editions.

It uses the same unrestricted file paths as `readyaml`/`readjson` and does not
require `FileOps.Enabled`. JSON files keep the core cache's object-root format.
Reload reads UTF-8 and enforces a 16 MiB byte limit during transfer.

## Attributes

| Attribute | Description | Default |
|-----------|-------------|---------|
| `op` | `reload`. | `reload` |
| `format` | `yaml` or `json`. | `yaml` |
| `file` | File path; resolves placeholders on each cast. | Required |
| `ifdirty` | `fail`: refuse to discard unsaved accepted edits. | `fail` |
| `var` | Optional status output variable. | None |

The cache tracks accepted and successfully saved revisions. A pending write or
failed save is dirty; an empty writer queue alone does not prove a document was
saved. Reload refuses dirty entries, including entries whose last persistence
attempt failed. A successful later save makes them eligible again. This mechanic
does not force a save or provide a discard-unsaved option.

When `var` is supplied, it receives `RELOADED`, `DIRTY`, `ERROR`, `CLOSED` or
`UNAVAILABLE`, including on failed reloads. `DIRTY`/`UNAVAILABLE` return
`CONDITION_FAILED`; read/parse failure or a closed cache returns `ERROR`.
Invalid attributes fail before changing cache content or status.

Literal file paths can run on either thread; placeholders require synchronous
execution. A reload can perform disk I/O and parsing in its execution thread.

## Example

```yaml
ReloadRewards:
  Skills:
  - filecache{op=reload;format=yaml;file=plugins/StarScript/data/rewards.yml;var=reload_status}
  - readyaml{file=plugins/StarScript/data/rewards.yml;path=rewards;var=rewards_text}
```

Check `reload_status` before treating subsequent reads as fresh disk content.

## See Also

- [yamllist](Skills-Mechanics-yamllist)
- [readyaml](Skills-Mechanics-readyaml)
- [readjson](Skills-Mechanics-readjson)


## Paths built from placeholders
`file=` may contain placeholders, resolved on every cast, for example `data/<caster.uuid>.yml`.
The resolved path may point anywhere in the server's file space: the server folder and the
folder above it, or `FileOps.Root` from `config.yml` when that is set. It does not have to stay
in the folder the path starts in. A value that leads outside that space is refused: the mechanic returns `CONDITION_FAILED`
and a warning is logged. This stops text a player typed from pointing the script at files elsewhere on the
machine. A path written out in full, with no placeholder, is used exactly as written.

