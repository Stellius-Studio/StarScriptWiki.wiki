## Description
Sends a player a custom server-links list: the vanity/support-link entries shown in the client's
pause menu / server info screen, added in Minecraft 1.21. Sending a new list replaces whatever
list the player currently has (there's no per-link add/remove; it's always the full list at once).

`links=` is a `;`-joined list of `type,url` pairs. `type` is either one of vanilla's known link
types (`bug_report`, `community_guidelines`, `support`, `status`, `feedback`, `community`,
`website`, `forums`, `news`, `announcements`; the client shows these with a built-in icon/label,
and spaces, underscores, and case are all accepted when writing them) or any other text, used as a
custom label instead (MiniMessage formatting supported for custom labels).

Requires the PacketEvents plugin installed alongside StarScript (soft dependency); see
[Requirements](Skills-Triggers-resourcePackResponse#requirements). No-ops on clients older than
1.21, where the packet doesn't exist.


## Attributes
| Attribute | Aliases | Description                                    | Default |
|-----------|---------|---------------------------------------------------|---------|
| links     |         | `;`-joined `type,url` pairs. Required.             | none (required) |


## Examples
```yaml
SendServerLinks:
  Skills:
  - setserverlinks{links=website,https://example.com;support,https://example.com/support;<gold>Discord,https://discord.gg/example} @trigger
```


## See Also
- [sendresourcepack](Skills-Mechanics-sendresourcepack): another PacketEvents-backed player-facing mechanic.
