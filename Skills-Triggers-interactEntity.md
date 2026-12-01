## Description
Fires when a player right-clicks an entity (`PlayerInteractEntityEvent`). The target is the
right-clicked entity.

Use `@targeted` to keep that event target. `@target` instead checks what the player is currently looking at.


## Config
| Attribute | Description                        | Default |
|-----------|-----------------------------------------|---------|
| entity    | Only fire if the entity type matches        | any     |
| hand      | Only fire for `HAND` or `OFF_HAND`           | any     |


## Skill Variables
| Variable        | Description               |
|-------------------|---------------------------------|
| `event-entity`     | The right-clicked entity's type name |
| `event-hand`       | `HAND` or `OFF_HAND` |
| `event-amount`     | Stack size in the hand used for the interaction, or `0` for an empty hand. |


## Examples
```yaml
Skills:
- message{m="<aqua>You petted the wolf!"} @self ~onInteractEntity{entity=WOLF}
```
