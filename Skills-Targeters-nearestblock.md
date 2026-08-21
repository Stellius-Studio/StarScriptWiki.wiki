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
| blocktypes | | CSV of block materials to match | any solid non-air block |
| preferredyaw | | Tiebreak yaw for equidistant candidates | random tiebreak |


## Examples
```yaml
FindNearestChest:
  Skills:
  - message{m="Chest is over there"} @nearestblock{radius=20;blocktypes=CHEST} @self
```


## Aliases
None.


## See Also
- [jobsite](Skills-Targeters-jobsite) — a real vanilla-tracked job site, rather than a generic block scan.
- [Targeters](Skills-Targeters) — how built-in and custom targeters work together.
