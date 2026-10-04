## Description
Registers a custom recipe for physical brewing stands. Paper uses a native `PotionMix`;
Spigot uses StarScript's custom brewing controller. StarScript's `Brewing:` GUI regions can
also find these mixes through their registered-recipe fallback, after checking their own
`Recipes:` entries. You do not need to duplicate a registered mix just for that fallback.

## Paper and Spigot

On Spigot, normal clicks, right-clicks and shift-clicks support registered custom inputs.
Dragging or hopper insertion can still be rejected by the server's native slot rules. A
custom-only cycle lasts 400 ticks, uses blaze powder, and fires fuel/brew events. Inputs that
also match a native recipe use the native fuel/timer cycle with custom results applied at brewing.

Spigot saves the custom countdown and inputs so a paid cycle can resume after chunk unload or
restart once the recipe is registered again. The visible progress bar can reset for non-vanilla
ingredients while that countdown continues. Programmatically placed stands may take up to
100 ticks to be discovered. Re-register custom recipes at startup; changing/removing a recipe
or its inputs can invalidate a pending cycle.

On Minecraft 26.3, custom-only Spigot cycles and virtual menus do not use the native
world-dependent brewing-fuel providers or native start-event timing. Virtual fallback recipes
keep a 400-tick base. See [Paper and Spigot: brewing](Paper-and-Spigot#brewing).

Re-registering the same `id` replaces that custom mix on either platform. For removal,
[removerecipe](Skills-Mechanics-removerecipe) handles StarScript's Spigot mixes but does not
remove Paper's native `PotionMix` entries.


`result` accepts an optional `*N` output count, for example `result=IRON_INGOT*4`.
Without a suffix, the resolved item's original stack size is retained. The registered recipe
result carries this count into recipe previews and crafting.

## Attributes
| Attribute   | Aliases | Description                                    | Default |
|-------------|---------|------------------------------------------------------|---------|
| id          |         | The recipe's namespaced key                             | none (required) |
| result      |         | The output item token (goes into the 3 bottle slots)     | none (required) |
| ingredient  |         | The top-slot ingredient item token                       | none (required) |
| input       |         | The bottle-slot input item token                         | none (required) |


## Examples
```yaml
Skills:
- registerbrewingrecipe{id=myplugin:brew_glow_diamond;result=DIAMOND;ingredient=GLOWSTONE_DUST;input=POTATO}
```


## Aliases
None.
