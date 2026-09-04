## Description
Fires whenever a player clicks an `Icons:`-defined button in any StarScript-opened `Menu:`,
independent of, and in addition to, that icon's own `Skills:`/`Click:` lines. Fires even when the
icon's `Conditions:` failed (denying its own `Skills:`/`Click:` from running), exposed via
`event-conditions-passed`, so a script can react to a click Conditions: silently denied.

Only fires for decorative/button icons (anything painted from `Icons:`: borders, labels, warp
buttons, a functional archetype's own decorative icons). Does **not** fire for functional
slots with no `MenuIcon` of their own, such as a Furnace's actual input/fuel/output item slots, a
Workbench's crafting grid, etc. Use [inventoryClick](Skills-Triggers-inventoryClick) for those.

Not a Bukkit event of its own; driven directly by the same click-handling code that runs an
icon's `Skills:`/`Click:` lines, so it fires in the same tick as the click, right alongside them.

Also fires a real MythicMobs `MythicTriggerEvent` (with the clicking player as caster) alongside
running any bound StarScript scripts, so other plugins/addons with their own `@EventHandler` on
that event can observe the click too.


## Config
| Attribute | Description                                                                  | Default |
|-----------|-------------------------------------------------------------------------------------|---------|
| menu      | Only fire for this Menu:'s script name                                              | (any menu) |
| icon      | Only fire for this icon's name (the `Icons:` key, not its `Mapping:` token)          | (any icon) |
| click     | Only fire for this `ClickType` (e.g. `LEFT`, `RIGHT`, `SHIFT_LEFT`, any of Bukkit's 14) | (any click type) |
| conditionspassed | `true`/`false`, only fire when the icon's own `Conditions:` passed/failed. Omit to match both. | (either) |


## Skill Variables
| Variable | Description |
|----------|-------------|
| event-menu | The menu's script name |
| event-icon | The clicked icon's name |
| event-click-type | The `ClickType` of this click |
| event-slot | The raw inventory slot clicked |
| event-conditions-passed | `true`/`false`, whether the icon's own `Conditions:` passed for this click |


## Examples
```yaml
# Layers an extra command onto a specific icon's right-click, without duplicating that icon's
# own Skills: teleport inside a Click: RIGHT: override (Click: REPLACES Skills: for that type,
# so repeating the teleport line there would be redundant - this runs alongside it instead).
AdminRoomBonus:
  Skills:
  - command{c=gamemode creative;ascaster=true} @self ~onMenuIconClick{menu=WarpMenu;icon=AdminRoom;click=RIGHT;conditionspassed=true}
```

```yaml
# Visible denial feedback for a permission-gated icon - Conditions: itself has no built-in
# feedback on failure, so this is the only way to react to a denied click.
WarpMenuAdminDenied:
  Skills:
  - message{m="<red>You don't have permission to enter the admin room."} @self ~onMenuIconClick{menu=WarpMenu;icon=AdminRoom;conditionspassed=false}
```

```yaml
# No filters at all - logs every icon click in every menu on the server.
LogAllMenuClicks:
  Skills:
  - consolemessage{m="<trigger.name> clicked <skill.var.event-icon> in <skill.var.event-menu>"} @self ~onMenuIconClick
```


## See Also
- [inventoryClick](Skills-Triggers-inventoryClick): the raw Bukkit-event trigger for any inventory click, including functional-archetype slots this trigger doesn't cover.
