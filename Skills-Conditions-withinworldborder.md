## Description

Checks whether an inclusive rectangle of block coordinates fits entirely
inside a loaded world's current global world border. Available in
**StarScript Free and Premium starting with 1.1.3.6**. No optional addon or
Java reflection is required.

Use this before approving an island allocation or size upgrade. The
condition reads the live border on each check without loading a world,
loading chunks or changing the border. It checks the named world and the
supplied coordinates; it does not use a target entity or target location.

## Attributes

| Attribute | Description | Default |
| --- | --- | --- |
| `world` | Name of an already loaded world. Supports placeholders. | empty; required |
| `minx` | Minimum included X block coordinate. Supports placeholders. | empty; required |
| `maxx` | Maximum included X block coordinate. Supports placeholders. | empty; required |
| `minz` | Minimum included Z block coordinate. Supports placeholders. | empty; required |
| `maxz` | Maximum included Z block coordinate. Supports placeholders. | empty; required |

There are no condition-name or attribute aliases. There is no implicit
caster-world default and no Y parameter. Coordinates must resolve to finite
whole numbers in the range `-30000000` through `30000000`, with each minimum
less than or equal to its maximum. Integral decimal values such as `48.0`
are accepted; fractional coordinates such as `48.5` are rejected.

## Inclusive block bounds

Both endpoint blocks are included. `minx=-48;maxx=48` describes 97 block
columns, whose full physical footprint runs from X `-48` through the outer
edge at X `49`. The same rule applies to Z. Equal minimum and maximum values
describe one block column, rather than an empty rectangle.

The condition compares that entire footprint against the border's current
center and size, including fractional border positions, then checks four
corner positions with Bukkit's world-border API. A block whose center fits
but whose outer edge crosses the border is rejected.

For example, a border centered at `0,0` with size `96` has edges at `-48` and
`48`. Blocks `-48` through `47` fit along each axis; including block `48`
would extend beyond the border.

## Examples

### Require room for a proposed area

```yaml
CheckIslandExpansion:
  Conditions:
  - withinworldborder{world=skyblock;minx=-48;maxx=48;minz=-48;maxz=48} true
  Skills:
  - message{m="<green>The proposed island bounds fit inside the world border."} @self
```

Replace `skyblock` with your loaded world's name. The skill runs only if all
97 by 97 included block columns fit. In an upgrade skill, perform this check
before committing the purchase and applying the new build range.

### Check bounds calculated by a pack

```yaml
Skills:
- skill{s=BuySizeTier} ?withinworldborder{world=<skill.var.island_world>;minx=<skill.var.island_minx>;maxx=<skill.var.island_maxx>;minz=<skill.var.island_minz>;maxz=<skill.var.island_maxz>}
```

This is a call-site template: define `BuySizeTier` and populate all five
variables earlier in the same execution. The four bounds are inclusive
integer block coordinates. Use `?!withinworldborder{...}` to gate a failure
message or rejection branch instead.

## Failure behavior and scope

The condition returns false for an unloaded or unknown world, missing or
malformed numbers, non-finite or fractional coordinates, out-of-range or
reversed bounds, asynchronous calls, or a failed border lookup/check.
Run it on the main server thread.

Only the world's global border is checked. The result does not validate
world build height, loaded chunks, terrain, ownership, a purchased island
radius, neighboring island reservations or a player's personal border.
Keep those pack-specific checks alongside this one. A successful check is
a snapshot of the current border; it does not reserve the area or prevent
the border from moving later.

## See Also

- [`worldborder`](Skills-Mechanics-worldborder): resize or reposition the world border.
- [`setblockform`](Skills-Mechanics-setblockform): choose a natural generator's pending material.
- [`ischunkloaded`](Skills-Conditions-ischunkloaded): check chunk availability separately.
- [Conditions](Skills-Conditions): using inline and metaskill conditions.
