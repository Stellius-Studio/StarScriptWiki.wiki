## Description
Shows a full client screen to the target player. Skript's "show credits" / "show demo screen".


## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| type      | screen, t | `demo` — the "Minecraft Demo Mode" splash (`Player#showDemoScreen`). `credits` / `win` / `endpoem` — the end-poem + credits scroll (`Player#showWinScreen`); the player stays in the world and dismissing it returns them where they stood. | inferred from the alias used (`rollcredits` → `credits`, `showdemoscreen` → `demo`) |


## Examples
```yaml
RollCredits:
  Skills:
  - showscreen{type=credits} @self

# alias form, no type= needed
- rollcredits @self
- showdemoscreen @self
```


## Aliases
`rollcredits`, `showdemoscreen`
