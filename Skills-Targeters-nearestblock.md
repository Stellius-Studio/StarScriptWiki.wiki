## Description
The single nearest matching block's location, within `radius=` of the caster. `blocktypes=`
restricts what counts as a match (default: any solid non-air block). `preferredyaw=` breaks
ties among equidistant candidates by smallest angular difference from that yaw (e.g.
`preferredyaw=0` prefers the southernmost of equidistant candidates); ties resolve randomly
when unset.


## Attributes
| Attribute | Aliases | Description | Default |
|-----------|---------|--------------|---------|
| radius | r | Search radius around the caster | 16 |
| blocktypes | | [Block matcher](Skills-Scripts#block-matcher-filters): materials, tags, wildcards, partial states, Mythic custom blocks and generic checks such as `[age=7]` or `[waterlogged]`. Air is always excluded. | any solid non-air block |
| preferredyaw | | Tiebreak yaw for equidistant candidates | random tiebreak |


## Examples
```yaml
FindNearestChest:
  Skills:
  - effect:particles{p=flame;a=5} @nearestblock{radius=20;blocktypes=CHEST}
```

```yaml
FindTopStairs:
  Skills:
  - effect:particles{p=flame;a=5} @nearestblock{radius=12;blocktypes=oak_stairs[facing=north,half=top]}
```

```yaml
FindAnyAgeSevenBlock:
  Skills:
  - effect:particles{p=flame;a=5} @nearestblock{radius=12;blocktypes=[age=7]}
```


## Aliases
None.


## See Also
- [jobsite](Skills-Targeters-jobsite): a real vanilla-tracked job site, rather than a generic block scan.
- [Targeters](Skills-Targeters): how built-in and custom targeters work together.
