# Automatic Reloading

**Requires StarScript Premium.** Automatically reload YAML scripts or MythicMobs files
after saving changes. This is useful while developing scripts on a test server and is
off by default. See [Free and Premium](Free-and-Premium) for the edition comparison.

## Enable it

In `plugins/StarScript/config.yml`, set:

```yaml
DevAutoReload:
  Enabled: true
  Targets: [scripts]
  DebounceMillis: 1000
  MinReloadIntervalMillis: 5000
```

Restart the server after changing these settings. `/ss reload` reloads script definitions,
but does not apply changes to `DevAutoReload`.

Once the server has started, save a `.yml` or `.yaml` file in a watched folder. StarScript
waits for changes to settle, then reloads and writes a message to the console. Changes
close together, such as an editor's **Save All**, are grouped into one reload.

## Choose what to watch

| Target | Watched folder | What happens after a change |
|--------|----------------|-----------------------------|
| `scripts` | `plugins/StarScript/scripts/` and its existing subfolders | Reloads scripts, custom targeters, compound triggers and compound conditions. |
| `mythic` | `plugins/MythicMobs/` and its existing subfolders | Runs `mythicmobs reload`. StarScript reloads its definitions and extension bundles after MythicMobs finishes. |

To watch both folders:

```yaml
DevAutoReload:
  Enabled: true
  Targets: [scripts, mythic]
  DebounceMillis: 1000
  MinReloadIntervalMillis: 5000
```

Use `Targets: [mythic]` if you only want to watch MythicMobs. The aliases `script` and
`mythicmobs` are also accepted, and target names are case-insensitive. An empty target
list falls back to `scripts`.

Scripts stored in [MythicMobs packs](Skills-PackScripts) are under the `mythic` target.
If a group of changes includes a MythicMobs file, it causes a full MythicMobs reload;
that reload also refreshes StarScript's scripts.

## Settings

| Setting | Default | Meaning |
|---------|---------|---------|
| `Enabled` | `false` | Starts file watching on Premium. Set to `false` and restart to stop it. |
| `Targets` | `[scripts]` | Chooses the folders to watch. |
| `DebounceMillis` | `1000` | Milliseconds to wait after the last detected change, and to let reload output settle after an automatic reload finishes. Values below `200` use `200`. |
| `MinReloadIntervalMillis` | `5000` | Minimum milliseconds between an automatic reload finishing and the next one starting. Values below `1000` use `1000`. |

The watcher checks for changes every 10 server ticks, so reloading may start slightly
later than the configured delay.

Only one automatic reload can be queued or running at a time. Changes made after the
reload's settling period are grouped together and wait until both the debounce and
minimum reload interval have elapsed.

The watcher compares file contents, so saving identical content or changing only a file's
timestamp does not trigger another reload. It measures elapsed time with a monotonic
clock; it does not compare client and server clocks or time zones.

YAML writes detected while an automatic reload runs, and during the `DebounceMillis`
settling period after it finishes, are treated as reload output. They do not queue another
reload, which breaks chains where a reload writes watched files. The settling period ends
when the watcher next checks at or after `DebounceMillis`. Reload manually to apply edits
made during that period; saving identical content afterward does not trigger a reload.

## Run a script after reloading

[`~onReload`](Skills-Triggers-reload) runs after a full MythicMobs reload,
including one started by the `mythic` watcher. StarScript loads its scripts again
before firing the trigger, so the new definitions run. Reloading only the
`scripts` target does not fire it.

The trigger is available in both editions; only the file watcher requires
Premium. Writes made during an automatic reload and its settling period are suppressed
as described above. Delayed writes after that period can still start another reload, so
avoid repeatedly writing watched YAML files from a reload script.

## Things to know

- Both targets require **StarScript Premium**, including `mythic`. MythicMobs Premium
  does not unlock this StarScript feature. `Extensions.Enabled` does not control it.
- On Free, `Enabled: true` produces a console warning and no watcher starts. You can
  still use `/ss reload` and `/mm reload` manually.
- Watching covers folders that exist when the watcher starts. After adding or replacing
  a folder, restart to watch files inside it. YAML file creation, edits and deletion
  inside an already watched folder are detected.
- Only `.yml` and `.yaml` changes trigger a reload. Saving Java, JavaScript, class or JAR
  extension files does not trigger one. The `scripts` target does not reload extension
  bundles; use `/mm reload` to refresh those.
- The `mythic` target watches the entire MythicMobs folder, including YAML files written
  by plugins and runtime spawner data. Writes outside an automatic reload's settling
  period can also trigger reloads when their contents change. A full MythicMobs reload
  may cause a noticeable pause, so enable this target when you need it for development.
- An automatic reload is not a validation pass. Check the console for parsing errors
  after saving; use [validation and tracing](Skills-Commands) to investigate scripts.

Automatic script reloads refresh the definitions listed above. They do not reread
StarScript's main `config.yml` or refresh `biome-effects.yml`.
