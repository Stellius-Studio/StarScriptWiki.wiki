## Description
Controls cooking progress, duration and pause state for selected slots of a normal
or soul campfire. Supplying `input` and `output` also defines a custom recipe on
that campfire, using StarScript's shared item matcher and item resolver.

The target is a campfire block in an already loaded chunk. All times are in ticks.

Paper uses native per-slot cooking controls. Spigot stores paused slot progress on the campfire
and restores it across chunk unload/restart. While paused, StarScript keeps a separate saved
duration, so use this mechanic's reported values instead of another plugin's raw cooking-total
read. The same `operation` and slot syntax works on both platforms.
See [Paper and Spigot](Paper-and-Spigot#other-mechanic-details).

The custom recipe `output` accepts `*N` to set the items produced per cooked input,
for example `output=COOKED_BEEF*2`. The cooking event and resulting drop retain that count.

## Attributes

| Attribute | Aliases | Description | Default |
|-----------|---------|-------------|---------|
| operation | action, mode | `set`, `add`, `pause`, `resume`, `finish`, `clearrecipe`, or `get` / `read`. | `set` |
| slots | slot | Zero-based slots `0` to `3`. Accepts a single slot, inclusive ranges, comma-separated combinations, `all`, or `*`. | `all` |
| time | progress, ticks | Elapsed cooking ticks. `set` replaces progress; `add` applies a signed offset. | unchanged |
| total | duration | Required cooking duration, at least `1`. This is an absolute replacement for both `set` and `add`. Also sets the duration for a newly defined recipe. | unchanged; `600` when defining a recipe |
| input | ingredient | Ingredient matcher. With `output`, defines the custom recipe's input. By itself, filters which occupied slots a timer/pause action affects. | no filter |
| output | result | Output item token. Requires `input` and `operation=set`. | no custom recipe change |
| var | variable | Prefix for result variables, populated after any successful operation. | `campfire` |

All attributes except `var` support placeholders resolved at cast time.

## Operations

- `set` and `add` require at least one of `time` or `total`, unless `set` defines a
  recipe using both `input` and `output`. Timer edits skip empty slots.
  Elapsed progress is clamped between zero and the resulting total duration. `set`
  rejects negative input; `add` accepts negative offsets.
- `pause` and `resume` change the cooking flag for every selected slot, including
  empty slots. A paused slot stays paused when a new item is inserted.
- `finish` moves occupied slots to their total duration and resumes them. Vanilla
  produces the recipe result on its next eligible lit cooking tick. The mechanic
  does not light the campfire or bypass recipe result events.
- `get` / `read` only report current state.
- `clearrecipe` removes the targeted campfire's custom recipe. It preserves items,
  timers and pause flags; pending items will finish using their vanilla recipe, or
  return the original item if no vanilla recipe exists.

Setting progress or duration preserves the slot's pause state. A `set`, `add` or
`finish` operation with no occupied matching slots fails without changing the block,
unless that call successfully defines a recipe.
Invalid selection or timing data is rejected before any selected slot is committed.

## Custom recipes

Both item fields accept vanilla materials or namespaced materials, `MythicItem:id`,
`Crucible:id`, `Nexo:id`, and `ItemsAdder:namespace:id`. Custom tokens require their
provider plugin and a defined item ID. Inputs use provider ID matching and the same
meta/PDC predicates as [menu item rules](Skills-Menus-ItemRules), including numeric
ranges. Outputs use the shared item resolver and preserve custom item data.

- One custom recipe is stored on each targeted campfire. Setting another replaces
  it. Recipes persist through chunk unloads, script reloads and server restarts.
- A recipe applies to all four slots and future insertions on that block. `slots`
  restricts the current timer edits, not the stored recipe. Empty campfires can be
  configured before players insert anything.
- Right-clicking with a matching item places one item in the first empty slot,
  including items whose base material has no vanilla campfire recipe. Both hands
  are supported. Survival consumes one ingredient; creative preserves the held
  stack. Sneaking, spectator mode and denied interactions do not use this
  custom insertion path.
- Nonmatching items retain their normal vanilla behavior. A plain vanilla matcher
  follows the shared matcher's material rules; use a provider-prefixed ID when the
  recipe should require a particular custom item.
- The stored recipe duration applies to new insertions. Defining the recipe also
  updates matching occupied slots within `slots`, preserving progress unless `time`
  is supplied. Later timer-only edits affect current items without changing the
  recipe's stored duration.
- Ingredient fields are matching predicates. Campfire recipes consume one inserted
  item; GUI-only `consume=false` and use-cost edits are rejected. Use `output` for
  the resulting item data. `output=input{meta.damage=0}`, for example, preserves the
  inserted item's other data while clearing its damage.
- Placeholders in the recipe definition resolve when the mechanic is cast. The
  stored output token resolves against each ingredient when it finishes cooking.
- Custom insertion fires `CampfireStartEvent`, allowing other plugins to adjust its
  duration. Vanilla handles ticking and fires `BlockCookEvent` for completion;
  StarScript supplies the custom result early so later listeners can modify or
  cancel it. If an output cannot resolve, cooking is cancelled and the ingredient
  remains in its slot.

These are block-local recipes. For a global vanilla recipe, see
[`registercookingrecipe`](Skills-Mechanics-registercookingrecipe).

## Variables

With `var=cook`, each selected slot writes:

| Variable | Value |
|----------|-------|
| `<skill.var.cook>` | Comma-separated summary, such as `0=120/600,1=0/0`. |
| `<skill.var.cook_0_time>` | Elapsed ticks for slot `0`. |
| `<skill.var.cook_0_total>` | Total duration for slot `0`. |
| `<skill.var.cook_0_paused>` | `true` if slot `0` is paused, otherwise `false`. |
| `<skill.var.cook_input>` | Stored custom recipe input, or an empty string. |
| `<skill.var.cook_output>` | Stored custom recipe output, or an empty string. |
| `<skill.var.cook_duration>` | Stored custom recipe duration in ticks, or an empty string. |

Replace `0` with another selected slot number to read that slot.

## Examples

### Full example using the clicked campfire

Save this as `plugins/StarScript/scripts/campfire-targetedlocation.yml`, then run
`/starscript reload`. A [copyable YAML file](examples/campfire-targetedlocation.yml)
is also available. This example uses vanilla items, so no custom item definitions
are needed.

```yaml
TargetedIronCampfire:
  Skills:
  - campfirecook{input=RAW_IRON;output=IRON_INGOT;total=200} @TargetedLocation ~onInteract{action=RIGHT_CLICK_BLOCK;block=CAMPFIRE,SOUL_CAMPFIRE;hand=HAND;ignorecancelled=true}
```

1. Place and light a normal or soul campfire.
2. Hold raw iron in your main hand and right-click the campfire without sneaking.
3. The interaction configures that campfire and inserts one raw iron into an empty
   slot. Each inserted ingredient cooks into one iron ingot after `200` cooking
   ticks, about ten seconds at normal server speed.
4. Collect the dropped ingot. Further matching ingredients use the same stored recipe.

[`~onInteract`](Skills-Triggers-interact) supplies the clicked block as a location
target. `@TargetedLocation` reuses that target, so no world name or coordinates are
needed. `hand=HAND` runs the setup from main-hand interactions, and
`ignorecancelled=true` skips interactions already cancelled by another listener.
Leave `cancel` unset so ingredient insertion can proceed.

The recipe persists on the block. This example reapplies it on each matching
right-click, replacing any other custom recipe previously assigned to that campfire.
Cooking and item drops happen automatically after insertion, without another trigger.

For custom items, replace the script above with this alternative and use item IDs
that exist in your provider configurations. This version requires MythicCrucible
and Nexo:

```yaml
TargetedCustomCampfire:
  Skills:
  - campfirecook{input=Crucible:raw_meat;output=Nexo:grilled_meat;total=100} @TargetedLocation ~onInteract{action=RIGHT_CLICK_BLOCK;block=CAMPFIRE,SOUL_CAMPFIRE;hand=HAND;ignorecancelled=true}
```

For ItemsAdder, the same fields accept tokens such as
`input=ItemsAdder:foods:raw_skewer;output=ItemsAdder:foods:grilled_skewer`.
Use one recipe-setup example for these interactions; each campfire stores one custom
recipe at a time.

### Examples using explicit coordinates

```yaml
ConfigureCustomCampfire:
  Skills:
  - campfirecook{input=Crucible:raw_meat;output=Nexo:grilled_meat;total=100} @Location{world=world;x=102;y=64;z=200}

ConfigureItemsAdderCampfire:
  Skills:
  - campfirecook{input=ItemsAdder:foods:raw_skewer;output=ItemsAdder:foods:grilled_skewer;total=200} @Location{world=world;x=102;y=64;z=200}

ConfigureIronCampfire:
  Skills:
  - campfirecook{input=RAW_IRON;output=IRON_INGOT;total=200} @Location{world=world;x=102;y=64;z=200}

RequireIngredientQuality:
  Skills:
  - campfirecook{input=Crucible:raw_meat{pdc.int.starscript:quality=1-3};output=Nexo:grilled_meat;total=100} @Location{world=world;x=102;y=64;z=200}

PauseOnlyBeef:
  Skills:
  - campfirecook{operation=pause;input=BEEF} @Location{world=world;x=102;y=64;z=200}

RemoveCustomCampfireRecipe:
  Skills:
  - campfirecook{operation=clearrecipe} @Location{world=world;x=102;y=64;z=200}
```

```yaml
SpeedUpCampfire:
  Skills:
  - campfirecook{operation=add;slots=all;time=100} @Location{world=world;x=102;y=64;z=200}

PauseCampfire:
  Skills:
  - campfirecook{operation=pause;slots=0-3} @Location{world=world;x=102;y=64;z=200}

ResumeCampfire:
  Skills:
  - campfirecook{operation=resume;slots=all} @Location{world=world;x=102;y=64;z=200}

FinishTwoSlots:
  Skills:
  - campfirecook{operation=finish;slots=0,2} @Location{world=world;x=102;y=64;z=200}

InspectCampfire:
  Skills:
  - campfirecook{operation=get;slots=0;var=cook} @Location{world=world;x=102;y=64;z=200}
  - consolemessage{message="Cooked <skill.var.cook_0_time>/<skill.var.cook_0_total> ticks"}
```

## Aliases

- [x] campfirecooking

## See Also

- [`setblockstate`](Skills-Mechanics-setblockstate)
- [`registercookingrecipe`](Skills-Mechanics-registercookingrecipe)
- [Menu item rules](Skills-Menus-ItemRules)
- [Paper campfire API](https://jd.papermc.io/paper/1.21.11/org/bukkit/block/Campfire.html)
- [Paper block-cook event](https://jd.papermc.io/paper/1.21.11/org/bukkit/event/block/BlockCookEvent.html)
