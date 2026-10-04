## Description
Two unrelated "age" concepts under one mechanic, branching on the target's real type:

- **Baby animals** (anything implementing `Breedable`: cows, pigs, villagers, etc.): `age=` sets
  the real growth age directly. `baby` starts it fresh, `adult` grows it up instantly, or a raw
  signed tick int sets a specific point (negative counts up to `0` at adulthood, the same convention
  Bukkit's own `Ageable#setAge` uses).
- **Dropped items** (`Item` entities): `expire=` sets ticks remaining before the item despawns
  from lying on the ground too long, computed against vanilla's default 6000-tick (5 minute)
  despawn timer. Works both ways: a small value makes it despawn sooner, while a value larger than
  `6000` gives it MORE time than a freshly-dropped item (delays despawn beyond the default).

`lock=` applies to either target type, but means something different for each: on a `Breedable`
it sets/clears the real age-lock (see [canage](Skills-Conditions-canage)); on an `Item` it pauses
aging toward despawn, so a locked item never despawns from time alone, regardless of `expire=`.

Paper uses its native `setWillAge` API, including its age-counter reset when unlocking.
Spigot preserves the paused native age separately, so unlocking resumes that age, including
an `expire=` value set while locked. If your script depends on the exact remaining lifetime,
test that lock/unlock sequence on its target platform. See [Paper and Spigot](Paper-and-Spigot#other-mechanic-details).

Neither attribute applies to the wrong target type: `age=` on an `Item` or `expire=` on a
`Breedable` is silently ignored, not an error.

There is no public API to read a server's configured item despawn rate (`item-despawn-rate` is a
`spigot.yml` setting, not exposed to plugins), so `expire=` assumes the vanilla default of 6000
ticks. On a server with a customized despawn rate, `expire=` will under- or over-shoot that
server's real despawn time.


## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|--------------|---------|
| age | | `Breedable` targets only: `adult`, `baby`, or a raw signed tick int | unset |
| expire | | `Item` targets only: ticks remaining until despawn (vanilla default threshold is 6000) | unset |
| lock | | Either target type: `true`/`false`, locks/unlocks aging (`Breedable`) or aging-toward-despawn (`Item`) | unset |

At least one of `age`/`expire`/`lock` must be set (whichever applies to the target's type) or the
mechanic reports a config error.


## Examples
```yaml
# Instantly grow a baby cow to an adult.
GrowUpCow:
  Skills:
  - ageentity{age=adult} @trigger ?canage

# Freeze a baby's age so it never grows up.
FreezeBaby:
  Skills:
  - ageentity{age=baby;lock=true} @trigger

# Make a dropped item despawn almost immediately.
FastDespawn:
  Skills:
  - ageentity{expire=1} @trigger

# Give a dropped item extra time before it despawns (double the vanilla default).
SlowDespawn:
  Skills:
  - ageentity{expire=12000} @trigger

# Dropped item never despawns from time alone.
NeverDespawn:
  Skills:
  - ageentity{lock=true} @trigger
```


## See Also
- [canage](Skills-Conditions-canage): true if a `Breedable` target's age is not locked.
