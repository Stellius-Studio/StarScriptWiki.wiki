## Description

Lists ZIP entries without extracting them. Returns JSON text containing entry
names, or records when `details=true`. Available in both editions with
`FileOps.Enabled` enabled. Paths use the
[fileop](Skills-Mechanics-fileop) sandbox and script-relative base.

## Attributes

| Attribute | Description | Default |
|-----------|-------------|---------|
| `path` | Sandboxed ZIP path; resolves placeholders on each cast. | Required |
| `prefix` | Case-sensitive entry-name prefix; resolves placeholders. | All entries |
| `max` | Maximum matching entries, from 1 to 10,000. | `1000` |
| `details` | Return records instead of names. | `false` |
| `var` | Output JSON text skill variable. | Required |

Records contain `name`, `directory`, `size` and `compressed`. Sizes are bytes;
`-1` means the archive did not supply that metadata. Results follow archive
order and retain the original entry names. No entry is written to disk.

The archive is limited to 16 MiB, scanning to 10,000 entries, and output JSON
to 1 MiB. Exceeding a limit fails instead of silently truncating the listing.
Failures leave the output unchanged. Literal paths/prefixes can run on either
thread; placeholders require synchronous execution.

## Example

```yaml
ListPackTextures:
  Skills:
  - zipentries{path=data/pack.zip;prefix=assets/;details=true;var=entries_json}
```

## See Also

- [fileop](Skills-Mechanics-fileop): ZIP creation and extraction.
- [collection](Skills-Mechanics-collection): decode/process entry records.
