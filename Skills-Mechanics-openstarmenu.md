## Description
Opens a script's `Menu:` definition to a player, by script name. The canonical opener: every
`open<Archetype>` mechanic (`openfurnace`, `openanvil`, `openworkbench`, `openstorage`,
`openstonecutter`, `opengrindstone`, `openbrewing`) does the same thing under the hood, kept as
distinct names purely for script-author readability.

Named `openstarmenu`, not the more obvious `openmenu`, because MythicMobs itself already ships a
built-in mechanic registered as `openCustomMenu` with alias `openMenu` (an unrelated native menu
system). A skill line using `openmenu` would silently resolve to MythicMobs' own mechanic instead
of this one: no error, no crash, just the wrong (and functionally no-op, for a StarScript
`Menu:`) code path running. `openstarmenu` avoids the collision entirely.

Targets a player entity. `@self` is almost always what you want here, especially from a
`Commands:`-bound script. **Don't use `@trigger`** on a command-triggered script: for a real
in-game `/command`, the caster and trigger are the same player object, and MythicMobs' targeter
self-filter silently drops `@trigger`'s resolved target to zero. The command appears to run
(no error anywhere) but nothing opens. `@self` force-bypasses that filter and always reaches the
clicking/commanding player. See [`@self` vs `@trigger`](Skills-Scripts#self-vs-trigger) for the
general rule.


## Attributes
| Attribute | Aliases | Description                                    | Default |
|-----------|---------|---------------------------------------------------|---------|
| name      |         | The script name whose `Menu:` section to open. Required. | none (required) |


## Examples
```yaml
# A /warp command that opens a Menu: defined on the same script.
WarpMenu:
  Commands:
  - name: warp
    permission: starscript.example.warp
  Skills:
  - openstarmenu{name=WarpMenu} @self
  Menu:
    Display: "<gold>Warp Menu"
    Schema:
    - 'X X X X X X X X X'
    - 'X . SP . SU . NT . X'
    - 'X X X X X X X X X'
    Icons:
      Border: {Mapping: X, Material: GRAY_STAINED_GLASS_PANE, Display: " "}
      Spawn: {Mapping: SP, Material: BEACON, Display: "<aqua>Spawn"}
      Summit: {Mapping: SU, Material: SNOW_BLOCK, Display: "<white>Summit"}
      Nether: {Mapping: NT, Material: NETHERRACK, Display: "<red>Nether Hub"}
```

```yaml
# Opening one script's menu from an icon click on a DIFFERENT menu (e.g. a "back" button).
BackToMainMenu:
  Skills:
  - openstarmenu{name=MainMenu} @self ~onMenuIconClick{menu=SubMenu;icon=Back}
```


## Aliases
None on `openstarmenu` itself. `openfurnace`/`openanvil`/`openworkbench`/`openstorage`/
`openstonecutter`/`opengrindstone`/`openbrewing` are separate mechanic names that call the same
underlying opener, for scripts that only need a single functional archetype and want that intent
visible in the skill line itself.


## See Also
- [~onMenuIconClick](Skills-Triggers-menuIconClick): fires when a player clicks an icon in an opened menu.
- [Targeters](Skills-Targeters): the `@self` vs `@trigger` self-filter rule in general.

## Per-opening contents and owner views

| Attribute | Description | Default |
| --- | --- | --- |
| fill | Typed list of items or [item descriptors](Skills-Mechanics-openstarinventory) to display for this opening. | Empty |
| fillslots | List of distinct zero-based empty layout slots. Use together with `fill`. | Empty |
| owner | Online player name or UUID for [StatBonus inspection](Skills-Menus-StatBonus). | Viewer |
| edit | Allow editing another player's StatBonus view if the viewer has edit permission. | `false` |

Runtime filling applies to decorative menus. Mapped icons keep their places. StarScript pairs the items with the listed slots in order, up to the shorter list. Use a fresh cast to refresh the list next time the menu opens. `fill` and `fillslots` are for scripted layouts and require a viewer-owned view.

```yaml
Skills:
- 'openstarmenu{name=WorkshopBoard;fill=["PAPER","BOOK"];fillslots=[1,2]} @self'
```
