## Description

Fires when a player interacts with a block, air or an entity. Block and air interactions use
`PlayerInteractEvent`. Entity right-clicks use `PlayerInteractEntityEvent` and
`PlayerInteractAtEntityEvent`, with runtime event routing to handle each click once.

MythicCrucible registers its own interact trigger at `HIGHEST` priority. The universal options
control priority, cancellation handling and synchronous execution. See
[Universal trigger token options](Skills-Scripts#universal-trigger-token-options).

## Config

| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| action | | Comma-separated Bukkit action names such as `RIGHT_CLICK_BLOCK,LEFT_CLICK_AIR`. Entity right-clicks use `RIGHT_CLICK_ENTITY` | any |
| block | blocks, b | [Block matcher](Skills-Scripts#block-matcher-filters) for the clicked block | any |
| entity | entities | Comma-separated clicked entity types such as `ITEM_FRAME,GLOW_ITEM_FRAME`, namespaced types such as `minecraft:item_frame`, or `*` | any |
| hand | | `HAND` or `OFF_HAND` | any |
| mob | type | Filters a native MythicMobs interaction by Mythic mob ID | none |

A `block` filter requires a clicked block. An `entity` filter requires a clicked entity.
`mob` and `type` use the provider's native MythicMobs interaction event.

## Execution context

| Context | Value for vanilla interactions |
|---------|-------------------------------|
| `@caster` or `@self` | The player doing the clicking |
| `@target` | The clicked entity, or the clicked block's location |
| `@origin` | The clicked entity or block's location |
| `@trigger` | The player doing the clicking |
| Default inherited target | The player doing the clicking |
| `@targetedLocation` | The clicked entity or block's location |

A `skill{s=...}` call without its own targeter inherits the clicking player. Explicit targeters
select their own targets, including through nested metaskill calls. Air interactions use the
player's location as origin and have no clicked subject for `@target`.

Native MythicMobs bindings such as `~onInteract{mob=Shopkeeper}` retain the interacting mob as
caster, use that mob as the clicked target and origin, and use the clicking player as trigger
and default inherited target. The older `~onInteractEntity` trigger retains its clicked-entity
default target.

## Skill Variables

| Variable | Description |
|----------|-------------|
| `event-action` | The Bukkit action name, or `RIGHT_CLICK_ENTITY` for entity right-clicks |
| `event-hand` | `HAND` or `OFF_HAND`, or an empty string when no hand applies |
| `event-item` | Material used for the interaction, or `AIR` for an empty hand |
| `event-amount` | Stack size in the event's hand for a vanilla interaction, or `0` for an empty hand |
| `event-block` | The clicked block's material name, for block interactions |
| `event-entity` | The clicked entity's type name, for vanilla entity interactions |

## Examples

```yaml
campfire_interact:
  Hidden: true
  Trigger: ~onInteract{action=RIGHT_CLICK_BLOCK;block=#minecraft:campfires;hand=HAND}
  Skills:
  - particle{p=SOUL_FIRE_FLAME;a=5} @target
  - message{m="You clicked a campfire."} @trigger
  - skill{s=CampfirePlayerReward}

frame_interact:
  Hidden: true
  Trigger: ~onInteract{entity=ITEM_FRAME,GLOW_ITEM_FRAME;hand=HAND}
  Skills:
  - getentitynbt{all=true;var=frameSNBT} @target
  - message{m="You clicked an item frame."} @trigger

CampfirePlayerReward:
  Hidden: true
  Skills:
  - message{m="The reward skill inherited you as its target."}
```

`CampfirePlayerReward` receives the clicking player through normal target inheritance.

## Opt-in click modes

`clickmode` defaults to the ordinary interaction rules above. Use `clickmode=skript` for first-click-per-player tracking within a tick and hand cancellation propagation. Use `clickmode=denizen` to observe the individual Bukkit interaction callbacks and capture clicked and adjacent locations. These modes omit physical-interaction events.

| Attribute | Description | Default |
| --- | --- | --- |
| clickmode | `skript` or `denizen` to opt into the respective click semantics. | Ordinary interaction |
| helditem | Bukkit material filter for the item in the participating hand. Applies in either click mode. | Any |
| clickcancel | In `denizen` mode, `active` selects active clicks, `cancelled` selects cancelled clicks, or `any` accepts both. Use the universal cancellation options if another listener has already cancelled an event. | `active` |

Right-clicks on entities (`action=RIGHT_CLICK_ENTITY`) in either mode add `event-click-item`, `event-entity-name` and `event-entity-uuid`. `denizen` mode also adds `event-click-cancelled`, the lowercase item name on block or air clicks, and `event-click-hand` (`mainhand` or `offhand`) on entity clicks.

For block and entity clicks in `denizen` mode, the `event-click-location-` prefix exposes `x`, `y`, `z`, `block-x`, `block-y`, `block-z` and `world`. Block interactions also expose those fields under `event-click-relative-` for the adjacent block on the clicked face.
