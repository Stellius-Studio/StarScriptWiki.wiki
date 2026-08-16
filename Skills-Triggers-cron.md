## Description
Fires on a wall-clock schedule using a standard Unix 5-field cron expression — the same syntax
as a real crontab. Not a Bukkit event, and not the same as [timer](Skills-Triggers-timer)'s
tick-count interval: `~onCron` schedules by actual clock time (e.g. "daily at midnight"),
`~onTimer` schedules by a fixed number of ticks since the last fire.

Cron expressions have a minimum granularity of 1 minute. If you need sub-minute precision, use
[timer](Skills-Triggers-timer) instead.

A single shared task checks every bound `~onCron` script once per real second — not one task per
script — so adding more cron-triggered scripts doesn't add more scheduled tasks.


## Config
| Attribute | Description                                                                  | Default |
|-----------|-------------------------------------------------------------------------------------|---------|
| time      | A Unix 5-field cron expression: `minute hour day-of-month month day-of-week`. **Required** — the binding is silently skipped with a warning if missing or not a valid expression. Quote it (the value contains spaces). | none |

The timezone expressions are evaluated in is set server-wide via `Cron.Timezone` in
`config.yml` (an IANA zone ID like `America/New_York`) — empty (the default) uses the server's
own system timezone.


## Skill Variables
None.


## Examples
```yaml
# Daily at midnight.
DailyReset:
  Skills:
  - broadcast{m="<gold>Daily reset!"} @onlineplayers ~onCron{time="0 0 * * *"}
```

```yaml
# Every 15 minutes.
PeriodicAnnouncement:
  Skills:
  - broadcast{m="<gray>Remember to vote!"} @onlineplayers ~onCron{time="*/15 * * * *"}
```

```yaml
# 9am on weekdays only.
WeekdayMorningEvent:
  Skills:
  - broadcast{m="<aqua>Weekday event starting!"} @onlineplayers ~onCron{time="0 9 * * MON-FRI"}
```

```yaml
# The 1st of every month at midnight.
MonthlyPayout:
  Skills:
  - broadcast{m="<green>Monthly rewards have been distributed!"} @onlineplayers ~onCron{time="0 0 1 * *"}
```


## See Also
- [timer](Skills-Triggers-timer) — tick-count interval scheduling instead of wall-clock cron scheduling.
- [serverStart](Skills-Triggers-serverStart) — fires once, at plugin startup.
