## Description

True if the vanilla creature spawner at the target location currently has a player
within its required activation range. This reads the server's activation state; it
does not guarantee that a mob can spawn successfully.

Requires a server that exposes `CreatureSpawner.isActivated()` (Paper). Returns
false for other blocks, missing worlds, unloaded chunks, an unavailable API, or
checks running off the server's main thread. Use this condition in a synchronous
skill context. It does not move an asynchronous check to the main thread.
Checking the condition does not load a chunk.

This checks vanilla spawner blocks. MythicMobs' named spawners use their own system.

## Attributes

None.

## Examples

```yaml
CheckVanillaSpawner:
  Skills:
  - particle{p=flame;a=5} @targetedLocation ?isspawneractivated
```

Aim at a spawner block to check it. The condition evaluates the skill's current
target location.

## Aliases

None.

## See Also

- [ischunkloaded](Skills-Conditions-ischunkloaded)
