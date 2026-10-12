## Description

Fires before the sign editor opens. Requires **Paper**. The player is the caster and trigger entity; the event origin and location target are the sign.

Cancelling prevents the sign editing menu from opening. When the cause is `PLACE`, this does not undo the already placed sign. Set `cancel=true` on the trigger token to cancel the native event. The cancellation flag is applied immediately when the trigger's filters match, including when the skill body is delayed. A delayed skill cannot later decide to veto a completed action.

Use [signChange](Skills-Triggers-signChange) to inspect or reject submitted text. This trigger uses the current `PlayerOpenSignEvent` API.

See the [PlayerOpenSignEvent API](https://jd.papermc.io/paper/26.3/io/papermc/paper/event/player/PlayerOpenSignEvent.html).

## Config

| Attribute | Description | Default |
|-----------|-------------|---------|
| block | [Block matcher](Skills-Scripts#block-matcher-filters) for the sign. | any |
| side | Comma-separated sides: `FRONT`, `BACK`. | any |
| cause | Comma-separated causes: `PLACE`, `INTERACT`, `PLUGIN`, `UNKNOWN`. | any |
| cancel | Cancel the native event as soon as these trigger filters match. | `false` |

Comma-separated value filters ignore case. Block and text filters follow their own matching rules. The [shared trigger options](Skills-Scripts) also apply.

## Skill Variables

| Variable | Description |
|----------|-------------|
| `event-block` | Sign material name. |
| `event-side` | Side being opened: `FRONT` or `BACK`. |
| `event-cause` | Why the editor is opening. |

## Examples

```yaml
Skills:
- message{m="<yellow>This sign is read-only."} @self ~onSignOpen{cause=INTERACT;cancel=true}
```

## See Also

- [signChange](Skills-Triggers-signChange)
- [interact](Skills-Triggers-interact)
