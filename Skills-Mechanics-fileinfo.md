## Description

Reads a regular file's size or timestamps into a long integer skill variable.
Available in both editions with `FileOps.Enabled` enabled. Paths use the same
sandbox and script-relative base as [fileop](Skills-Mechanics-fileop).

## Attributes

| Attribute | Description | Default |
|-----------|-------------|---------|
| `path` | Sandboxed file path; resolves placeholders on each cast. | Required |
| `field` | `size`, `modified` or `created`. | `size` |
| `var` | Output long integer skill variable. | Required |

`size` is bytes. `modified` and `created` are the filesystem's timestamps in
epoch milliseconds. Directories are rejected; size does not traverse a
directory tree. Missing, inaccessible or rejected paths leave the output
unchanged. Literal paths can run on either thread; placeholders require
synchronous execution.

## Example

```yaml
InspectLog:
  Skills:
  - fileinfo{path=data/example.txt;field=size;var=file_bytes}
  - fileinfo{path=data/example.txt;field=modified;var=modified_at}
```

## See Also

- [filelines](Skills-Mechanics-filelines): read a bounded range of text lines.
- [fileexists](Skills-Conditions-fileexists)
