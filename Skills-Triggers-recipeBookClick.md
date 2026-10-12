## Description

Fires when a player requests a recipe from the recipe book, before the server moves ingredients into the crafting or cooking grid. A recipe-book request is not an item craft or completed reward.

**Availability:** Paper only. There is no Spigot fallback for this trigger. Native source: [PlayerRecipeBookClickEvent](https://jd.papermc.io/paper/26.3/com/destroystokyo/paper/event/player/PlayerRecipeBookClickEvent.html).

The player is the caster, trigger, and default target; the origin is the player's location.

Cancellation stops this recipe-book request before the server performs its ingredient placement. It does not lock manual crafting or all uses of the same recipe.

`cancel=true` acts immediately after the trigger's filters match, before skill conditions and before any `delay=`. A delayed skill body cannot veto the event later. For a decision made inside skills, keep execution inline (`sync=true`) and use `cancelevent` while the callback is still active. Later plugin listeners can change the final cancellation state.

Uses Paper's cancellable event. Bukkit's org.bukkit.event.player.PlayerRecipeBookClickEvent is deprecated on Paper and cannot cancel the request; StarScript does not register that version or provide a Spigot observation fallback.

## Config

| Attribute | Description | Default |
|---|---|---|
| recipe | Full namespaced recipe key, such as minecraft:oak_planks. | any |
| makeall | true for a request to place ingredients for the maximum possible number of results; otherwise false. | any |
| cancel | Cancel the native action immediately when these filters match. | false |

The trigger belongs to the `Inventory` category. Enable or disable it through `Triggers.Inventory` or its case-insensitive `recipeBookClick` entry. See [Triggers](Skills-Triggers) for shared trigger options.

## Skill Variables

| Variable | Description |
|---|---|
| `event-recipe` | Full namespaced recipe key requested at callback time. |
| `event-make-all` | Whether the recipe-book request asks for the maximum possible results. |

## Examples

```yaml
Skills:
- message{m="<red>Use the workbench manually for this recipe."} @self ~onRecipeBookClick{recipe=minecraft:oak_planks;cancel=true}
```
