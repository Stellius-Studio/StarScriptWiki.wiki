## Description
Add / set / remove / clear a **pattern layer** on a placed banner block at the target location,
or — if the target block isn't a banner — on the banner item in the caster's main hand. Skript's
"banner pattern" manipulation.


## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| action    | mode    | `add` (append a layer), `set` (replace the layer at `index=`), `remove` (drop the layer at `index=`), `clear` (drop all layers) | add |
| pattern   | type, p | A pattern name — the vanilla banner-pattern key, e.g. `stripe_top`, `circle`, `mojang`, `skull`. Required for `add` / `set`. | none |
| color     | dye, c  | A `DyeColor` name | WHITE |
| index     | i       | Layer index for `set` / `remove` — `0` is the bottom-most layer | 0 |


## Examples
```yaml
StripeBanner:
  Skills:
  - bannerlayer{action=add;pattern=stripe_top;color=RED} @Origin
  - bannerlayer{action=add;pattern=stripe_bottom;color=BLUE} @Origin

# recolour the bottom layer of the held banner
- bannerlayer{action=set;index=0;pattern=base;color=BLACK} @self

ClearHeldBanner:
  Skills:
  - bannerlayer{action=clear} @self
```


## Aliases
`bannerpattern`
