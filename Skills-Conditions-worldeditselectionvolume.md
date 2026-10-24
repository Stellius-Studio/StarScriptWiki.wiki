## Description

Checks a complete WorldEdit/FAWE selection's inclusive bounding-box volume
against `min` and `max`. Available in Free and Premium with WorldEdit or
FastAsyncWorldEdit enabled; PacketEvents is not required. This is a geometry
check with no world scan or chunk loads.

Aliases: `weselectionvolume`, `faweselectionvolume`.

## Attributes

| Attribute | Aliases | Description | Default |
| --- | --- | --- | --- |
| `player` | `owner` | Selection owner: caster/self, trigger, online UUID or exact name. Supports placeholders. | `caster` |
| `min` | `minimum` | Inclusive minimum bounding volume, nonnegative. | `1` |
| `max` | `maximum` | Inclusive maximum bounding volume, at least min. | `9223372036854775807` |

Air and every position inside the bounding box count, including positions
outside polygonal or curved selections. This does not count selected non-air
blocks. Overflow saturates at the maximum long value. Incomplete selections,
offline owners, invalid ranges, provider errors and asynchronous checks return
false.

## Examples

```yaml
Skills:
- message{m="Your selection fits a 32768-position capture."} @self ?worldeditselectionvolume{min=1;max=32768}
```

See [mapblocks](Skills-Mechanics-mapblocks) for actual block-state capture.
