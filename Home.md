What is StarScript?
-------------------

StarScript is "Skript for the Mythic ecosystem": write server-side, event-driven scripts using
the exact same YAML syntax MythicMobs itself uses for mob configs. A StarScript script is a real
registered MythicMobs skill under the hood, so it gets every mechanic, condition, and targeter
MythicMobs (and any installed MythicMobs addon) provides. StarScript only adds new
mechanics/conditions/triggers for genuine gaps versus what Skript scripts can do that MythicMobs
alone couldn't.

StarScript requires **MythicMobs 5.13.0 or newer**. See [Quickstart](Quickstart) for installation.

As a brief summary, StarScript allows you to:

-   **Event-driven scripts**:
    React to a broad catalog of Bukkit/Paper events via `~onX{config}` trigger tokens, or react to
    any MythicMobs-native trigger directly, using the exact same `Skills:`/`Conditions:`/targeter
    syntax as a mob config.

<!-- -->

-   **Custom mechanics**:
    Ban/kick/pardon players, toggle the whitelist/PvP, load/save/resize worlds, control
    species-specific mob animation states (Panda, Goat, Allay, Warden), recolor/reglint items,
    control server-list visibility, and persist data (key-value storage, JSON, YAML files),
    none of which MythicMobs has a built-in mechanic for.

<!-- -->

-   **Custom conditions**:
    Text-pattern matching (contains/regex/starts-with/ends-with), CSV-list boolean logic
    (any/all), and a broad set of entity/item/block/player state checks (mirroring Skript's own
    condition set) that MythicMobs' built-in conditions didn't cover.

<!-- -->

-   **Script-defined commands & placeholders**:
    Register real `/commands` that run a script's `Skills:`, and expose script-computed values as
    `<script.KEY>` placeholders (also mirrored to PlaceholderAPI).

Getting Started
-----

-   [Quickstart](Quickstart): install StarScript and write your first script in 5 minutes.
-   [Free and Premium](Free-and-Premium): unlimited scripts in both editions, with Web, Geyser, Java/JavaScript tools and automatic reloading in Premium.
-   [Automatic Reloading](Auto-Reload): reload scripts and MythicMobs YAML files when you save changes (StarScript Premium).
-   [Development Tools](Development-Tools): generate starter scripts, search loaded definitions, inspect direct skill calls and profile execution (StarScript Premium).
-   [Web Editor](Web-Editor): edit and create YAML scripts in the Premium panel, or connect an external panel through the [Editor API](Editor-API) on either edition.
-   [Visual Graphs](Visual-Graphs): build scripts and reusable skills with connected nodes in Premium Studio.
-   [Scenario Lab](Scenario-Lab): simulate scripts and combat, inspect the results and add optional checks (Premium).
-   [Particle Skill Preview](Particle-Skill-Preview): play captured particle skills alongside models, including colors, geometry and image masks (Premium, 1.1.6.0+).
-   [Studio Creators](Studio-Creators): design MOTDs, heads, banners and display entities with draft previews (Premium, 1.1.7.0+).
-   [Model Studio](Model-Studio): edit Model Engine blueprints, set emissive textures and preview the glow (Premium).
-   [Script Profiler](Script-Profiler): inspect aggregate and per-script timings, component hotspots, call trees, flame graphs and sampled Java stacks (Premium).
-   [Live Debugging](Live-Debug): follow skill calls and resolved variable values in Studio, including supported MythicEnchants, Crucible and RPG execution (Premium).
-   [Skill Snapshots](Skill-Snapshots): log variables, observed conditions and effect state around a script or MythicMobs skill cast (StarScript Premium).
-   [Paper and Spigot](Paper-and-Spigot): platform differences, trigger timing, recipe limits and common gotchas.
-   [Optional Biome Datapack](Biomes-Datapack): export real biome profiles with configurable version overlays.
-   [Scripts](Skills-Scripts): how a script file is structured.
-   [Pack Scripts](Skills-PackScripts): ship scripts/targeters/triggers/extensions inside a MythicMobs pack instead of StarScript's own data folder.
-   [Triggers](Skills-Triggers): the full trigger catalog (`~onX` tokens).
-   [Reload Triggers](Skills-Triggers-reload): run a script after MythicMobs, Crucible, MythicEnchants or MythicRPG reloads (both editions).
-   [MythicCrucible](Integrations-MythicCrucible): crafting and furniture triggers, item tokens, and compatibility with legacy and refactored APIs.
-   [Compound Triggers](Skills-CompoundTriggers): combine triggers into one named `~onName` in either edition.
-   [Mechanics](Skills-Mechanics): StarScript's custom mechanics.
-   [Advanced Mechanics](Advanced-Mechanics): detailed collections, Java method calls, object creation, fields, Java conditions and inline JavaScript guides with worked examples.
-   [Conditions](Skills-Conditions): StarScript's custom conditions.
-   [Targeters](Skills-Targeters): StarScript's custom targeters.
-   [Particle Geometry](Skills-Targeters-geometry): sixteen named shapes using MythicMobs' native particle mechanic (both editions, 1.1.5.0+).
-   [Black/White Image Maps](Skills-Targeters-imagemap): cached local image masks, thresholding and point sampling (both editions, 1.1.5.0+).
-   [Menus](Skills-Menus): GUI scripts: the `Menu:` schema, functional archetypes (furnace/anvil/workbench/...), and augments.
-   [Extension Scripting](Skills-extensions): write your own mechanics/conditions/targeters in Java or JavaScript, or call Java directly from a script (Premium).
-   [Placeholders](Skills-Placeholders): StarScript's placeholders.
-   [MetaKeywords](Skills-MetaKeywords): chain `.uppercase`/`.sort`/`.add{amount=}`-style transforms onto any placeholder.
-   [Addon API](AddonAPI): for plugin developers: register your own mechanics/conditions/targeters/triggers/placeholders into StarScript from another plugin.
-   [StarSync](Addons-StarSync): an entirely optional addon for cross-server player synchronization and shared item storage. StarScript works without it.
-   [Player-data item storage](Skills-PlayerData-ItemCatalog): native saves and optional StarSync catalog references, with completion callbacks.
-   [GeoRouter](Addons-GeoRouter): official addon: GeoIP-based player routing at the proxy, exposed to scripts as placeholders/conditions/mechanics.
-   [Web](Addons-Web): built-in HTTP requests, JSON, WebSockets and file hosting (StarScript Premium).
-   [Geyser](Addons-Geyser): built-in Premium support for Bedrock player conditions, native forms, response triggers, emotes and client effects through Geyser and Floodgate.
