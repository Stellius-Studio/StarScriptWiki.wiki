## Introduction

**StarScript Premium Web support** adds HTTP requests, file downloads, incoming web routes,
JSON documents, WebSocket clients, file hosting, and resource-pack delivery to StarScript.
It is built into the Premium JAR. Free does not load these features.
Skript and SkHttp are not required. The feature set is inspired by SkHttp; its Skript syntax
is not used here.

## Setup

1. Install StarScript Premium. Leave `Web.Enabled: true` in StarScript's `config.yml`.
2. Restart. A fresh install creates `plugins/StarScript/web/config.yml` and its file directories.
   Remove any old Web addon JAR from `plugins/StarScript/addons/`; leftover copies are skipped.
   Keep its data folder: if `web/` does not exist, StarScript reuses
   `plugins/StarScript/addons/StarScriptWeb/`, including its config, token, files and downloads.
   The paths below describe a fresh install; use the existing addon data folder on an upgrade.
3. Outgoing HTTP and WebSocket connections work without enabling the HTTP listener. For
   incoming requests and hosted files, set `Server.Enabled: true` or call `webserverstart`.
4. Set `Server.PublicUrl` to the URL players can reach. The default `127.0.0.1` URL is for local
   use. Set `Server.Bind` to the appropriate interface and expose the configured port, or
   forward a public HTTPS URL to the local HTTP listener through a reverse proxy.

The listener speaks HTTP. Outgoing connections support HTTP/HTTPS and WS/WSS with the JVM's
normal TLS certificate validation. HTTPS hosting is supplied by a reverse proxy. If the public
URL has a path prefix, the proxy must remove that prefix before forwarding to the listener.
Config changes require a server restart; `webserverstart` does not reload config.

The Web config and its `files/`, `downloads/` and `host-cache/` directories are created only
when Web support starts on Premium. Free does not bundle the Web config or create these
directories, even with `Web.Enabled: true`. Setting `Web.Enabled: false` on Premium also
prevents their creation. Existing files are kept when disabling Web or changing editions.
See [edition configs and generated files](Free-and-Premium#configuration-and-generated-files)
and [addon upgrade instructions](Free-and-Premium#upgrading-from-the-web-or-geyser-addon).

## IDs, scope and asynchronous work

HTTP results, JSON documents and WebSocket connections use `id=` and `scope=`. IDs contain
1-80 letters, digits, dots, underscores or hyphens. The default ID is `default`.

| Scope | Owner |
|---|---|
| `target` | Targeted entity, falling back to the caster. This is the default. |
| `caster` | The casting entity, regardless of target. |
| `global` / `server` | Explicit shared server state. |

An entity-less cast uses server scope. Two players can both use `id=profile` without sharing
results or sockets. Use the same scope when reading a result or checking a condition. Conditions
use the entity being checked as their target. Hosted file IDs and routes are server-wide
registrations; individual resource-pack sends and client statuses are per player.

Network requests, file publication and WebSocket handshakes are asynchronous. A successful
mechanic cast means the operation was accepted, not that the remote service returned HTTP 200.
React with `~onWebResponse`, `~onWebFileHosted` or `~onWebSocket`. A second HTTP request with
the same owner and ID is rejected while the first is pending. A subsequent request replaces
the cached result for that ID. Responses from different IDs may arrive in any order.

Use the event variables for the response that caused an event. Placeholders describe the last
updated or explicitly selected cache entry, which may have changed due to another request.
Results and JSON documents are held in bounded memory, expire after `State.ExpireSeconds`, and
do not survive a restart. Player state is cleared and player-owned connections are cancelled
on quit. Completions whose original caster no longer exists do not become server-origin skills.
Queued callbacks also verify the original player's login session and the target's existence.

String attributes resolve through StarScript's addon placeholder resolver against the cast
before work is queued. Mythic placeholders work in URLs, bodies, headers, paths, IDs and text.
Use `webencode` for values inserted into URL query parameters.

## HTTP mechanics

### `httprequest`

Aliases: `webrequest`, `httpget`. The aliases use the same attributes, including `method`.

```yaml
- httprequest{id=profile;url=https://api.example.com/profile;method=GET} @self
```

| Attribute | Description | Default |
|---|---|---|
| id, scope | Result ownership described above | `default`, `target` |
| url | Absolute HTTP or HTTPS URL | required |
| method | GET, POST, PUT, PATCH, DELETE, HEAD or OPTIONS | `GET` |
| body | UTF-8 request body | empty |
| json | ID of a JSON document in the same scope; supplies the body instead of `body` | none |
| headers | JSON object of header names and scalar values | none |
| type | Content-Type header | `application/json` with `json=`, otherwise omitted |
| timeout | Whole-operation timeout in seconds, up to `Http.TimeoutSeconds` | configured timeout |
| variable | Skill variable receiving the accepted request's ID | `webid` |

For example, `headers={"Authorization":"Bearer TOKEN","Accept":"application/json"}`.
JSON request building is shown below. This also supports services such as Discord webhooks:
build the service's expected JSON payload and POST it to its webhook URL.

Redirects are returned as responses and are not followed automatically. This keeps request
headers on the explicitly selected destination. `Http.AllowedHosts` optionally restricts
outgoing HTTP and WebSocket connections to exact hostnames. An empty list permits any host.

### `httpdownload`

Alias: `webdownload`. Uses the `httprequest` attributes plus:

| Attribute | Description | Default |
|---|---|---|
| file | Filename inside Web support's `downloads/` directory; no directories or traversal | `<id>.download` |
| overwrite | Replace an existing completed file | `false` |

Only a complete 2xx response becomes the destination file. Timeouts, cancelled transfers,
oversized responses and HTTP errors do not replace it. Failed HTTP responses still expose
their status and bounded text body. Downloads stream to disk and have their own size limit.
To publish a downloaded file, use its server-relative path in `webhost`, for example
`plugins/StarScript/web/downloads/pack.zip`.

### Other HTTP mechanics

| Mechanic | Attributes | Behavior |
|---|---|---|
| `httpcancel` / `webcancel` | `id`, `scope` | Cancel a pending request. Completion reports `CANCELLED`. |
| `webselect` | `id`, `scope` | Select a cached response for the targeted viewer's placeholders. Can explicitly select a shared result with `scope=global`. |
| `webresult` | `id`, `scope`, `field=body`, `variable=webresult` | Copy a cached response field into a skill variable. |
| `webresult` | `field=json`, `path=/user/name` | Read a JSON pointer from the response body. |
| `webresult` | `field=header`, `name=Content-Type` | Read a response header, ignoring header-name case. |
| `webencode` | `value`, `mode=url`, `variable=webencoded` | Encode or decode text. Modes: `url`, `urldecode`, `base64`, `base64decode`, `json`. |

Response fields: `id`, `state`, `status`, `body`, `headers`, `url`, `method`, `error`, `elapsed`,
`bytes`, `file`, and `version`. `elapsed` is milliseconds. `headers` is JSON whose values are
arrays of strings. `file` is set for completed downloads. Missing fields read as empty strings.
Transport failures have status `0` unless a status was already captured. Error text is an
exception type or cancellation reason, without URLs or credentials.

## JSON mechanics

`webjson` stores a document under `id` and `scope`. Paths use JSON Pointer syntax:
`/player/name`, `/items/0`, or an empty path for the root. Escape a literal `/` in a key as
`~1` and a literal `~` as `~0`. Parent containers must already exist.

| Action | Attributes and behavior |
|---|---|
| `parse` | Parse `value` as strict JSON; defaults to `{}`. Alternatively `response=<http-id>` parses that cached response body in the same scope. |
| `read` | Read `path` into `variable`, default `webjson`. Does not change the document. |
| `set` | Set the object member or existing array index at `path` to `value`. Empty path replaces the document. |
| `add` | Add/replace an object member, insert at an array index, or append with `/array/-`. Empty path appends to a root array. |
| `remove` / `delete` | Remove the member or array entry. Empty path replaces the document with JSON null. |

For `set` and `add`, `type` defaults to `string`. Also accepts `int`/`integer`,
`number`/`double`/`float`, `boolean`/`bool`, `json`, and `null`. Types are checked before a
mutation is saved. JSON null counts as an existing value for `webjsonhas`.
Every modifying action puts the resulting JSON in `variable=webjson` as well as the cache.

```yaml
PostWebhook:
  Skills:
  - webjson{id=notice;action=parse;value="{}"} @self
  - webjson{id=notice;action=set;path=/content;value="Hello from <caster.name>"} @self
  - httprequest{id=notice;url=https://example.com/webhook;method=POST;json=notice} @self
```

## Incoming HTTP routes

```yaml
WebRoutes:
  Skills:
  - webroute{path=/health;body=ready;auth=false} ~onServerStart
  - webroute{path=/hooks/echo;method=POST;dynamic=true} ~onServerStart

WebEcho:
  Skills:
  - webrespond{request=<skill.var.webrequestid>;body=<skill.var.webbody>;type=application/json} ~onWebRequest{path=/hooks/echo;method=POST}
```

`webroute` registers an exact `path` and HTTP `method` (`GET` by default). The path must be
literal ASCII, with no query, percent escapes, whitespace or traversal. `/files` is reserved.
GET routes also answer HEAD. Unknown routes return 404; no directories are exposed implicitly.

| Attribute | Description | Default |
|---|---|---|
| auth | Require `Authorization: Bearer <Server.Token>` | `true` |
| dynamic | Wait for a script's `webrespond` | `false` |
| status | Static response status, 200-599 | `200` |
| body | Static response body, resolved when registering the route | empty |
| type | Response Content-Type | `text/plain; charset=utf-8` |
| headers | JSON object of response headers | none |

`Server.Token` is generated on first run and is only stored in Web support's config. Explicitly
set `auth=false` for a public route. Authenticated requests fire `~onWebRequest` for both static
and dynamic routes. For public routes, accepted unauthenticated requests also fire the event.
Incoming requests use a virtual server caster; request data never chooses or impersonates a player.

`webrespond{request=<id>;status=200;body=...;type=...;headers=...}` replies to one pending
dynamic exchange. The first reply wins. `request` also accepts the alias `id`. If no reply
arrives within `Server.RequestTimeoutSeconds`, the client receives 504. Each event has its
own request ID, so concurrent requests cannot take each other's response. Copy it into your
own variable if you defer a reply. Static routes cannot be replied to a second time.

`webunroute{path=/health;method=GET}` removes a route. `webserverstop` stops the listener and
closes pending exchanges; `webserverstart` restarts it with the current in-memory routes.
Routes are not saved to disk: register them in `~onServerStart` scripts after each restart.

Web support does not parse form uploads or decompress incoming request bodies. Bodies are UTF-8
text; the query and headers are exposed as JSON. For browser integrations, configure CORS
headers and an OPTIONS route explicitly if needed. Transport headers such as Content-Length
and Transfer-Encoding are managed by the listener.

## Hosted files and resource packs

```yaml
PublishPack:
  Skills:
  - webhost{id=tabicons;file=tab-icons.zip;resourcepack=true} ~onServerStart

SendPackOnJoin:
  Skills:
  - websendpack{id=tabicons;prompt="Install the server's tab icons?";required=false} @self ~onJoin{delay=20} ?webfileexists{id=tabicons}

PackLoaded:
  Skills:
  - message{m="<green>Tab icons loaded."} @self ~onWebPackStatus{id=tabicons;status=SUCCESSFULLY_LOADED}
```

Place `tab-icons.zip` in `plugins/StarScript/web/files/`. Web support serves
files you explicitly publish, using separate snapshots. Changing the source cannot silently
change the bytes behind an already advertised hash. `webhost` computes SHA-1 off the server
thread and fires `~onWebFileHosted{state=HOSTED}` when its URL is ready. Failed publication
fires the same trigger with `state=ERROR`; a previous successful publication remains available.

| Mechanic | Attributes | Behavior |
|---|---|---|
| `webhost` / `webpublish` | `id=default`, `file`, `resourcepack=false` | Publish a file. An accepted job also sets `<skill.var.webid>`. |
| `webunhost` | `id=default` | Remove a publication. Rejected while that ID is being published. |
| `webfile` | `id`, `field=url`, `variable=webfile` | Read `id`, `url`, `hash`, `bytes`, `type`, `resourcepack`, `state` or `error`, and select that file for the viewer's placeholders. |
| `websendpack` | `id`, `prompt`, `required=false` | Send a validated resource pack to the targeted player, falling back to the casting player. |
| `webremovepack` | `id` | Remove the hosted resource pack with that ID from that player. |
| `websendfile` / `websendlink` | `id`, `text=<aqua>Download file` | Send the player a clickable download link. Text supports MiniMessage. |

Ordinary ZIPs and other files can be hosted and linked with `websendfile`. Minecraft's
resource-pack loader accepts resource-pack ZIPs: use `resourcepack=true` to validate a root
`pack.mcmeta` before `websendpack`. This checks metadata structure, not every texture or the
pack's compatibility with every client version. The client's final result is exposed separately.
Web support does not extract ZIP contents or silently write arbitrary files onto a player's computer.

`websendpack` adds the pack with a stable UUID derived from its Web ID; it does not clear packs
sent by other plugins. The hosted snapshot's SHA-1 is sent to the client. Sending the same ID
again updates that pack. Statuses include `SENT`, `ACCEPTED`, `DOWNLOADED`,
`SUCCESSFULLY_LOADED`, `DECLINED`, `FAILED_DOWNLOAD`, `INVALID_URL`, `FAILED_RELOAD`,
`DISCARDED`, and the local `REMOVED` state. Cached status expires with the other state, but
`webremovepack` still works after expiration. `required=true` uses Paper's required-pack flag.

Bare import paths resolve inside Web's `files/` directory. Paths beginning with
`plugins/` or `/plugins/` resolve from the Minecraft server directory and must be inside
`files/`, `downloads/`, or an explicitly configured `Files.ImportRoots` directory. OS drive
paths, traversal and symlinks escaping an allowed directory are rejected. For generated
StarScript packs, add their output directory to `Files.ImportRoots` and publish the resulting ZIP.
Web's import settings are independent of StarScript's `FileOps` configuration.

Hosted URLs are public GET/HEAD endpoints with Content-Length, ETag and content-hash URLs,
so clients do not need a bearer token to fetch packs. Publication replaces the old URL for that
ID; old URLs become unavailable when their content hash changes. Hosting registrations are
in memory: republish on startup. `host-cache/` is reserved for disposable Web snapshots;
keep original files in `files/` or your configured import directory.

## WebSocket clients

| Mechanic | Attributes | Behavior |
|---|---|---|
| `websocketopen` | `id`, `scope`, `url`, `headers` | Connect to WS/WSS asynchronously; headers are a JSON object. |
| `websocketsend` | `id`, `scope`, `message` (alias `body`), `binary=false` | Queue a message. Binary input is Base64. |
| `websocketclose` | `id`, `scope`, `code=1000`, `reason`, `abort=false` | Graceful close or immediate abort. Codes: 1000 or 3000-4999. |
| `websocketresult` | `id`, `scope`, `field=body`, `variable=websocket` | Read the last cached socket event. |

Use `~onWebSocket{id=feed;event=open}` before sending. Events are `open`, `text`, `binary`,
`ping`, `pong`, `close`, and `error`. Fragmented messages are assembled before firing;
binary messages and ping/pong payloads use Base64. Ping replies are handled by the JDK.
Messages are bounded and outgoing messages are serialized per connection. The next inbound
message is requested after the previous event has been delivered on the server thread.
This is a WebSocket client, not a WebSocket listener.

## Conditions

| Condition | Attributes | Passes when |
|---|---|---|
| `httppending` | `id`, `scope` | A request is still running. |
| `httpcomplete` | `id`, `scope` | An HTTP response finished, including non-2xx responses. |
| `httpsuccess` | `id`, `scope` | A completed response is 200-299. |
| `httpstatus` | `id`, `scope`, `value=200-299` | A completed status matches numbers or ranges, such as `200,204,400-499`. |
| `httpstate` | `id`, `scope`, `value=COMPLETE` | State matches PENDING, COMPLETE, ERROR, TIMEOUT or CANCELLED; comma-separated values accepted. |
| `webjsonvalid` | `value` | Text is strict JSON. |
| `webjsonhas` | `id`, `scope`, `path` | A stored JSON pointer exists. |
| `webjsonequals` | `id`, `scope`, `path`, `value`, `type=string` | A stored JSON value equals the typed value. |
| `webserverrunning` | none | The HTTP listener is running. |
| `webrouteexists` | `path`, `method=GET` | That route is registered. |
| `webfileexists` | `id` | A successfully published file exists. |
| `websocketconnected` | `id`, `scope` | A socket is open for input and output. |
| `webpackstatus` | `id`, `scope`, `value=SUCCESSFULLY_LOADED` (alias `status`) | That player's cached pack status matches; comma-separated values accepted. |

## Triggers and event variables

These triggers use StarScript's event system and register Mythic trigger names through its
addon API. Outgoing completions retain the original caster and target UUIDs. Handlers run on
the server thread. Local variables from the initiating skill are not copied into a later event;
use an ID to associate work or keep needed data in a scoped JSON document.

| Trigger | Event variables |
|---|---|
| `~onWebResponse` | `<skill.var.webid>`, `webstate`, `webstatus`, `webbody`, `webheaders`, `weburl`, `webmethod`, `weberror`, `webelapsed`, `webbytes`, `webfile`, `webversion` |
| `~onWebRequest` | `webid`, `webrequestid`, `webpath`, `webmethod`, `webbody`, `webquery`, `webheaders`, `webremote`, `webstate`, `webdynamic` |
| `~onWebFileHosted` | `webid`, `webstate`; on success: `weburl`, `webhash`, `webbytes`, `webtype`, `webresourcepack`; on failure: `weberror` |
| `~onWebSocket` | `webid`, `webevent`, `webstate`; text/binary/ping/pong: `webbody`; close: `webcode`, `webreason`; error: `weberror` |
| `~onWebPackStatus` | `webid`, `webuuid`, `webstate`, `webstatus`, `weburl`, `webhash` |

All variable names use `<skill.var.NAME>`. Not every optional field exists on every event.
`webquery` is a JSON object of arrays, preserving repeated query parameters. `webremote` is the
socket peer address, which may be your reverse proxy; forwarded headers are not automatically trusted.

Filters: `id`, `path`, `method`, `state`, and `event` accept comma-separated exact values,
case-insensitively. `status` accepts HTTP ranges on `onWebResponse` and pack status names on
`onWebPackStatus`. Only use filters whose fields are present on that event.

## Placeholders

Web keeps its existing placeholder prefix, **`<addon.starscript.web.`**, so scripts written
for the former addon keep working. For PlaceholderAPI, replace dots with underscores and use
the `starscript` expansion, for example **`%starscript_addon_starscript_web_status%`**.

| Mythic placeholder | Value |
|---|---|
| `<addon.starscript.web.id>` | Selected HTTP result ID |
| `<addon.starscript.web.state>` / `<addon.starscript.web.status>` | Request state / HTTP status |
| `<addon.starscript.web.body>` / `<addon.starscript.web.headers>` | Response body / headers JSON |
| `<addon.starscript.web.url>` / `<addon.starscript.web.method>` | Request URL / method |
| `<addon.starscript.web.error>` / `<addon.starscript.web.elapsed>` | Error type / elapsed milliseconds |
| `<addon.starscript.web.bytes>` / `<addon.starscript.web.file>` / `<addon.starscript.web.version>` | Transferred size / downloaded filename / HTTP version |
| `<addon.starscript.web.json>` | Last updated JSON document |
| `<addon.starscript.web.socket.FIELD>` | Last socket event: `id`, `state`, `event`, `body`, `code`, `reason`, `error` |
| `<addon.starscript.web.file.FIELD>` | Last publication result or selected file: `id`, `url`, `hash`, `bytes`, `state`, `error` |
| `<addon.starscript.web.pack.id>` / `<addon.starscript.web.pack.status>` | Last updated pack ID / client status |
| `<addon.starscript.web.server.running>` / `<addon.starscript.web.server.url>` | Listener state / configured public URL |

Values resolve per viewer and return an empty string when no corresponding state exists.
Viewer-less placeholders use server scope. `webfile` selects a shared hosted file for the target
viewer's file placeholders. `webselect{scope=global;id=...}` explicitly selects a shared HTTP
result for that viewer. Placeholders do not make network requests.

## Limits and lifecycle

Defaults allow 16 outgoing HTTP requests, 256 cached entries per state category, 256 KiB text
bodies, 64 MiB downloads, 64 published files and a 256 MiB hosting cache. The listener uses
8 workers, a bounded queue, a 256 KiB incoming body limit and a 5-second dynamic reply timeout.
Hosted file transfers have a separate `Server.TransferTimeoutSeconds` limit, default 120 seconds.
WebSockets default to 16 connections, 256 KiB messages and 32 queued sends per connection.
These limits can be changed in Web support's config. Oversized bodies are rejected during transfer.
Live events have a bounded queue too; overload can cause a rejected operation or a timed-out
dynamic request rather than an unbounded backlog on the Minecraft server thread.

Shutdown closes the listener, pending requests, sockets and worker executors. Source files and
completed downloads remain on disk. Routes, cached responses and publication registrations
are rebuilt by your startup scripts. Removing a script on reload does not automatically remove
routes or publications it previously created: call `webunroute` / `webunhost`, or restart.

## Examples

Download [web-addon.yml](examples/web-addon.yml) for a standalone health endpoint, an
authenticated JSON echo route, a player HTTP command, JSON webhook payload construction,
and resource-pack hosting and delivery. It is not installed with the base plugin.

## See Also

- [Addon API](AddonAPI)
- [Scripts](Skills-Scripts)
- [Tablists](Skills-Tablists)
- [Placeholders](Skills-Placeholders)
