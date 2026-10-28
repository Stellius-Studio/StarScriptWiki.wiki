## Description

`~onRedisSignal` reacts to Redis key notifications or Pub/Sub messages in both
editions. It uses the connection configured under `Storage.Redis`; enable Redis
and restart StarScript before using it.

```yaml
Storage:
  Redis:
    Enabled: true
    Host: localhost
    Port: 6379
    Password: ""
    Database: 0
    Signals:
      QueueCapacity: 2048
      MaxPerTick: 128
```

## Watch keys

Enable keyspace notifications on the Redis server. For example, this Redis command
enables the `K` keyspace channel and the event classes included by `A`:

```text
CONFIG SET notify-keyspace-events KA
```

Persist the equivalent `notify-keyspace-events KA` setting in `redis.conf` if it
should survive a Redis restart. Choose narrower event classes when appropriate.
StarScript checks the setting when possible and warns if `K` is missing; it never
changes the Redis server's configuration. If its Redis account cannot run
`CONFIG GET`, subscriptions still start and a warning asks you to check manually.

```yaml
WatchArenaState:
  Skills:
  - consolemessage{m="Redis key <skill.var.event-key> received <skill.var.event-operation>"} ~onRedisSignal{key=arena:state;event=set,del}

WatchSharedVariables:
  Skills:
  - consolemessage{m="Redis variable changed: <skill.var.event-key>"} ~onRedisSignal{keypattern=starscript:var:*;event=hset,del}
```

Redis key names are case sensitive. `key=` matches a literal key, including any
`*`, `?`, brackets or backslashes in its name. `keypattern=` uses Redis glob syntax,
such as `arena:*`. Neither selector supports runtime placeholders. With no
selector, the trigger watches every key in the configured database.

`event=` (alias `operation=`) accepts comma-separated Redis notification names,
case insensitive, or `*` for all operations. The default is `*`. Examples include
`set`, `hset`, `del`, `expire` (a timeout was assigned), and `expired` (the key
actually expired). Key watches use `__keyspace@<Database>__:` and therefore cover
only the configured database. `setredis`/`addredis` eventually issue `hset`;
`unsetredis` issues `del` if the key exists. External clients' changes are covered
too, provided Redis publishes their event class.

The stored-variable key format is `starscript:var:<owner>:<name>`. Global scope
has an empty owner: `starscript:var::announcement`. Player and custom scopes use
their owner UUID. Writes from variable mechanics persist asynchronously, so the
notification arrives after the Redis write, rather than during the mechanic's cast.

## Listen to channels

```yaml
NetworkAnnouncement:
  Skills:
  - broadcast{m="<skill.var.event-message>"} @onlineplayers ~onRedisSignal{channel=network:announcement}
```

Another Redis client can send this message:

```text
PUBLISH network:announcement "The arena is opening"
```

Use `channelpattern=network:*` to subscribe with a Redis glob. `channel=` matches
a literal channel. Channel watches do not require keyspace notifications. Redis
Pub/Sub channels span logical databases, so `Storage.Redis.Database` does not
restrict channel messages. `event=` filters are for key watches only.

## Attributes

| Attribute | Meaning | Default |
| --- | --- | --- |
| `key` | Literal Redis key | none |
| `keypattern` | Redis glob for keys | `*` when no selector is supplied |
| `channel` | Literal Pub/Sub channel | none |
| `channelpattern` | Redis glob for Pub/Sub channels | none |
| `event`, `operation` | Key notification names, comma separated | `*` |
| `delay` | Server ticks to wait after receiving the signal | `0` |

Supply at most one of the four selectors. Empty selectors and conflicting
selectors produce script-load errors. A disabled or unavailable Redis backend
also produces a script-load error for each binding.

## Skill variables

Read these as `<skill.var.event-key>`, for example.

| Variable | Meaning |
| --- | --- |
| `event-source` | `REDIS` |
| `event-mode` | `KEYSPACE` or `PUBSUB` |
| `event-key` | Changed key; empty for channel messages |
| `event-channel` | Redis channel that delivered the signal |
| `event-pattern` | Actual Redis subscription pattern, including the keyspace prefix for key watches |
| `event-message` | Pub/Sub message text; operation name for key watches |
| `event-operation` | Redis operation name for key watches; `message` for channel messages |
| `event-database` | Configured database index; does not scope Pub/Sub messages |

## Delivery and timing

Subscriptions use one dedicated connection outside the variable-store pool.
Detection runs off-thread; skill execution runs on the server thread. Identical
subscription patterns share one subscription, and each matching binding runs
once per delivered notification. Distinct overlapping bindings each run.

These are server-level signals: there is no triggering player or entity. The
virtual caster is anchored at the first world's spawn when available. Use an
explicit targeter such as `@onlineplayers` when sending players a message.
`cancel=` cannot undo a Redis command or suppress its publication; `sync=` and
event priorities have no effect on Redis delivery. `delay=` is supported.

Reloading scripts closes subscriptions, cancels delayed dispatches and discards
queued notifications from the old bindings. Disconnections reconnect with a
backoff of 1 to 30 seconds. Redis Pub/Sub does not replay messages missed during
startup, reload or an outage. Expiration notifications occur when Redis removes
the key, which can be later than its nominal expiry time.

`QueueCapacity` limits pending notifications and `MaxPerTick` limits how many
notifications are processed per server tick. A full queue drops incoming
notifications and logs the dropped count at most once every five seconds. These
limits count notifications, not the number of bindings or mechanics they run.

Key notifications report operations, not value diffs: there is no old/new-value
snapshot, and an operation can notify even if the final value is unchanged.
Existing `getredis` reads use StarScript's local variable cache; a signal does
not refresh that cache. For cross-server payload delivery, publish the desired
data on a channel and use `event-message`.

See the [Redis keyspace notification reference](https://redis.io/docs/latest/develop/pubsub/keyspace-notifications/)
for event classes and command-specific notification behavior.
