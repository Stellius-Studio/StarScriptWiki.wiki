## Description
True if a file or directory exists inside the [`fileop`](Skills-Mechanics-fileop) sandbox.

Always false when `FileOps.Enabled` is off in `config.yml`, or when the path resolves outside
the sandbox (one directory above the server directory).


## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| `path`    | `file`, `f` | The path to check, sandbox-relative. Placeholders (`<skill.var.x>`) resolved at check time. | none (required) |
| `type`    | `kind`  | `file` (must be a regular file), `dir` (must be a directory), or `any`. | `any` |


## Examples
```yaml
- skill{s=LoadConfig} @self ?fileexists{path=config/settings.yml;type=file}
```

```yaml
RestoreIfMissing:
  Skills:
  - fileop{action=unzip;from=defaults.zip;to=data} @self ?!fileexists{path=data;type=dir}
```


## See Also
- [`fileop`](Skills-Mechanics-fileop): the file-manipulation mechanic this pairs with.
