## Description

True if the evaluated player's displayed time follows world time, including any
configured offset. Normal world time is relative. Fixed client time is not.

Works on Paper and Spigot. Non-player targets and checks off the main thread
return false. Use this condition in a synchronous skill context.
A mechanic line's `sync=true` alone is insufficient: its conditions may be
checked before that mechanic moves to the main thread.

## Attributes

None.

## Examples

```yaml
FollowingWorldTime:
  Conditions:
  - isplayertimerelative true
  Skills:
  - message{m="Your sky follows world time."} @self
```

`Conditions:` checks the caster; `TargetConditions:` checks each target player.

## Aliases

None.

## See Also

- [playertime](Skills-Mechanics-playertime)
- [hasplayertimeoverride](Skills-Conditions-hasplayertimeoverride)
