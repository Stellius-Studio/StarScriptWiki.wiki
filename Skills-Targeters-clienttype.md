# clienttype

`@clienttype` selects online players by client type or version. It includes creative and
spectator players and is available in Free and Premium. Use `@onlineplayers` when you
do not need client filters.

```yaml
Announcement:
  Skills:
  - 'message{m="<gold>The event is starting!"} @clienttype'
```

Install **PacketEvents** to filter by client type or version. With both attributes set,
a player must match both. Omitting an attribute leaves that part unrestricted.

| Attribute | Alias | Values |
| --- | --- | --- |
| `type` | `t` | `bedrock`, `vanilla`, `fabric`, `forge`, `neoforge`, `other`. Case-insensitive; separate multiple types with `/`, `,` or `\|`. |
| `version` | `v` | A release such as `1.21.11`, a comparison (`>`, `>=`, `<`, `<=`, `==`, `!=`), or an inclusive range such as `1.21to1.21.11`. |

```yaml
ClientMessages:
  Skills:
  - 'message{m="<green>You are using Fabric."} @clienttype{type=fabric}'
  - 'message{m="<aqua>A newer Java client."} @clienttype{type=vanilla/fabric/forge;version=>1.21.11}'
  - 'message{m="<yellow>Welcome, Bedrock player!"} @clienttype{type=bedrock}'
  - 'message{m="<yellow>Bedrock 1.21.100 or newer."} @clienttype{type=bedrock;version=>=1.21.100}'
```

`version=>1.21.11` means **strictly newer**. Use `version=>=1.21.11` to include 1.21.11.
Java comparisons use the client protocol PacketEvents sees. Releases that share a protocol
cannot be distinguished; for example, 1.21.9 and 1.21.10 compare as the same version.
Unknown releases are not guessed from a nearby version. Keep PacketEvents current when
targeting newly released clients.

Bedrock detection uses Floodgate or Geyser when available, with the Geyser client brand as
a fallback. Bedrock **version** filtering needs the native version from Floodgate/Geyser
on this server. A proxy-only Geyser installation must forward Floodgate player information
to the backend. The translated Java protocol is not used as the Bedrock version.

Java client types come from the client's reported brand. A modified client can report a
different brand, so these filters are for choosing compatible effects and messages, not
enforcing security rules. Clients whose brand has not arrived yet do not match a type;
use a short delay if filtering during a join trigger.

Without PacketEvents, plain `@clienttype` still works. A targeter using `type` or `version`
selects nobody when the required data is unavailable. Invalid types or malformed version
expressions also select nobody and log a warning. `other` means an identified brand outside
the named categories; it does not include an unknown brand. `forge` and `neoforge` are separate.

MythicMobs' `@everyone`, `@server` and `@playersOnServer` keep their native behavior.
Client filters belong on `@clienttype`; `@onlineplayers` is a separate selector.
