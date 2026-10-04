## Description
On Paper, fires through the native `PlayerTradeEvent` for a villager or wandering trader.
The merchant is the target. This event can be cancelled; a callback is not proof that the
purchase survived every later listener.

On Spigot, fires when a player clicks a nonempty result slot in a merchant inventory, including
standalone merchant menus. The merchant becomes the target only when it is an entity. A click
can fail or be cancelled, and a shift-click can make several purchases. Do not use this trigger
as an exact completed-purchase counter or an unconditional reward hook.

Spigot trades with StarScript's `playerlimit=` or `totallimit=` require normal left/right clicks;
see [addvillagertrade](Skills-Mechanics-addvillagertrade#paper-and-spigot).
See [Paper and Spigot](Paper-and-Spigot#cancellation-priorities-and-completed-transactions).


## Config
None.


## Skill Variables
| Variable       | Description                          |
|------------------|-------------------------------------------|
| `event-result`     | The material name of the trade's result item |


## Examples
```yaml
Skills:
- message{m="<aqua>Trade selected for <skill.var.event-result>"} @self ~onTrade
```
