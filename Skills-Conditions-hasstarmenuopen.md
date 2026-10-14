## Description

True if the evaluated player currently has a StarScript `Menu:` open. With `menu=`, checks the
name of the script that defines the menu. Names are case-insensitive, and placeholders resolve
each time the condition runs.

A `Conditions:` entry checks the caster; a `TargetConditions:` entry checks each target player.
The condition uses the menu's identity, so two menus with the same display title remain distinct.
Ordinary chests, other plugins' menus, and native station windows opened without a script's
`Menu:` do not match. Decorative menus, storage menus, and menus with functional regions all match.

Inventory reads and menu-name placeholders run on the player's owning server thread.
From another thread, the condition waits up to two seconds for the scheduled query;
scheduling failure, timeout, or placeholder failure returns false.

## Attributes

| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| menu | script, name, m | The script name to match; supports placeholders. A supplied placeholder that resolves to an empty name does not match. | Any StarScript menu |

## Examples

Run a message while the caster has any StarScript menu open:

```yaml
MenuReminder:
  Conditions:
  - hasstarmenuopen true
  Skills:
  - message{m="You have a StarScript menu open."} @self
```

Select only players currently viewing `WarpMenu`:

```yaml
WarpMenuViewers:
  TargetConditions:
  - hasstarmenuopen{menu=WarpMenu} true
  Skills:
  - message{m="Choose a destination from the warp menu."} @PlayersInRadius{r=10}
```

The menu name can also come from a skill variable: `hasstarmenuopen{menu=<skill.var.menu>}`.

## Aliases

`hasstarmenu`

## See Also

- [Menus](Skills-Menus)
- [openstarmenu](Skills-Mechanics-openstarmenu)
- [Menu icon clicks](Skills-Triggers-menuIconClick)
