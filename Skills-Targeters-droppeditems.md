## Description
Targets the dropped **item entities** created by the enclosing
[`dropslot`](Skills-Mechanics-dropslot) `onDrop=METASKILL` callback. If several slots were
dropped, this selects all of their successfully spawned items.

The callback is cast by the original caster. `@self` still targets that caster; entity
mechanics without a targeter inherit the dropped items by default. Use `@droppeditems`
to explicitly select the drop's items, including inside nested skills called with other targets.

The context follows the callback through delays and nested meta-skills. The targeter skips
items that are no longer valid, such as items already picked up or merged away. Nested
`dropslot` callbacks get their own item sets; the outer callback retains its original set.

Outside a `dropslot` on-drop callback or its nested skills, this targeter selects nothing.

### MythicMobs compatibility
`@droppeditems` and `@droppeditem` register directly with MythicMobs while StarScript is
installed. They work in normal MythicMobs meta-skills under `plugins/MythicMobs/Skills/`
and in MythicMobs packs, as well as StarScript scripts. No StarScript script wrapper is required.

For example, put this in `plugins/MythicMobs/Skills/DropSkills.yml` and call `DropTargetHotbar`
with a player as the inherited target:

```yaml
DropTargetHotbar:
  Skills:
  - dropslot{slots=0-8;inv=main;onDrop=MythicDropEffects}

MythicDropEffects:
  Skills:
  - setglowing{g=true} @droppeditems
  - velocity{y=0.4}
```

Both effect lines act on the dropped items. The original MythicMobs caster remains the caster
of `MythicDropEffects`, even when another player's inventory supplied the items.


## Attributes
None.


## Examples
```yaml
DropAndGlow:
  Skills:
  - dropslot{slots=0-8;inv=main;onDrop=GlowDrops} @self

GlowDrops:
  Skills:
  - setglowing{g=true} @droppeditems
  - message{m="Your dropped items are glowing."} @self
```

```yaml
# A nested skill can select the dropped items even when called on the caster.
GlowDrops:
  Skills:
  - skill{s=LaunchDrops} @self

LaunchDrops:
  Skills:
  - velocity{y=0.4} @droppeditems
```


## Aliases
`droppeditem`


## See Also
- [dropslot](Skills-Mechanics-dropslot): drops inventory slots and invokes the callback.
- [Targeters](Skills-Targeters): built-in and custom targeters.
