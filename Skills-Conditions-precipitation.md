## Description
True if `weather=` matches the possible precipitation type (`NONE`/`RAIN`/`SNOW`) at the target
location, based on sky exposure and biome temperature. This is **not** whether it's actually
raining server-wide (that's `World#hasStorm()`, a different concept entirely).

This is a location-aware, approximated check, since no Bukkit API exposes vanilla's own precipitation
determination directly. Sky exposure is checked via the world's highest motion-blocking block;
rain-vs-snow is decided by the block's real temperature against vanilla's 0.15 threshold, with
known dry biomes (desert/badlands/nether/end) forced to `NONE` regardless of temperature. Vanilla
additionally uses per-biome downfall flags Bukkit doesn't expose, so this can diverge from the
true client-visible precipitation in rare edge cases.


## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|--------------|---------|
| weather | w | `NONE`, `RAIN`, or `SNOW` to check against | `RAIN` |


## Examples
```yaml
# Only proceed if this exact spot would see snow, not rain.
SnowyLocationOnly:
  Skills:
  - message{m="It's snowing here"} @self ?precipitation{weather=SNOW}
```

```yaml
# Underground/covered locations never match RAIN or SNOW - they'll be NONE.
CheckSheltered:
  Skills:
  - message{m="Sheltered from weather"} @self ?precipitation{weather=NONE}
```


## Aliases
None.
