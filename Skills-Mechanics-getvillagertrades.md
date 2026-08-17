## Description
Writes a summary of a villager's current trade offers into a skill variable — one
`tradeslot:item1xamount[/item2xamount]->resultxamount` entry per trade, `;`-separated, with
`[limited]` appended for any slot that has a tracked `playerlimit=`/`totallimit=`. Mainly for
finding the right `tradeslot=` for [removevillagertrade](Skills-Mechanics-removevillagertrade)
without guessing.


## Attributes
| Attribute | Aliases | Description                                    | Default |
|-----------|---------|---------------------------------------------------|---------|
| var       |         | The skill variable to write the summary into.       | `trades` |


## Examples
```yaml
ListTrades:
  Skills:
  - getvillagertrades{var=summary} @trigger
  - message{m="<gold>Trades: <skill.var.summary>"} @trigger
```


## See Also
- [addvillagertrade](Skills-Mechanics-addvillagertrade) / [removevillagertrade](Skills-Mechanics-removevillagertrade)
