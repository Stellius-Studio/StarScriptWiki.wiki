## Description
Fires when MythicEnchants reloads (`MenchReloadEvent`): datapack regeneration, a skills reload,
or a config reload. Not player-scoped (there's no casting entity for a server-wide reload), so
this trigger's skill context uses a virtual location at the default world's spawn point instead of
a player/entity.

Use this trigger when you need the `kind` filter for a standalone MythicEnchants
reload. To also react when MythicMobs reloads MythicEnchants, use
[`~onReload{source=mench}`](Skills-Triggers-reload). That trigger waits until
StarScript's scripts are loaded again and reports the kind through
`<skill.var.event-reload-kind>` instead of `<skill.var.event-kind>`.


## Config
| Attribute | Description                                                 | Default |
|-----------|------------------------------------------------------------------|---------|
| kind      | Only fire if the reload kind matches: `DATAPACK`, `SKILLS`, or `CONFIGS` | any     |


## Skill Variables
| Variable      | Description                          |
|---------------|-------------------------------------------|
| `event-kind`    | The reload kind: `DATAPACK`, `SKILLS`, or `CONFIGS` |


## Examples
```yaml
EnchantsReloaded:
  Skills:
  - 'broadcast{m="<yellow>MythicEnchants reloaded (<skill.var.event-kind>)."} ~onMenchReload'
```

```yaml
EnchantsDatapackReloaded:
  Skills:
  - 'broadcast{m="<yellow>MythicEnchants datapack regenerated."} ~onMenchReload{kind=DATAPACK}'
```
