## Description
Copy / move / rename / delete / mkdir / zip / unzip / write / read / list a real file or
directory on disk.

**Off by default.** Requires `FileOps.Enabled: true` in `config.yml`; only enable it if you
trust every script that can run on the server. Even then, every path is **sandboxed**: the
furthest a script can reach is **one directory above the server directory**. Any path that
resolves outside that, via `../`, an absolute path, a drive letter, or a symlink, fails with
`CONDITION_FAILED` and nothing happens.

**Where relative paths start:** a plain `from=data/out.txt` resolves against **the calling
script's own `.yml` folder**, so a script's file operations are local to it by default. Setting
`FileOps.Root` in `config.yml` switches the base to that fixed directory instead. The sandbox
boundary above is always enforced regardless of where a path starts.


## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| `action`  | `op`, `a` | `copy`, `move` (= `rename`), `delete` (= `remove`), `mkdir`, `zip`, `unzip` (= `extract`), `write`, `read`, `list`. | none (required) |
| `from`    | `path`, `source`, `src`, `f` | The primary path. | (none) |
| `to`      | `dest`, `target`, `t` | The destination (for `copy` / `move` / `zip` / `unzip`). | (none) |
| `content` | `text`, `data` | The text to write (`action=write`). | `""` |
| `append`  |         | `true` appends instead of overwriting (`action=write`). | `false` |
| `overwrite` | `replace` | `false` makes `copy` / `move` / `unzip` refuse to clobber an existing target. | `true` |
| `var`     | `variable` | Skill variable to store the result in, see below. | (none) |

All path fields resolve placeholders fresh per cast, so `<skill.var.x>` works everywhere.


## What `var=` receives
| Action | Value stored |
|--------|--------------|
| `read` | the file's full text contents |
| `list` | a comma-joined, sorted list of the directory's entry names |
| everything else | the sandbox-relative path of the result (the new file/dir/archive) |


## Examples
```yaml
BackupPlayerData:
  Skills:
  # zip this script's own data folder into a sibling backups directory
  - fileop{action=zip;from=playerdata;to=../backups/players-<script.unixtime>.zip} @self

WriteReport:
  Skills:
  - fileop{action=write;from=reports/latest.txt;content=<skill.var.report>} @self
  - fileop{action=read;from=reports/latest.txt;var=roundtrip} @self

RotateLogs:
  Skills:
  - fileop{action=move;from=logs/current.log;to=logs/archive/<script.time>.log} @self
  - fileop{action=mkdir;from=logs/archive} @self

CleanUp:
  Skills:
  - fileop{action=delete;from=tmp} @self   # deletes the tmp/ dir and everything under it
```


## Notes
- `zip` on a directory archives every regular file under it, keeping the tree structure; on a
  single file it archives just that file.
- `zip` never includes the archive it is writing, so `to=` may be inside `from=`.
- `unzip` extracts into the `to=` directory (created if missing). The whole archive is checked
  before anything is written: it is refused if any entry would land outside that directory
  (zip-slip guard), if it has more than 100,000 entries, if it would expand to more than 4 GiB, or
  if the disk would be left with less than 256 MB free. Those three limits are
  `FileOps.Unzip.MaxEntries`, `MaxSizeMB` and `KeepFreeMB` in `config.yml`; `0` switches one off.
- `delete` on a directory removes it recursively. It will never delete the sandbox root itself.
- On failure the mechanic returns `CONDITION_FAILED` (sandbox violation, missing source, refused
  overwrite) or `ERROR` (an underlying I/O failure); chain a `?fileexists` check or use the
  `var=` result if a follow-up step depends on success.


## See Also
- [`fileexists`](Skills-Conditions): the matching condition.
- [`readyaml`](Skills-Mechanics-readyaml) / [`writeyaml`](Skills-Mechanics-writeyaml) /
  [`readjson`](Skills-Mechanics-readjson) / [`writejson`](Skills-Mechanics-writejson):
  structured read/write of a single YAML/JSON file. A path written out in full is not limited to
  the sandbox; a path built from placeholders may go anywhere inside it. Those are for
  config-style data; `fileop` is for whole-file / directory / archive operations.


## Aliases
`file`
