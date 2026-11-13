## Description

Checks the main hand, off hand or either hand of the entity being evaluated using MythicMobs'
native item matcher. Players and other living entities with equipment are supported.

The default `BOTH` mode succeeds when either hand matches. Use `MAIN` or `HAND` for the main
hand, and `OFF` or `OFFHAND` for the off hand. Mode names are case-insensitive. `MAINHAND`,
`MAIN_HAND` and `OFF_HAND` are also accepted.

## Attributes

| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| hand | h, slot, s | `BOTH` for either hand, `MAIN` or `HAND` for the main hand, `OFF` or `OFFHAND` for the off hand | BOTH |
| material | m, type, t, item, i, mat, types | Material or Mythic item filter using Mythic's item matcher | required |
| strict | exact, e | Uses the strict matching behavior of Mythic's `holding` condition | false |
| vanillaonly | vanilla | Rejects stacks that carry a recognized Mythic item type | false |

Filters support comma-separated material names, namespaced materials, Mythic item IDs, item
tags such as `#minecraft:logs`, and wildcard patterns such as `*_AXE`. `material` can also use
placeholders resolved for the current check.

With `strict=true`, a material filter does not match a Mythic-tagged stack through its base
material. Specific Mythic item filters use Mythic's native identity and similarity matching.
A renamed copy with the same Mythic item ID still matches, including with `strict=true`.
Item tag matching retains Mythic's native matcher behavior.

`vanillaonly=true` requires a stack without a recognized Mythic item type, even when its base
material matches the filter. An explicit `material=AIR` can check an empty hand. Wildcard
material matching selects item materials.

## Examples

Run a skill when the caster holds a placeable item in either hand.

```yaml
Skills:
- skill{s=PlaceableAction} ?inHand{material=STONE}
```

Check only the off hand using attribute aliases.

```yaml
Conditions:
- inHand{h=OFFHAND;i=TORCH} true
```

Match a Mythic item or an item tag in either hand.

```yaml
Skills:
- skill{s=RelicAction} ?inHand{material=AncientRelic;strict=true}
- skill{s=LogAction} ?inHand{material=#minecraft:logs}
```

Use `?@inHand` to evaluate each selected entity. The ordinary `?inHand` form evaluates the caster.

```yaml
Skills:
- message{m="You have a torch in your off hand."} @PlayersInRadius{r=5} ?@inHand{hand=OFF;material=TORCH}
```

## Aliases

The condition name is case-insensitive, so `inHand` and `inhand` are equivalent.
