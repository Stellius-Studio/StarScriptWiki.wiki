## Introduction
StarScript's admin command, `/starscript` (aliases `/ss`, `/sscript`), permission
`starscript.admin` (default: op).


## /starscript reload
Reloads every script, targeter, and compound trigger definition from disk. Reports how many
scripts loaded and lists any parse/binding errors encountered.

```
/starscript reload
```


## /starscript list
Lists every currently loaded script, with its source file and trigger-binding count.

```
/starscript list
```


## /starscript info \<script>
Shows a script's file path, its registered skill name (usable as `skill{s=<name>}` from other
scripts/mob configs), and every trigger it's bound to.

```
/starscript info WarpToSpawn
```


## /starscript test \<script> [player]
Runs a script immediately, as if its trigger had fired — useful for testing without waiting for
the real trigger condition. Defaults to the command sender if no player is given (and the sender
is a player); otherwise runs with a spawn-anchored non-entity context.

```
/starscript test WarpToSpawn Notch
```


## /starscript debug
Toggles verbose `[debug]`-prefixed dispatch logging (which trigger fired, which script it ran,
delays, skips) — the same flag as `config.yml`'s `Debug:` setting, toggleable live without a
restart.

```
/starscript debug
```


## /starscript rollbackbiomes
Reverts EVERY tracked [changebiome](Skills-Mechanics-changebiome) application — permanent ones
included, not just active temporary ones (temporary changes already auto-roll-back on their own;
this is specifically for undoing permanent changes, which nothing else ever reverts
automatically). Intended as a "run this before you remove StarScript" safety net, so no world is
left permanently altered by a mechanic that no longer exists to manage it once the plugin is gone.

Reports how many changes were reverted.

```
/starscript rollbackbiomes
```


## See Also
- [changebiome](Skills-Mechanics-changebiome) — the mechanic `rollbackbiomes` reverts.
