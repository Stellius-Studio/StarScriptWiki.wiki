# onlineplayers

`@onlineplayers` selects every online player on the current server, including the caster,
creative players and spectators. MythicMobs' global creative/spectator target exclusions
are bypassed for this selector. This changes selection, not Minecraft's immunity rules:
selecting a creative player does not make them take ordinary damage.

```yaml
Announcement:
  Skills:
  - 'message{m="<gold>The event is starting!"} @onlineplayers'
```

Use [`@clienttype`](Skills-Targeters-clienttype) for client type/version filters.
Neither selector changes MythicMobs' native `@everyone`.

## Across servers

Put `scope=network` on an ordinary skill line to send it through the shared
database. Plain `@onlineplayers` and `scope=local` remain local. Available in Free and Premium;
PacketEvents is not required for network delivery.

```yaml
NetworkAnnouncement:
  Skills:
  - 'message{m="<gold>Hello from <skill.var.network-source-server>!"} @onlineplayers{scope=network}'
  - 'skill{s=WelcomeEffect} @onlineplayers{scope=network}'
```

Enable this on every participating backend, using the same MySQL database and `Network`,
and a different `ServerId` on each server:

```yaml
Storage:
  Type: MYSQL
  MySQL:
    Host: database.internal
    Port: 3306
    Database: starscript
    Username: starscript
    Password: 'your-database-password'
    PoolSize: 5
NetworkSkills:
  Enabled: true
  Network: main
  ServerId: survival
  CastTtlSeconds: 15
  ServerTimeoutSeconds: 10
```

Restart after changing these settings. No Velocity/Bungee plugin is needed. The database
and network name define membership; StarScript does not discover proxy membership itself.
A duplicate live server ID is rejected. SQLite, MongoDB and Redis are not used by this feature.

StarScript compiles these lines in its own scripts and in loaded MythicMobs mob/skill
queues, including packs, at startup and reload. Addon-owned item/enchantment queues and
mechanics created dynamically by another plugin should call a named StarScript or MythicMobs
entry skill containing the network line. Their private execution objects are not replaced
or continuously scanned.

## Execution context

Each selected player becomes the caster, trigger and target on their own server, including
players on the sending server. `<caster.name>` and `<target.name>` therefore refer to that
recipient. Use these skill variables for the sender:

- `<skill.var.network-source-server>`
- `<skill.var.network-source-caster>` (UUID)
- `<skill.var.network-source-caster-name>`

Up to 64 scalar skill variables are copied with the request. Entity objects, locations,
collections and caster/global variable registries are not transferred. Mechanics that need
the original damage event or another live event object cannot use that event remotely. All required plugins
and named skills must already exist on the receiving servers. Conditions, chance, cooldown,
delay and repeat on the line run there for each recipient; conditions on the enclosing
StarScript entry skill still gate the original invocation.

Network selection accepts `scope` only. Put per-recipient conditions on the mechanic line.
A received cast cannot send another network cast through inherited skill metadata, which
prevents recursive broadcasts. Client filtering remains local to `@clienttype`.

## Delivery behavior

Servers publish online player sessions and poll once per second. Recently joined players
may take one poll to appear. A player must still be in the same login session at delivery;
requests do not follow server switches, wait for reconnects or reach offline players.
Inactive servers expire after `ServerTimeoutSeconds`.

Unstarted deliveries expire after `CastTtlSeconds`. The queue is bounded and only 32 recipient
casts start per tick. Overload and database failures are logged. Delivery is claimed before
execution, so duplicate polling cannot repeat it. A crash after claiming can lose that cast;
this is not a transaction or a guaranteed-delivery system for purchases or rewards.
