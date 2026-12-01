## Description
Fires when a player crafts an item (`CraftItemEvent`).


## Config
| Attribute | Description                                       | Default |
|-----------|-----------------------------------------------------|---------|
| item      | Only fire if the crafted item matches this material name | any     |


## Skill Variables
| Variable      | Description                    |
|-----------------|--------------------------------------|
| `event-item`      | The crafted item's material name        |
| `event-amount` | Number of items in the event's result stack. A shift-click can repeat the recipe. |


## Examples
```yaml
Skills:
- message{m="<green>Crafted!"} @self ~onCraft{item=DIAMOND_SWORD}
```

## Recipe identity

`id` optionally filters by the exact namespaced recipe key. `event-recipe` is the full key; `event-recipe-key` and `event-recipe-namespace` expose its parts. `event-craft-shift` reports shift-click. For recipes without a Bukkit Keyed identity these strings are empty. `cancelevent` in an inline HIGHEST binding refuses taking the result, including shift-crafting. The event is an attempted craft, not proof that an external reward should be paid.
