## Description
Sets a potion-like item's contents: base potion type, custom color/name, and custom effects.


## Attributes
| Attribute      | Aliases | Description                                                              | Default |
|-----------------|---------|----------------------------------------------------------------------------------|---------|
| slot            |         | Which item to affect — see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |
| potion          |         | Base potion type name (e.g. `STRONG_HEALING`)                                    | none    |
| customcolor     |         | Hex color (`RRGGBB`) for the potion swirl                                        | none    |
| customname      |         | Custom potion name                                                               | none    |
| customeffects   |         | `;`-delimited `TYPE,durationTicks,amplifier` triples                             | none    |


## Examples
```yaml
MakeCustomBrew:
  Skills:
  - potioncontentscomponent{potion=WATER;customname="Elixir of Fortitude";customcolor="8A2BE2";customeffects="strength,1200,1;fire_resistance,1200,0"} @self
```


## Aliases
None.


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem) — the full `slot=` reference, and how to target the item that triggered a script.
