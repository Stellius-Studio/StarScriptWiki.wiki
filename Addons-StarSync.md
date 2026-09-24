# StarSync

**StarSync is an entirely optional addon. StarScript works without it**, including native player-data saves and restores. Install StarSync only when you want its cross-server player synchronization or shared item catalog. It is installed separately and is not a required part of StarScript.

StarSync can run as a standalone plugin or a managed StarScript addon. Both offer the same player synchronization, commands and storage options. Its script mechanics are available with either variant when StarScript is installed and the integration is enabled.

Redis is required when using StarSync. MySQL is optional unless you use its SQL history, restore commands or SQL notification delivery. These are StarSync requirements, not requirements for StarScript's native player-data mechanics.

| Variant | Jar | Install In | Data Folder |
| --- | --- | --- | --- |
| Standalone | `StarSync-paper-<version>.jar` | `plugins/` | `plugins/StarSync/` |
| StarScript addon | `StarSync-starscript-<version>.jar` | `plugins/StarScript/addons/` | `plugins/StarScript/addons/StarSync/` |

Choose one variant per backend. A network can use both on different servers, provided StarSync versions, Minecraft data versions, and group settings match.

Velocity and BungeeCord still need their standalone StarSync proxy jars. Direct routing does not need a proxy addon.

## Install

1. Install compatible StarScript and MythicMobs builds on the backend.
2. Put the StarSync addon jar in `plugins/StarScript/addons/`, not directly in `plugins/`. Remove the standalone StarSync jar if replacing it.
3. Start once to generate defaults, then stop. Configure `network.yml`, `storage.yml`, and `server.yml` in the addon's data folder.
4. Follow the [network installation guide](https://github.com/Stellius-Studio/StarSync/blob/main/docs/operations.md), then start and run `/starsync diagnose`. The log should show the `StarSync` addon loading and `StarSync ready on <server-id>` after storage connects.

Unchanged example settings block player access. If both backend variants are installed, the addon reports a conflict and lets the standalone plugin start. Remove the duplicate before continuing.

Do not run HuskSync alongside either variant.

## Scripts and Commands

Set `integrations.starscript: true` in StarSync's `server.yml` to enable its mechanics and conditions. This is the default.

```yaml
TravelToSurvivalB:
  Conditions:
    - starsyncready true
    - starsynctransferring false
  Skills:
    - starsynctransfer{server=survival-b} @self
```

These hooks work in StarScript scripts and MythicMobs skills. They cover transfers, destination coordinates, saves, status variables, and conditions. See the [script reference](Addons-StarSync-Mechanics) for details.

Setting `integrations.starscript: false` turns off these hooks without disabling synchronization. The `/starsync` commands and `starsync.*` permissions work in both variants.

## Optional Item Catalog

StarScript defaults to `PlayerData.ItemStorage: native`, which stores full item data and works without StarSync. Opting into `reference` mode requires StarSync's shared item catalog. See [player-data item storage](Skills-PlayerData-ItemCatalog) for configuration and completion callbacks, and [StarSync's catalog guide](https://github.com/Stellius-Studio/StarSync/blob/main/docs/item-catalog.md) for its storage settings.

Existing reference saves still need their catalog records to restore. Switching future saves back to native mode does not make old references independent of StarSync.

## Switching Variants

1. Stop the backend cleanly and back up its StarSync data folder.
2. Move the entire folder, including `journal/`, to the new variant's data location.
3. Replace the jar. Keep the network ID, server ID, storage settings, group settings, worlds, and player files unchanged.
4. Restart and check `/starsync diagnose`.

Keep the existing Redis and MySQL data. Switching variants does not require a new character network or deletion of ownership records.

Stopping StarScript also stops the managed StarSync addon and disconnects its managed players. Use a full server restart for StarSync configuration or deployment changes. `/ss reload` reloads scripts, not StarSync storage.

## Other Plugins

A plugin that declares `depend: [StarSync]` requires the standalone variant. The managed addon does not satisfy that Bukkit dependency. Use standalone StarSync for custom player-data providers unless their documentation explicitly supports the managed addon.

## Build the Addon

Install JDK 21 and JDK 25, then run Gradle with JDK 21:

```shell
./gradlew build
```

On Windows, use `gradlew.bat`. The API jar in StarSync's [libs/](https://github.com/Stellius-Studio/StarSync/blob/main/libs/README.md) enables the addon build automatically. This does not install or enable it on a server. The build produces all four StarSync distributions in the root `build/libs/` directory. StarScript's API is only needed to compile the addon; it is not bundled into the output.

To use another StarScript API or plugin jar, pass `-PstarScriptJar=/path/to/StarScript-api.jar`. Without an API file or an explicit override, local builds produce only the standalone distributions. GitHub Actions requires the supplied API file so releases always include the addon.

Run the server on the Java version required by your Paper and StarScript builds.
