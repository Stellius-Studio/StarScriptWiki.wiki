## Description
A complete six-row menu combining enchanting and anvil repairs. This is a standalone example,
not part of the plugin's bundled scripts. It uses vanilla items and needs no custom item pack.

## Installation
1. Download [artisan-workshop.yml](examples/artisan-workshop.yml) and copy it to
   `plugins/StarScript/scripts/artisan-workshop.yml` on a server running a build with item rules
   and anvil `Repair` support.
2. Reload StarScript or restart the server.
3. Grant `starscript.example.artisanworkshop` to the player and run `/artisanworkshop` in game.

## Enchanting
Place one unenchanted item and lapis in the top station, then select an available offer.
A successful enchant costs the displayed XP and one lapis. StarScript then writes the string
PDC value `starscript:workshop=enchanted` onto the enchanted item.

When MythicEnchants' custom table is enabled, its API supplies the offers, reagent pools,
power calculation, and enchant application. Place the player near the power blocks configured
in MythicEnchants. Available offers depend on that plugin's item, reagent, and enchant settings;
this example does not manufacture offers if its configuration supplies none. Without its custom
table, the existing StarScript fallback applies. `Power` is intentionally omitted to use the
location-based power calculation.

To use a MythicEnchants custom reagent, change `ReagentRule` to its item token, such as
`Crucible:EnchantingCrystal`, using an item actually configured in your server's reagent pool.
Append `{consume=false}` to keep that reagent instead of consuming it. StarScript's extra rules
do not register new MythicEnchants reagent definitions.

## Anvil
Place a damaged diamond pickaxe in the lower input slot. Choose either reagent:

| Reagent | Cost per repair step |
|---------|----------------------|
| Iron ingot | One ingot and one XP level. |
| Single iron pickaxe | Ten remaining durability and one XP level; the reagent pickaxe is kept. |

Click the result preview to add 150-200 remaining durability, capped at full. Shift-click repeats
up to 64 steps until the target is full or the available costs run out. The repaired target stays
in its input slot; take it from there. The reusable pickaxe stops qualifying below ten durability.
No vanilla anvil fallback is enabled for this example.

For custom targets and reagents, replace the recipe tokens with your existing `Crucible:`,
`Nexo:`, or `ItemsAdder:` IDs. There are no placeholder custom IDs in the runnable file.

## See Also
- [Stellius Forge](Examples-StelliusForge): complete custom-item, mob-loot, campfire, repair, and enchanting pack.
- [Item Rules](Skills-Menus-ItemRules)
- [Functional Archetypes](Skills-Menus-Archetypes)
- [Menus](Skills-Menus)
