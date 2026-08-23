## Description
Sets an item's tool mining properties (default mining speed, durability cost per block, whether
it can destroy blocks in Creative), plus optional per-block-type mining speed rules.


## Attributes
| Attribute           | Aliases | Description                                                             | Default |
|---------------------|---------|--------------------------------------------------------------------------------|---------|
| slot                |         | Which item to affect — see [`@triggereditem`](Skills-Targeters-triggereditem#how-every-item-mechanics-slot-field-works) for the full list of accepted values (named equipment slots, numeric inventory slots, `trigger`, and the automatic default) | context-sensitive: the triggering item if one is available, else `hand` |
| defaultminingspeed  |         | Mining speed applied to blocks not covered by a rule                           | 1.0     |
| damageperblock      |         | Durability damage taken per block mined                                        | 1       |
| candestroyincreative|         | Whether the item can destroy blocks while in Creative mode                     | true    |
| rules               |         | `;`-delimited per-block-type mining speed rules — see below                    | none    |

**`rules=` entry syntax**: `;`-delimited `blocks:speed:correctfordrops` triples, where `blocks` is
a CSV of block type names, `speed` is a float (or blank to leave the default speed), and
`correctfordrops` is `true`/`false`/blank (unset).


## Examples
```yaml
MakeSpeedPickaxe:
  Skills:
  - toolcomponent{defaultminingspeed=8;damageperblock=1;rules="STONE,COBBLESTONE:12:true;OBSIDIAN::false"} @self
```


## Aliases
None.


## See Also
- [`@triggereditem`](Skills-Targeters-triggereditem) — the full `slot=` reference, and how to target the item that triggered a script.
