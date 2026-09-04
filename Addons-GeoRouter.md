## Introduction
GeoRouter is a two-part official addon: **StarScriptGeoRouter** (a Velocity proxy plugin) does
GeoIP lookups on connecting players and applies country-based routing, then hands that data to
**StarScriptGeoRouterAddon** (a StarScript-managed backend addon) so scripts can react to it. The
two talk over plugin messaging and/or Redis; see [Setup](#setup) below for what to install where.

This page documents the backend addon's script-facing surface (placeholders, condition, and
mechanics). For the proxy plugin's own config (GeoIP provider choice, routing table, database
refresh), see its `config.yml`, which is generated with commented defaults on first run.


## Setup
1. Install **StarScriptGeoRouter** on your Velocity proxy (`plugins/` like any other Velocity
   plugin). On first run it writes `plugins/starscriptgeorouter/config.yml`; fill in either
   `geoip.ip2location.download-token` or `geoip.maxmind.account-id`/`license-key`, matching
   whichever provider you set `geoip.provider` to.
2. Drop **StarScriptGeoRouterAddon**'s jar into `plugins/StarScript/addons/` on every backend
   server (it's a StarScript-managed addon, not a standalone plugin, see
   [Addon API](AddonAPI#as-a-starscript-managed-addon) for what that means). It writes its own
   `plugins/StarScript/addons/StarScriptGeoRouterAddon/config.yml` on first run.
3. If you want the Redis transport (recommended for a network where a player's GeoIP data should
   be available across every backend, not just the one they land on), enable
   `transport.redis.enabled: true` in **both** config files, pointing at the same Redis instance,
   with matching channel names. Plugin messaging works with zero extra setup and is enabled by
   default; Redis is optional, for larger networks.


## Placeholders
Resolved per-viewer (the player being asked about); returns an empty string if no GeoIP data has
arrived for that player yet (e.g. queried before they've fully connected, or the proxy never
resolved their IP).

| Placeholder | Description |
|---|---|
| `<addon.starscriptgeorouteraddon.country>` | ISO country code, e.g. `US` |
| `<addon.starscriptgeorouteraddon.countryname>` | Full country name, e.g. `United States` |
| `<addon.starscriptgeorouteraddon.region>` | Region/subdivision name (empty if the proxy's `geoip.scope` is `COUNTRY`) |
| `<addon.starscriptgeorouteraddon.city>` | City name (empty if the proxy's `geoip.scope` is `COUNTRY`) |
| `<addon.starscriptgeorouteraddon.routedserver>` | Which backend the proxy actually sent the player to |

Also available via PlaceholderAPI (if installed) as `%starscript_addon_starscriptgeorouteraddon_country%` etc.

```yaml
AnnounceOrigin:
  Skills:
  - message{m="<gray>Welcome from <addon.starscriptgeorouteraddon.countryname>!"} @self ~onJoin{delay=20}
```


## Condition: `geoipcountry`
```yaml
- message{m="<gold>Howdy, y'all!"} @self ~onJoin{delay=20} ?geoipcountry{value=US}
```
Checks the caster's cached country code against `value=`, a comma-separated list of ISO country
codes, matching any one of them. Fails (returns `false`) if no GeoIP data has arrived for that
player yet, same as an empty placeholder. This is a race with the proxy's own lookup, so don't
gate anything time-critical on it without a `delay=` on the trigger to give the data a moment to
arrive first.

| Attribute | Description | Default |
|---|---|---|
| value | Comma-separated ISO country code(s) to match | none (required) |


## Mechanics

### `georoute`
```yaml
- georoute{server=lobby-eu} @self ?geoipcountry{value=DE,FR,ES}
```
Sends a routing override back to the proxy for the casting player, asking it to move them to
`server=` right now. Requires the caster to be a real connected player, and no-ops (returns
`INVALID_TARGET`) for a server-origin cast. The target name must match a server the proxy actually
knows about (its own `try=`/servers list), or the proxy logs a warning and ignores the request.

| Attribute | Description | Default |
|---|---|---|
| server | Registered server name on the proxy to move the player to | none (required) |

### `georeject`
Alias: `georejectconnection`
```yaml
- georeject{reason="<red>Access restricted in your region."} @self ?geoipcountry{value=KP}
```
Sends a routing override back to the proxy asking it to disconnect the casting player with
`reason=` as the shown message. Same caster requirement as `georoute`.

| Attribute | Description | Default |
|---|---|---|
| reason | Message shown to the disconnected player | `"Disconnected by server policy."` |

Both mechanics send over whichever transport is enabled (plugin messaging preferred if both are
on, since it's instant and needs no round trip). If neither transport is enabled in the addon's
own `config.yml`, both mechanics log a warning and do nothing.


## See Also
- [Addon API](AddonAPI): the general developer-facing API both halves of this addon are built on.
- [Placeholders](Skills-Placeholders): how addon-namespaced placeholders like these fit into the wider placeholder system.
- [Conditions](Skills-Conditions): StarScript's own built-in conditions.
