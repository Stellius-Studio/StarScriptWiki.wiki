## Description

Reads a range of UTF-8 lines as a JSON string list, or counts lines without
retaining their text. Available in both editions with `FileOps.Enabled` enabled.
Paths use the [fileop](Skills-Mechanics-fileop) sandbox and script-relative base.

## Attributes

| Attribute | Description | Default |
|-----------|-------------|---------|
| `path` | Sandboxed regular file; resolves placeholders on each cast. | Required |
| `op` | `read` or `count`. | `read` |
| `start` | Zero-based first line for `read`. | `0` |
| `limit` | Maximum returned lines, from 1 to 10,000. | `100` |
| `maxbytes` | Maximum bytes read, from 1 byte to 16 MiB. Includes skipped/buffered data. | 1 MiB |
| `var` | Output skill variable: JSON text for `read`, long integer for `count`. | Required |

Recognizes LF, CRLF and CR line endings. A trailing newline does not create an
extra empty line. An empty file has zero lines; reading past its end returns
`[]`. `count` ignores `start` and `limit` but still enforces valid limits and
`maxbytes`. Returned JSON is limited to 1 MiB. Invalid UTF-8 or an exceeded
limit fails the operation rather than returning a partial result.

Failures leave the output unchanged. Literal paths can run on either thread;
placeholders require synchronous execution.

## Example

```yaml
ReadLogRange:
  Skills:
  - filelines{path=data/example.txt;start=10;limit=20;maxbytes=1048576;var=lines_json}
  - collection{op=decode;value=<skill.var.lines_json>;var=lines}
```

## See Also

- [fileinfo](Skills-Mechanics-fileinfo)
- [collection](Skills-Mechanics-collection)
