## Description
Sets the server-list MOTD applied to all future pings.

Paper keeps the MiniMessage component. Spigot converts it to legacy text for the ping API,
retaining colors but not guaranteeing custom fonts or other rich component data.
See [Paper and Spigot](Paper-and-Spigot#text-and-server-list-display).


## Attributes
| Attribute | Aliases | Description                          | Default |
|-----------|---------|-------------------------------------------|---------|
| text      |         | The MOTD text, in MiniMessage format        | none (required) |


## Examples
```yaml
Skills:
- setmotd{text="<gold>Welcome to <bold>My Server<reset><gold>!"}
```


## Aliases
None.
