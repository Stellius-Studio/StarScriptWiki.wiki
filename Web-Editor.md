# Web Editor

StarScript Studio is a browser editor for your server's YAML definitions. Edit scripts,
MythicMobs mobs and packs, Crucible items, MythicEnchants enchants and RPG definitions.
Check a draft, save it, then reload the plugin that owns it. The editor
includes syntax highlighting, line numbers, undo/redo, search and replace, indentation,
provider-aware suggestions, local draft recovery and separate tabs for open files.
Premium also includes a [live skill and variable readout](Live-Debug) alongside the profiler.

Use the editor's **YAML / Visual graph** toggle to edit the current draft with
[connected nodes](Visual-Graphs). Under **Diagnostics**, select **Debugging**, then choose
**Live capture** or [**Scenario Lab**](Scenario-Lab) from the **Debugging tool** dropdown.
In Scenario Lab, attach your scripts and set the starting player or mob state to
simulate what happens. Inspect the calculated results, add optional assertions,
replay runs or export JSON/JUnit reports.

The **built-in panel requires Premium**. The **editor API is available on Free and Premium**,
so an external panel can read, create and edit scripts on either edition. Detailed profiling
requires Premium even when it is accessed from an external panel. The editor API is separate
from the Premium [Web scripting integration](Addons-Web); `Web.Enabled` does not control it.

## Enable the built-in panel

On Premium, add or enable these settings in `plugins/StarScript/config.yml`, then restart:

```yaml
LocalEditor:
  Enabled: true
  IdleShutdownSeconds: 900
  LoginLinkSeconds: 300
  SessionMinutes: 60
  SessionIdleMinutes: 15
  MaxSessions: 128
EditorAPI:
  Bind: 127.0.0.1
  Port: 8766
```

Enabling the panel makes it available to commands; **it does not start listening on boot**.
In-game, run `/ss editor` to start it and receive a private, clickable login link.
You need `starscript.admin`. With the configuration above, open that link on the server
machine because `127.0.0.1` is the server's loopback address.

From console, run `ss editor start`. Console startup does not print a login secret.
Open `http://127.0.0.1:8766/` and enter a configured token. If `EditorAPI.Tokens` is empty,
the first enabled startup creates `plugins/StarScript/editor-access-token.txt`.
The browser keeps credentials in memory and clears them when you disconnect or close the tab.

For a server on another machine, use a tunnel or a reverse proxy with HTTPS. The default
bind address accepts connections only from the server machine. Changing `Bind` can make
the API reachable on other interfaces; set up the proxy and access controls before exposing it.
Set `EditorAPI.PublicUrl` to the browser-facing origin when generating links through a
proxy or to a public address different from the bind address. It accepts an IP address;
a domain is not required. For example: `http://203.0.113.10:12400` or
`https://studio.example.com`, without a path, query or fragment.

For containers, `Bind: 0.0.0.0` listens on the container's interfaces. Leave
`PublicUrl: ''` for direct numeric IP access, start with `/ss editor start`, and connect
with your token at the server's reachable IP and allocated port. A wildcard bind cannot
be used as a clickable destination; set `PublicUrl` to the reachable IP origin if you
want command login links. The setting does not open a port or configure a proxy.

Panel assets are served from the Premium JAR without extracting a website folder. Free
does not include or serve these assets, even if someone adds `LocalEditor.Enabled: true`.

## Commands and private login links

| Command | What it does |
|---------|--------------|
| `/ss editor` | Starts the listener and privately sends a login link in-game. From console, starts it without issuing a link. |
| `/ss editor start` | Starts the listener for an existing token or later login link. |
| `/ss editor status` | Shows whether it is listening and when idle shutdown is due. |
| `/ss editor stop` | Stops listening and revokes pending links and browser sessions. |
| `/ss editor read` | Issues a read-only link without editing, reload, profiling or live debugging access. |
| `/ss editor revoke` | Revokes your pending links and browser sessions. |
| `/ss editor revokeall` | Revokes every player's links and sessions; also available from console. |

All commands require `starscript.admin`. Login links require Premium. A link works once,
expires after five minutes by default, and exchanges its code for a separate browser
credential. The code is in the URL fragment and is removed from the address bar when
Studio opens. Treat the whole link as a secret.

Creating another link replaces your previous unused link, but does not close an already
connected session. Sessions expire after one hour or 15 inactive minutes by default.
Activity can extend the idle deadline, but not the one-hour lifetime. After a consumed
link, page refresh or expiry, run `/ss editor` again to sign in.

Normal links grant the enabled editing, reload, profiling and live debugging actions.
Read-only links exclude them. Permissions are checked when the link is issued; revoke
sessions when removing an administrator's access. Restart and listener shutdown revoke
all command links and sessions. Configured permanent tokens are separate and must be
rotated or removed in configuration, followed by a restart.

## Idle shutdown

After 15 minutes without authenticated activity, Studio closes its listening port and
stops its webserver. Start it again with a command; visiting the page cannot wake it.
The Minecraft server and scripts continue running.

Typing, clicking, scrolling and touch input in the visible panel keep it active. Saving
and other authenticated actions count too. An idle open tab, background profiler/live
readout updates and unauthenticated requests do not keep it running. With several users,
any active user keeps the shared listener alive; each login still has its own expiry.

The configurable listener and session limits are in Premium's `LocalEditor` section,
listed under [Settings](#settings). They are not part of the shared default configuration.

## Enable access for an external panel

The following works on either edition:

```yaml
EditorAPI:
  Enabled: true
  Bind: 127.0.0.1
  Port: 8766
  AllowWrites: true
  AllowReload: true
  AllowedOrigins: ['https://panel.example.com']
  Roots:
    scripts: scripts
  Tokens: []
```

An external panel calls the server's [Editor API](Editor-API). This is an inbound HTTP API;
StarScript does not upload files to a hosted service or connect through a relay. A panel
backend can connect through your proxy or tunnel. A browser connecting directly needs its
exact origin in `AllowedOrigins`; no wildcard is used. No external panel service is bundled.

## Edit and create scripts

1. Open a file from the left sidebar. Use the search box to narrow the list.
2. Make your changes. **Validate draft** checks the current text without saving or running it.
3. Press **Save** or **Ctrl+S**. This writes the file but does not reload scripts.
   Ctrl+S works from anywhere on the Editor page, including the file list and Problems.
4. For StarScript files, **Validate saved StarScript** checks the files on disk using StarScript's validator.
5. Use **Reload StarScript** for StarScript changes or **Reload MythicMobs** for MythicMobs and its pack content. Use an addon's own reload command when you only want to reload that addon. Check the server console for reload errors.

The line under the editor says where the file stands in one sentence, for example
"Saved · reload StarScript to apply it". The chips below it show each step:
**Validated**, **Problems found** or **Validation out of date**; **Saved** or
**Not saved**; and **Not reloaded**, **Reloading…** or **Live**. An error message
stays until you dismiss it or the same action next succeeds.

Right-click a file in the sidebar, or use the **⋯** on its row, to open, rename,
move, duplicate or delete it. Folders have a menu too: **New definition here…**
opens the New dialog with the path set to that folder, and **Expand** or
**Collapse everything inside** opens or closes the whole branch.

**New** lets you choose a starting point and preview its YAML before creating a draft:

- **MythicMobs mob** or **target dummy**: type, display, health, options and an empty skill list.
- **MythicMobs item**: a sword with a display name, lore and a main-hand damage attribute.
- **MythicCrucible skill item**: a wand with a right-click skill.
- **MythicEnchants**: an enchantment, an armor enchantment, a curse, a rarity tier and an
  enchanting reagent. MythicEnchants supplies these itself, so keep it up to date.
- A StarScript join event, command, function, empty skill or Mythic stat.

Plugin templates appear only when that plugin is enabled. A plugin can supply its own
templates and suggestions; see [Plugin Catalogs](Plugin-Catalogs). Set the definition name and file
path. New files go under `MythicMobs/packs`; paths are relative to that folder.
Enchantment IDs use lowercase names, such as `my_pack:keen_edge`.
Open a file in a pack before pressing **New** to keep the new definition in that pack;
changing from a mob to an item suggests the pack's `items` folder. You can edit the suggested
path, and changing templates keeps a path you entered yourself. If no pack is selected,
enter its relative path, such as `MyPack/mobs/boss.yml`.

**Create draft** only opens the generated text in the editor. **Save** creates the file and
any missing parent directories, and refuses to replace an existing file. Reload the owning
plugin after saving to load the new definition.

Each file can contain several named scripts, just like files edited locally. The editor
preserves your YAML text and comments. Suggestions assist with names and attributes;
the server still validates and executes the result.

If another editor changes a file after you opened it, Save reports a conflict and preserves
your draft. Download or copy it before closing and reopening the file, then reconcile the changes.
There is no force-overwrite button. Refreshing the sidebar refreshes the file list, not open
drafts. Unsaved changes also have local recovery copies as described below.

## Suggestions and attributes

Suggestions cover StarScript, MythicMobs, MythicCrucible and MythicRPG, plus any installed
plugin that supplies its own catalog, as MythicEnchants does.
They appear as you type; **Ctrl+Space** opens them manually, **Enter** accepts one and
**Escape** closes the list. Each entry identifies its provider.

Only installed, enabled providers appear. Optional StarScript integration entries also
require their dependencies. A disabled plugin does not count as installed support.
Use **Refresh files**, reconnect, or reload scripts after changing providers.

The current YAML context determines the suggestions: mechanics in `Skills`, conditions
after `?`, targeters after `@`, triggers after `~`, and placeholders inside `<...>`.
Inside `{...}`, the editor suggests that component's attributes and aliases, including
inherited options, and skips attributes already supplied. Boolean values and literal
defaults can appear after `=`. Skill references include definitions in the open file.

The selected entry shows a description followed by separate **Attributes** and
**Global Attributes** lists. Each attribute has an uppercase type, for example
`address STRING`, `allowCancelled BOOLEAN`, `duration INT` or `cooldown INT/TIME`.
Only applicable groups are shown. Selecting an individual attribute shows its description,
default and aliases. Long lists scroll.

Folder names such as `mobs`, `items`/`crucible`, `enchants`/`enchantments`, `archetypes`
and `spells`, the root folder and suffixes such as `.mob.yml` select the YAML context.
The **Definition type** dropdown lets you choose the type for an unusual file layout.
Suggestions include nested mob options, item attributes and recipes, enchantment options
and enchanting costs, stats, reagents, RPG archetypes and spells. EnchantData entries
include effect types, attribute operations and value providers such as `linear` and `formula`.
Materials, entity types, attributes and loaded skill/stat names come from the server.
Custom `targeters/`, `triggers/` and `conditions/` files retain their definition suggestions.

The catalog ships with Studio and uses no online completion service. It describes the
provider source versions used to generate it; availability filtering does not verify
every component against older plugin versions. Runtime extension names, arbitrary
configuration keys are not inferred. Unsaved definitions in other tabs are not added to
the server's loaded-name list.

## Check a draft

Click **Validate draft** to mark errors in the gutter and open a list you can click to
jump to each problem. Checks include duplicate YAML keys, malformed skill lines,
known field types, unavailable providers, suspicious attribute names and missing
EnchantData value fields. Warnings call out unknown mechanics, unloaded skill references
and likely misspelled keys. Custom addon entries can be valid even when the catalog does
not recognize them.

The check uses your current text, including unsaved changes. It does not cast skills,
register mobs, or change the running server. Placeholders, formulas, custom extensions
and behavior that depends on a target or world still need a real server test.

## Recover unsaved drafts

Studio caches unsaved edits and new files in this browser while you type. It also tries
to flush pending copies when the page becomes hidden, you disconnect, the session expires,
or the listener stops. Offline edits continue updating the local copy. Check the recovery
status; **Download draft** saves the open text without needing a server connection.

Start the listener again, sign in as the same player or with the same configured token,
and select **Recover drafts**. Recovery opens the text for review. It never saves or
reloads automatically. The original file revision is retained, so a conflicting change
on the server still blocks Save until you reconcile it.

Recovery belongs to this browser, server and login identity. A fresh command link for
the same player can recover that player's drafts. Rotating a permanent token changes
its recovery identity. Keep `editor-instance-id.txt` across server restarts so the same
server continues using the same recovery workspace. Credentials are never cached with drafts.

Saving or explicitly discarding a draft removes its recovery copy. Disconnecting preserves
unsaved work; confirming the closure of a dirty document discards that document's copy.
Multiple tabs retain separate versions and do not delete newer copies from another tab.

The cache holds at most 100 versions and 32 MiB per browser origin. Storage failures or
quota limits are reported instead of silently evicting unsaved work. Browser storage can
still be cleared or evicted, private browsing copies disappear with the private session,
and an abrupt shutdown can interrupt the latest write. Download important drafts.
These local copies are separate from server file backups and do not include live debug output.

## Live skills and variables

Open **Live debug** to follow skill calls and observed execution as they happen. Enable
**Capture variable values** before starting to include the values returned by supported
placeholders and StarScript variable reads. Installed Enchants triggers, Crucible items
and RPG spells/global triggers are included alongside StarScript and Mythic skills.

See [Live Debugging](Live-Debug) for root filters, examples, value toggles and coverage limits.
Use [Script Profiler](Script-Profiler) for timing totals and hotspots.

## Save and reload behavior

Saving through the API does not trigger StarScript's development file watcher. Edits made
elsewhere can still trigger [automatic reloading](Auto-Reload), including a previously queued
reload. Keep automatic reloading disabled if you need every reload to be manual. Other plugins
or external file watchers are outside StarScript's control.

Reload applies all saved StarScript definitions, custom targeters, compound triggers and
compound conditions. It does not run a full MythicMobs reload or reload extension bundles.
Results list loading errors; a reload is not a transaction that restores every previous
runtime registration if a definition fails. Review validation results first. Reload also
stops active profiling and live debugging so they cannot mix old and new definitions.

**Validate draft** performs the static checks above. **Validate saved StarScript**
uses the server's existing validator for script references, mechanics, conditions and targeters.
Some checks need an actual cast, player, dependency or world state. Neither check proves
that a script will behave correctly in every situation.

## Folders and backups

Premium's `LocalEditor.IncludeMythicFiles` defaults to `true`. At startup it adds existing
definition folders from installed, enabled MythicMobs, Crucible, MythicEnchants and MythicRPG
plugins. MythicMobs packs and their YAML datapack tags are included. MythicEnchants access
covers `enchantments/`, `reagents/`, `packs/`, `vanilla_enchants.yml`, `rarities.yml` and
`enchantability.yml`; it does not include the plugin's main configuration or backups.
Set this option to `false` and restart to use only your configured roots.

`EditorAPI.Roots` adds your own folders. Root names are public identifiers;
paths are relative to `plugins/StarScript` unless you supply an absolute path. For example:

```yaml
EditorAPI:
  Roots:
    scripts: scripts
    adventure: ../MythicMobs/packs/Adventure/Scripts
```

Create each configured root directory before enabling the API. Only `.yml` and `.yaml` files
can be accessed. Paths cannot escape a root or use symbolic links. Include a pack's `Scripts`
folder explicitly when automatic provider folders are disabled.
All tokens share these roots. Give tokens only to people who may administer those
scripts: scripts themselves can execute powerful server actions after reloading.

Before an existing file is replaced, its previous contents are saved in `editor-backups/`.
The adjacent `.bak.txt` file identifies the original root and path. `BackupCount` limits the
number of backups across all files; its default is 20, and `0` disables backups. Restore a
backup manually by reviewing it and copying it back to the appropriate script file.

Replacements require filesystem support for an atomic move. Creating a file uses a hard link
to publish the completed contents without overwriting an existing path. An unsupported
filesystem returns an error instead of falling back to a partial overwrite. Revision checks
detect changes seen before replacement; an external writer racing the final filesystem
operation is not locked out by this API.

## Settings

All editor settings take effect after a restart.

| Setting | Default | Purpose |
|---------|---------|---------|
| `EditorAPI.Enabled` | `false` | Make external access available to the start command. |
| `LocalEditor.Enabled` | `false`, Premium only | Make the bundled panel available to `/ss editor`; does not start on boot. |
| `LocalEditor.IncludeMythicFiles` | `true`, Premium only | Add installed Mythic providers' existing definition folders and packs. |
| `EditorAPI.Bind` | `127.0.0.1` | Listening address. |
| `EditorAPI.Port` | `8766` | Listening port, separate from the scripting Web server. |
| `EditorAPI.AllowWrites` | `true` | Allow tokens with `write` scope to create and save files. |
| `EditorAPI.AllowReload` | `true` | Allow tokens with `reload` scope to reload scripts. |
| `EditorAPI.AllowedOrigins` | `[]` | Exact origins for cross-origin browser clients. |
| `EditorAPI.Roots` | `{scripts: scripts}` | Accessible YAML folders. |
| `EditorAPI.Tokens` | `[]` | Named tokens and scopes; empty generates a local token file when enabled. |
| `EditorAPI.Workers` | `4` | HTTP workers, clamped to 1–16. |
| `EditorAPI.MaxPendingRequests` | `32` | Pending HTTP queue, clamped to 1–256. |
| `EditorAPI.MaxFileBytes` | `1048576` | File/draft limit, clamped to 1 KiB–8 MiB. |
| `EditorAPI.MaxFiles` | `5000` | Maximum file list entries, clamped to 1–50,000. |
| `EditorAPI.BackupCount` | `20` | Previous versions retained, clamped to 0–200. |

Premium listener and session controls:

| Setting under `LocalEditor` | Default | Accepted range |
|-----------------------------|---------|----------------|
| `IdleShutdownSeconds` | `900` | 30 to 86,400 seconds without activity. |
| `LoginLinkSeconds` | `300` | 30 to 900 seconds to use a login link. |
| `SessionMinutes` | `60` | 1 to 1,440 minutes of total session lifetime. |
| `SessionIdleMinutes` | `15` | 1 to 60 inactive minutes per session. |
| `MaxSessions` | `128` | 1 to 1,024; separate caps for pending links and active sessions. |

Out-of-range values are clamped. These controls are supplied only in Premium's config.

## Connection troubleshooting

While the server is unreachable or your session has expired, a banner under
Studio's header says so and what still works. Your drafts stay open. After an
expiry, its **Sign in again** button opens the login dialog; the banner goes away
once the connection is back.

- **Connection refused:** run `/ss editor status`, then `/ss editor start` if it is stopped.
  Check the console for bind errors. In a container, bind to an available container
  interface and forward the allocated external port to the listener. An open firewall
  port alone does not mean a server is listening.
- **Host is not allowed:** direct numeric IP access supports `EditorAPI.PublicUrl: ''`.
  A named domain needs the matching public origin configured. When set, `PublicUrl`
  restricts the accepted public host. Restart after changing it.
- **The listener stopped while the readout was open:** background updates do not count
  as user activity. Start it again and obtain a fresh login link.
- **The link expired or was already used:** run `/ss editor` again. Recover local drafts
  after reconnecting; never paste an old session token into a URL.
- **A Diagnostics tool is dimmed:** hover or select it to see what is missing, such as a
  server switch, Premium or the `debug` permission.

## Refresh the suggestion catalog locally

This is a maintainer task for a source checkout. Install the frontend dependencies with
`npm ci --ignore-scripts` inside `web-client`, then run from the repository root:

```powershell
.\gradlew.bat updateEditorCompletions --offline --console=plain
```

It imports the Java source catalogs and rebuilds the bundled Studio assets. The
`importEditorCompletions` task only imports; run `node web-client/build.mjs` afterward
to rebuild the panel. Neither task runs during normal builds or GitHub workflows.
Ordinary plugin builds consume the checked-in catalog and assets without Node or provider sources.

| Provider | Default source location |
|----------|-------------------------|
| StarScript | Current checkout. |
| MythicMobs | `~/Desktop/Dev_sources/mythicmobs-master`. |
| MythicCrucible | `~/Desktop/Dev_sources/mythiccrucible-api-refactor`. |
| MythicEnchants | `~/mench/MythicEnchants`. Read, but its entries are written to that checkout's `src/main/resources/starscript/catalog.json`, which MythicEnchants supplies at runtime. |
| MythicRPG | `~/Desktop/Dev_sources/mythicrpg-master`. |

Use `-PeditorSourcesRoot=...` for a different source parent, or override individual
locations with `editorMythicMobsSource`, `editorCrucibleSource`, `editorEnchantsSource`
and `editorMythicRPGSource`. `editorNodeExecutable` selects Node. All five source
directories must exist; a failed import leaves the previous catalog in place.

## See also

- [Visual Graphs](Visual-Graphs): edit a draft as connected nodes.
- [Model Studio](Model-Studio): edit Model Engine blueprints and emissive textures.
- [Script Profiler](Script-Profiler): inspect script totals and slow components.
- [Live Debugging](Live-Debug): follow skill calls and resolved variable values.
- [Editor API](Editor-API): integrate an external panel.
- [Plugin Catalogs](Plugin-Catalogs): supply your own plugin's suggestions and templates.
- [Free and Premium](Free-and-Premium): edition requirements.
