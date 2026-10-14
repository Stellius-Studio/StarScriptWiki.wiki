## Description

True if the evaluated player has fixed client time or a nonzero offset from
world time. Normal relative time with a zero offset returns false. Fixed time
returns true even when it momentarily equals the world's current time.

This checks the player's actual settings, including changes made by other
plugins. Works on Paper and Spigot. Non-player targets and checks off the main
thread return false; use a synchronous skill context.
A mechanic line's `sync=true` alone is insufficient: its conditions may be
checked before that mechanic moves to the main thread.

## Attributes

None.

## Examples

```yaml
PersonalTimeNotice:
  Conditions:
  - hasplayertimeoverride true
  Skills:
  - message{m="You have a personal time setting."} @self
```

## Aliases

None.

## See Also

- [playertime](Skills-Mechanics-playertime)
- [isplayertimerelative](Skills-Conditions-isplayertimerelative)
