# Free and Premium

**StarScript Free and Premium both support unlimited scripts.** You can put as many scripts
as you need in StarScript's `scripts/` folder or in MythicMobs packs.

Premium adds built-in Web and Geyser support, Java and JavaScript extensions,
direct Java calls from YAML, inline JavaScript, and automatic reloading of
scripts and MythicMobs files. It also adds script templates, source search, reference
reports, profiling, live skill/variable debugging and skill snapshot logs. Both editions include compound triggers,
custom YAML targeters, built-in triggers and targeters, commands, menus, storage,
functions and collections.

## Feature comparison

| Feature | Free | Premium |
|---------|------|---------|
| Number of loaded scripts | Unlimited | Unlimited |
| [Built-in event triggers](Skills-Triggers) | Included | Included |
| [Plugin reload trigger](Skills-Triggers-reload) with `source` selection | Included | Included |
| [Compound triggers](Skills-CompoundTriggers) defined in YAML | Included | Included |
| [Script commands](Skills-CustomCommands) and [YAML placeholders](Skills-Placeholders) | Included | Included |
| [Menus and custom recipes](Skills-Menus) | Included | Included |
| [Persistent storage](Skills-Mechanics-setstorage) and built-in data tools | Included | Included |
| [Persistent workflows and quests](Workflows): YAML definitions, saved progress and deadlines | Included | Included |
| [Workflow stage graph and Studio run inspector](Workflows#premium-studio-tools) | Unavailable | Included |
| [Functions and return values](Skills-Functions), [collections](Skills-Mechanics-collection) | Included | Included |
| [Built-in targeters](Skills-Targeters#built-in-targeters) and aliases | Included | Included |
| [Geometry shapes](Skills-Targeters-geometry) and [black/white image maps](Skills-Targeters-imagemap), 1.1.5.0+ | Included | Included |
| [Custom targeters defined in YAML](Skills-Targeters#defining-your-own-targeter) | Included | Included |
| [Scripts inside MythicMobs packs](Skills-PackScripts) | Included | Included |
| [Addon API and managed addons](AddonAPI) | Included | Included |
| [Web: HTTP, JSON, WebSockets and file hosting](Addons-Web) | Unavailable | Included |
| [Geyser and Floodgate support](Addons-Geyser) | Unavailable | Included |
| Java source extensions (`.java`) | Unavailable | Included |
| Precompiled extensions (`.class` and `.jar` files in `scripts/extensions/`) | Unavailable | Included |
| JavaScript extension files (`.js`) | Unavailable | Included |
| Extension-defined mechanics, conditions, targeters and `<script.ext.NAME>` placeholders | Unavailable | Included |
| Java reflection: `javainvoke`, `javanew`, `javafield`, `javacheck` | Unavailable | Included |
| Inline JavaScript with `jseval` | Unavailable | Included |
| [Automatic script and MythicMobs reloading](Auto-Reload) | Unavailable | Included |
| [Starter-file generation](Development-Tools#create-a-starter-file) with `/ss create` | Unavailable | Included |
| [Loaded script search](Development-Tools#find-a-definition) with `/ss find` | Unavailable | Included |
| [Direct skill reference reports](Development-Tools#check-direct-skill-references) with `/ss refs` | Unavailable | Included |
| [Script and component profiling](Script-Profiler), in commands or through the API | Unavailable | Included |
| [Editor API](Editor-API) for remote script reading, creation, editing, validation and reload | Included | Included |
| [Built-in Studio panel](Web-Editor) | Unavailable | Included |
| [Visual scripting graphs](Visual-Graphs) in the normal editor | Unavailable | Included |
| [Scenario Lab](Scenario-Lab): script and combat simulations, optional checks, replay and test reports | Unavailable | Included |
| [Particle skill preview](Particle-Skill-Preview): captured sprites, geometry/image masks, model synchronization and GIFs, 1.1.6.0+ | Unavailable | Included |
| [Studio creators](Studio-Creators): MOTDs, heads, banners and display entities, 1.1.7.0+ | Unavailable | Included |
| [One-use Studio login links](Web-Editor#commands-and-private-login-links) with `/ss editor` | Unavailable | Included |
| [Live skill calls and resolved variable values](Live-Debug) | Unavailable | Included |
| [Script and Mythic skill snapshots](Skill-Snapshots) with `/ss snapshot` | Unavailable | Included |
| [Manual validation, tracing and testing](Skills-Commands) | Included | Included |

Server version, platform, configuration and dependency requirements still apply in both
editions. For example, a mechanic that requires PacketEvents still needs PacketEvents
installed. See [Paper and Spigot](Paper-and-Spigot) for platform differences.

## Compound triggers and custom targeters

[Compound triggers](Skills-CompoundTriggers) in all four modes and
[custom YAML targeters](Skills-Targeters#defining-your-own-targeter) are available in both
editions, including definitions in MythicMobs packs. They use `scripts/triggers/` and
`scripts/targeters/` and are independent of `Extensions.Enabled`.

The underlying triggers, targeters and conditions still need their own dependencies.
For example, combining Geyser triggers into a compound trigger still requires the
Premium Geyser integration.

## What Premium adds

### Web and Geyser

[Web support](Addons-Web) includes HTTP requests, downloads, JSON tools, WebSocket clients,
incoming routes and file/resource-pack hosting. [Geyser support](Addons-Geyser) adds Bedrock
player data, conditions, forms, response triggers and client effects through Geyser/Floodgate.
Both are built into the Premium JAR. No separate StarScript addon JAR is needed.

`Web.Enabled` and `Geyser.Enabled` in StarScript's `config.yml` can disable these integrations
on Premium. They default to `true`; the incoming HTTP listener remains off by default.
Restart after changing these switches. `Extensions.Enabled` does not control either feature.
Free does not register or start either integration, even when their switches are enabled.

See [Configuration and generated files](#configuration-and-generated-files) for the files
created on startup, or [Upgrading from the Web or Geyser addon](#upgrading-from-the-web-or-geyser-addon)
if you already use either addon.

### Automatic reloading

[Automatic reloading](Auto-Reload) watches YAML files and reloads after you save changes.
The `scripts` target watches StarScript's script folder; the optional `mythic` target watches
MythicMobs' folder and runs a full MythicMobs reload, which also reloads StarScript scripts.

Both targets require **StarScript Premium**. The feature is off by default and is enabled
through `DevAutoReload` in `config.yml`. Free logs a warning and does not start watching,
even with `Enabled: true`. `Extensions.Enabled` does not control automatic reloading.
Manual `/ss reload` and MythicMobs reloads remain available in both StarScript editions.

### Development tools

[Development tools](Development-Tools) add `/ss create` for starter YAML files,
`/ss find` for searching loaded definitions, `/ss refs` for direct skill calls and
known callers, and `/ss profile` for aggregate/per-script timings and component hotspots.
The [profiler panel](Script-Profiler) adds call trees, flame graphs and sampled Java stacks.
[Live debugging](Live-Debug) follows skill calls and the values returned by supported
placeholders and StarScript variable reads. It includes supported direct execution from
installed MythicEnchants, Crucible and RPG providers as well as named Mythic skills.
[Skill snapshots](Skill-Snapshots) add `/ss snapshot` to record variables, observed
condition results, targets and exposed effect state for a StarScript or MythicMobs cast.

These tools require StarScript Premium and `starscript.admin`. `Extensions.Enabled`
does not control them. Existing validation, single-cast tracing and manual testing
remain available on Free.

### Web editor and external panels

Premium's [visual graph editor](Visual-Graphs) opens from the **YAML / Visual graph**
toggle in Studio's editor. Both views edit the same draft and use the same **Save**
and **Reload** actions. Set `LocalEditor.VisualGraphs: false` to hide the toggle.

[Scenario Lab](Scenario-Lab) is under **Diagnostics > Debugging > Scenario Lab**.
Attach your scripts, set starting values for players and mobs, then run a repeatable
simulation. Results show calculated damage, movement, variables and other supported
effects. Assertions are optional checks on those results. You can replay a run,
compare reports and export JSON or JUnit reports for automated tests.

Scenario Lab requires `ScenarioLab.Enabled` and read plus debug access. Live capture
and editor write access are not required. Use a live test server for operations
the simulator cannot reproduce.

The [Studio panel](Web-Editor) is bundled with Premium and enabled through `LocalEditor`.
It starts only when an administrator runs `/ss editor` or `/ss editor start`, then shuts
down after inactivity. Premium's `LocalEditor` settings control idle shutdown, login-link
expiry, session lifetime and session limits. One-use links open private sessions; unsaved
edits have local browser recovery copies after a disconnect or expired session.
Suggestions are filtered to installed, enabled providers and show component attributes,
types and shared options. Live debugging requires Premium and `LiveDebug.Enabled`;
value capture additionally requires `LiveDebug.AllowValues` and explicit opt-in per capture.
The [Editor API](Editor-API) is available in both editions through `EditorAPI`; external
panels can read, create, validate and save YAML scripts, then reload explicitly. Detailed
profiling remains Premium regardless of which panel calls the API. Saving and reloading
are separate actions. This API is independent of the Premium Web scripting integration.

### Extension scripting

[Extension Scripting](Skills-extensions) lets you add your own mechanics, conditions,
targeters and placeholders by placing Java or JavaScript files in `scripts/extensions/`.
You can compile Java source on the server, use precompiled classes or JARs, or load
JavaScript files. Extension bundles can also be included in MythicMobs packs.

Free detects extension bundles and reports that they require Premium, but does not load
them. On Premium, `Extensions.Enabled` in `config.yml` controls whether bundles load.

### Java and JavaScript inside YAML

These tools let a YAML script work directly with Java APIs or run JavaScript:

| Tool | What it does |
|------|--------------|
| [`javainvoke`](Skills-Mechanics-javainvoke) | Calls a Java method. |
| [`javanew`](Skills-Mechanics-javanew) | Creates a Java object. |
| [`javafield`](Skills-Mechanics-javafield) | Reads or writes a Java field. |
| [`javacheck`](Skills-Conditions-javacheck) | Tests the result of a Java call as a condition. |
| [`jseval`](Skills-Mechanics-jseval) | Runs inline JavaScript. |

All five require the StarScript Premium JAR, even when used in an ordinary YAML script
with no extension files. `Extensions.Enabled` only controls bundle loading; it does not
enable these tools on Free or disable them on Premium.

Start with [Java basics and argument syntax](Advanced-Java) for examples. Collections and
functions remain available on Free without using these Java tools.

## Addons and extensions

The [Addon API](AddonAPI) is available in both editions. Other plugins can register
StarScript features through it, and both editions can load managed addons from
`plugins/StarScript/addons/`. Each addon may have its own dependencies or requirements.

Files loaded from `scripts/extensions/` use the Premium extension system. A script pack
may require Premium if it uses Web or Geyser features, extension bundles
or the Java/JavaScript tools above, even if the rest of the pack is YAML.

## StarScript Premium and MythicMobs Premium

StarScript and MythicMobs have separate editions. StarScript Premium unlocks the
StarScript features listed above. MythicMobs' own Premium requirements still apply:

- [Compound conditions](Skills-CompoundConditions), including `?compound{...}` and named
  definitions in `scripts/conditions/`, require **MythicMobs Premium**.
- A [custom targeter's base entry](Skills-Targeters) using MythicMobs' inline
  `conditions=` / `c=` / `targetconditions=` filter requires **MythicMobs Premium**.
  The custom targeter's separate YAML `conditions:` list works with Free MythicMobs
  and either StarScript edition.

MythicMobs Premium does not unlock StarScript's Premium features. Other plugins and addons
also keep their own edition requirements.

## Configuration and generated files

Each JAR ships one ordinary `config.yml` for its edition. Premium includes all settings;
Free includes only settings for Free features. Shared settings have the same defaults.

| File or setting | Free | Premium |
|---|---|---|
| Main `config.yml` | Shared settings, including `EditorAPI` | Shared settings plus `LocalEditor`, `LiveDebug`, `Profiler`, `Web`, `Geyser`, `Extensions`, `DevAutoReload` and `DevelopmentSnapshots` |
| [`Targeters.Geometry` / `Targeters.ImageMap`](Skills-Targeters-patternplacement#configuration-and-lifecycle) in main `config.yml` | Shared pattern limits | Same shared limits |
| [`images/`](Skills-Targeters-imagemap) | Local PNG/JPEG/BMP image masks | Same local image masks |
| `web/config.yml` | Not bundled or created | Created when `Web.Enabled` is `true` |
| `web/files/`, `web/downloads/`, `web/host-cache/` | Not created | Created when Web starts |
| `geyser/forms.yml` | Not bundled or created | Created when `Geyser.Enabled` is `true` |
| `examples/geyser-support.yml` inside the JAR | Not bundled | Bundled for you to copy into `scripts/`; not installed automatically |

Paths in this table are relative to `plugins/StarScript/`, except the example inside the JAR.
The old addon folders can be reused instead, as described below.

Free does not create Web or Geyser folders, even if you add `Web.Enabled: true` and
`Geyser.Enabled: true` to its config. This also applies after `/ss reload` or `/mm reload`.
On Premium, setting an integration's switch to `false` prevents it from starting or
creating its files. Restart after changing either switch. The incoming HTTP listener has
its own `Server.Enabled` setting in the Web config and is off by default.

Existing configs and data are kept when changing editions or disabling an integration.
Free does not delete Web or Geyser folders left by an earlier Premium install. To generate
your edition's current default main config, stop the server, back up and rename
`plugins/StarScript/config.yml`, then start it again and reapply your settings.

## Upgrading from the Web or Geyser addon

1. Stop the server and install the StarScript Premium JAR.
2. Remove the old Web and Geyser addon JARs from `plugins/StarScript/addons/`.
   Keep their data folders. Leftover copies of these addon JARs are skipped in both editions.
3. Start the server. Existing mechanic names, trigger names and placeholder names continue
   to work, including the `addon.starscript` placeholder prefixes.

| Integration | Existing addon data folder | Folder used for a fresh install |
|---|---|---|
| Web | `addons/StarScriptWeb/` | `web/` |
| Geyser | `addons/StarScriptGeyser/` | `geyser/` |

These paths are relative to `plugins/StarScript/`. For each integration, the new folder
takes priority if it exists. Otherwise, StarScript reuses the existing addon folder in
place, preserving the Web config, token, files and downloads, or the Geyser forms.
It does not copy or merge the two folders. To switch to the new path, move the old data
folder while the server is stopped; avoid keeping two competing copies.

Geyser-Spigot and Floodgate remain separate server plugins. Keep the provider needed by
your setup installed; only the StarScript addon JAR is replaced by built-in support.

## Changing editions

1. Stop the server.
2. Replace the existing StarScript JAR in `plugins/` with the Free or Premium JAR you want
   to use. Keep only one StarScript JAR installed.
3. Keep your `plugins/StarScript/` folder, scripts and saved data.
4. Start the server again.

Existing server configs are kept. See [Configuration and generated files](#configuration-and-generated-files)
to generate a fresh default config. Extra Premium settings in an old config do not unlock
those features on Free.

Existing YAML scripts use the same syntax in both editions. When moving to Free, check
your scripts and packs for Web and Geyser features, Premium extensions
or Java/JavaScript calls first. Automatic reloading also stops working on Free; use manual
reload commands instead.

Older Free builds may still have a script limit. If you see a script-limit warning,
update the Free JAR to a build with unlimited scripts.
