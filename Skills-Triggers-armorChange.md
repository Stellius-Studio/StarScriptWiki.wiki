## Description
Fires when a player's equipped armor changes. Paper uses `PlayerArmorChangeEvent`; Spigot
compares armor once per tick while this trigger is in use.

On Spigot, the first sample records existing armor without firing changes. A change that is
reversed between samples can be missed. `cancel=true` cannot undo an observed equipment
change and produces a binding warning. The `slot=` filter works on both platforms.
See [Paper and Spigot](Paper-and-Spigot#observations-cannot-cancel-an-earlier-action).


## Config
| Attribute | Description                                          | Default |
|-----------|---------------------------------------------------------|---------|
| slot      | Only fire if the changed slot matches (`HEAD`, `CHEST`, `LEGS`, `FEET`) | any     |


## Skill Variables
| Variable     | Description                     |
|----------------|-------------------------------------|
| `event-slot`     | The name of the armor slot that changed |


## Examples
```yaml
Skills:
- message{m="<aqua>Helmet changed!"} @self ~onArmorChange{slot=HEAD}
```
