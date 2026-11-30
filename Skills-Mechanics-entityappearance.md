## Description

Changes how a real entity appears to selected players. The skill's targeter selects the entity. `audience=` selects the viewers who receive the change.

| Attribute | Alias | Default | Description |
| --- | --- | --- | --- |
| mode | | `hide` | Use `hide`, `replace`, `animate`, or `restore`. |
| audience | | `caster` | Use a Mythic player targeter or an audience keyword such as `caster`, `trigger`, `world`, `nearby`, or `tracked`. |
| radius | | `16` | Search radius for `audience=nearby`. |
| model | m | | ModelEngine blueprint ID, required for `replace`. Accepts placeholders. |
| animation | anim | | Starting clip in replace mode. Required clip name in animate mode. |
| animationspeed | speed | 1 | Playback multiplier greater than zero and at most 100. |
| stop | | false | In animate mode, stops the named clip. |
| scale | | `1` | Replacement scale, greater than zero and at most 64. |
| range | | `64` | How far the viewer can be from the replacement, from 1 to 512 blocks. |
| duration | d | `0` | Number of ticks before automatic restoration. Zero lasts until restored or cleared. |

`hide` hides the entity from the selected audience, including its ModelEngine render when present. `replace` shows a viewer-only ModelEngine model that follows the real entity's position and rotation. ModelEngine 4 and its resource pack are required for replacement. `restore` releases the appearance override so normal tracking takes over.

Audience selection runs when the skill casts. `tracked` uses the target entity's currently tracked players. For animate and restore, it also includes players with an active override on that entity. An override clears when the entity is removed, either side leaves the world, or the viewer disconnects.

The replacement is visual. The real entity keeps its AI, health, and server hitbox. Viewers with an override do not interact with the mob through the replacement model.

Use animate mode after a replacement is active. It uses the same clip, speed, and stop options as [fakeentityanimation](Skills-Mechanics-fakeentity#animations). The latest clip and its speed are used when the replacement renders again after leaving range. Stop the clip before returning to clear its replay.


## Animations

Use one of these lines per action.

```yaml
- entityappearance{mode=replace;model=quest_guard;audience=trigger;anim=idle;speed=0.75} @self
- entityappearance{mode=animate;audience=trigger;anim=wave;speed=1.5} @self
- entityappearance{mode=animate;audience=trigger;anim=wave;stop=true} @self
```
## Examples

```yaml
# Run these lines from the entity whose appearance changes.
- entityappearance{mode=hide;audience=trigger;duration=100} @self
- entityappearance{mode=replace;model=quest_guard;audience=trigger;duration=200} @self
- entityappearance{mode=restore;audience=trigger} @self

# Hide the target from all players currently tracking it.
- entityappearance{mode=hide;audience=tracked} @target
```