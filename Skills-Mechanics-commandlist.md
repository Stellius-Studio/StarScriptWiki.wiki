## Description

Sets the commands and subcommands a player sees when typing `/`. Each cast replaces the
target player's previous list and refreshes their command tree. Command permissions and
execution stay with the server or proxy.

## Examples

Build the list for the joining player. MythicMobs splits the comma-separated values in
`setvar` and `addvar` into list entries. Spaces inside an entry separate subcommands.

```yaml
util_commandlist:
  Trigger: ~onJoin
  Skills:
  - setvar{var=cmdlist;type=list;val="message,msg,m,reply,r,whisper,w"}
  - addvar{var=cmdlist;val="hub"} ?stringcontains{val=%server_name%;text=hub}
  - addvar{var=cmdlist;val="emote sit,emote crawl,emote lay,sit,crawl,lay"} ?haspermission{p=emote.poses}
  - addvar{var=cmdlist;val="modmenu,staffchat,sc"} ?haspermission{p=mod.menu}
  - commandlist{list=cmdlist}
```

The `hub` line assumes PlaceholderAPI can resolve `%server_name%` on your server.
Players with `emote.poses` see `emote` once at the root and can complete `sit`, `crawl` or
`lay` after `/emote `. List each alias that should appear.

For a fixed set of suggestions, use a quoted string.

```yaml
LobbyCommands:
  Trigger: ~onJoin
  Skills:
  - cmdlist{list="msg,reply,emote sit,emote crawl"} @self
```

## Attributes

| Attribute | Description | Default |
| --- | --- | --- |
| list | A list variable or a comma-separated string of command paths. Quote a single literal, e.g. `list="msg"`. | Required unless resetting |
| scope | Variable registry for a bare name. Accepts `skill`, `caster`, `target`, `world` and `global`. | `skill` |
| reset | Remove this player's list and refresh their usual suggestions. Other visibility rules still apply. | `false` |

`list=cmdlist`, `list=skill.cmdlist`, `list=<skill.cmdlist>` and `list=<skill.var.cmdlist>`
all read the same list. An explicit scope in the name takes precedence over `scope=`.
For multiple targets, `scope=target` reads each player's own variable.

```yaml
Skills:
- sendcommandlist{list=commands;scope=target} @PlayersInWorld{targetself=true}
```

## Refreshing and clearing

StarScript takes a snapshot when the mechanic runs. A server command refresh reuses it.
To pick up later variable or permission changes, cast again. With LuckPerms, replace
`Trigger: ~onJoin` in the first example with these two bindings.

```yaml
  Trigger:
  - ~onJoin
  - ~onPermissionUpdate
```

An empty list hides every command. A missing variable or a variable of the wrong type
leaves the previous list in place. Disconnecting clears it. To clear it immediately, use
`commandlist{reset=true} @self`.

## Completion rules

- Matching ignores case, surrounding spaces, a leading slash and duplicate entries.
  List namespaced forms such as `minecraft:msg` separately if you want them shown.
  StarScript skips paths with control characters or more than 128 words.
- A root such as `msg` keeps its usual arguments. Listing specific paths under a root
  restricts the next word to those paths. [hidecommand](Skills-Mechanics-hidecommand)
  can narrow the list further. [setargcomplete](Skills-Mechanics-setargcomplete) can
  supply live arguments after the last listed word.
- Paper can add literal suggestions for commands known only to a proxy. It leaves out
  locally registered commands missing from the player's permission-filtered tree.
  Spigot can only filter existing roots and change subcommands that request live
  completions. The client can still suggest cached vanilla subcommands on Spigot.

## Aliases

`cmdlist`, `sendcommandlist`
