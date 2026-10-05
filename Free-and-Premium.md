# Free and Premium

**StarScript Free and Premium both support unlimited scripts.** You can put as many scripts
as you need in StarScript's `scripts/` folder or in MythicMobs packs.

Premium adds compound triggers, custom targeters defined in YAML, Java and JavaScript
extensions, direct Java calls from YAML, inline JavaScript, and automatic reloading of
scripts and MythicMobs files. It also adds script templates, source search, reference
reports, profiling and skill snapshot logs. Both editions include the built-in triggers and targeters,
commands, menus, storage, functions and collections.

## Feature comparison

| Feature | Free | Premium |
|---------|------|---------|
| Number of loaded scripts | Unlimited | Unlimited |
| [Built-in event triggers](Skills-Triggers) | Included | Included |
| [Compound triggers](Skills-CompoundTriggers) defined in YAML | Unavailable | Included |
| [Script commands](Skills-CustomCommands) and [YAML placeholders](Skills-Placeholders) | Included | Included |
| [Menus and custom recipes](Skills-Menus) | Included | Included |
| [Persistent storage](Skills-Mechanics-setstorage) and built-in data tools | Included | Included |
| [Functions and return values](Skills-Functions), [collections](Skills-Mechanics-collection) | Included | Included |
| [Built-in targeters](Skills-Targeters#built-in-targeters) and aliases | Included | Included |
| [Custom targeters defined in YAML](Skills-Targeters#defining-your-own-targeter) | Unavailable | Included |
| [Scripts inside MythicMobs packs](Skills-PackScripts) | Included | Included |
| [Addon API and managed addons](AddonAPI) | Included | Included |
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
| [Script dispatch profiling](Development-Tools#profile-script-execution) with `/ss profile` | Unavailable | Included |
| [Script and Mythic skill snapshots](Skill-Snapshots) with `/ss snapshot` | Unavailable | Included |
| [Manual validation, tracing and testing](Skills-Commands) | Included | Included |

Server version, platform, configuration and dependency requirements still apply in both
editions. For example, a mechanic that requires PacketEvents still needs PacketEvents
installed. See [Paper and Spigot](Paper-and-Spigot) for platform differences.

## What Premium adds

### Compound triggers and custom targeters

[Compound triggers](Skills-CompoundTriggers) combine existing triggers into a reusable
named trigger. All four modes (`any`, `all`, `ordered` and `simultaneous`) require Premium.
Definitions go in `scripts/triggers/`.

[Custom YAML targeters](Skills-Targeters#defining-your-own-targeter) combine existing
targeters and optionally filter their results. Definitions go in `scripts/targeters/`.
They require Premium; built-in targeters such as `@Value` and aliases such as
`@onlineplayers` remain available on Free.

Both features also work from MythicMobs packs on Premium. Free skips these definition
files and reports the Premium requirement at startup or reload. `Extensions.Enabled`
does not control either feature.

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
known callers, and `/ss profile` for execution counts and dispatch timings.
[Skill snapshots](Skill-Snapshots) add `/ss snapshot` to record variables, observed
condition results, targets and exposed effect state for a StarScript or MythicMobs cast.

These tools require StarScript Premium and `starscript.admin`. `Extensions.Enabled`
does not control them. Existing validation, single-cast tracing and manual testing
remain available on Free.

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
may require Premium if it uses compound triggers, custom YAML targeters, extension bundles
or the Java/JavaScript tools above, even if the rest of the pack is YAML.

## StarScript Premium and MythicMobs Premium

StarScript and MythicMobs have separate editions. StarScript Premium unlocks the
StarScript features listed above. MythicMobs' own Premium requirements still apply:

- [Compound conditions](Skills-CompoundConditions), including `?compound{...}` and named
  definitions in `scripts/conditions/`, require **MythicMobs Premium**.
- A [custom targeter's base entry](Skills-Targeters) using MythicMobs' inline
  `conditions=` / `c=` / `targetconditions=` filter requires **MythicMobs Premium**.
  The custom targeter's separate YAML `conditions:` list works with Free MythicMobs,
  but the custom targeter itself still requires **StarScript Premium**.

MythicMobs Premium does not unlock StarScript's Premium features. Other plugins and addons
also keep their own edition requirements.

## Changing editions

1. Stop the server.
2. Replace the existing StarScript JAR in `plugins/` with the Free or Premium JAR you want
   to use. Keep only one StarScript JAR installed.
3. Keep your `plugins/StarScript/` folder, scripts and saved data.
4. Start the server again.

Existing YAML scripts use the same syntax in both editions. When moving to Free, check
your scripts and packs for compound triggers, custom YAML targeters, Premium extensions
or Java/JavaScript calls first. Automatic reloading also stops working on Free; use manual
reload commands instead.

Older Free builds may still have a script limit. If you see a script-limit warning,
update the Free JAR to a build with unlimited scripts.
