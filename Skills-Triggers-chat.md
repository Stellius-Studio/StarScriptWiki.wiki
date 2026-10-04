## Description
Fires when a player sends a chat message: `AsyncChatEvent` on Paper or `AsyncPlayerChatEvent`
on Spigot. Both paths expose the same plain-text `event-message` and text filters.

For an asynchronous chat event, skills run on the main thread afterward. The trigger token's
`cancel=true` is applied immediately when its own filters match, before skill conditions or
delays. Delayed skill logic cannot cancel the finished chat event.
See [Paper and Spigot](Paper-and-Spigot#cancellation-priorities-and-completed-transactions).


## Config
| Attribute  | Description                                         | Default |
|------------|----------------------------------------------------------|---------|
| startswith | Only fire if the message starts with this text               | any     |
| contains   | Only fire if the message contains this text                  | any     |
| matches    | Only fire if the message matches this regex                  | any     |

All filters that are set must pass for the trigger to fire.


## Skill Variables
| Variable        | Description               |
|-------------------|---------------------------------|
| `event-message`    | The plain-text chat message       |


## Examples
```yaml
Skills:
- message{m="<light_purple>Hi there, <trigger.name>!"} @self ~onChat{startsWith=!hello}
```
