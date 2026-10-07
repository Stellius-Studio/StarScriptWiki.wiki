## Introduction

This worked example asks a skill for a list of prices and their total, then displays each
price and sends the workshop quote to an online player chosen in the command. It does not
charge items or currency. The example is not bundled into the base plugin.

Save the YAML below as `plugins/StarScript/scripts/workshop-quotes.yml`, then run
`/ss reload`. Grant `workshop.quote` to users of the quote command. The label command is
unrestricted. No custom item packs or third-party item providers are required.

Start with [Skills That Give Back a Result](Skills-Functions) for a smaller example.
This example uses the new `skillresult` and `sendresult` names and needs an updated plugin build.

## Configuration

```yaml
WorkshopQuoteCommand:
  Commands:
  - name: workshop quote
    aliases: [wquote]
    permission: workshop.quote
    console: false
    cooldown: 1
    arguments:
    - name: recipient
      type: player
    - name: multiplier
      type: int
      default: 2
      min: 1
      max: 5
  Skills:
  - skillresult{skill=WorkshopPrices;arg.multiplier=$arg-multiplier;into=quote}
  - collection{op=get;var=quote;key=prices;into=prices}
  - collection{op=get;var=quote;key=total;into=total}
  - collection{op=foreach;var=prices;skill=WorkshopShowPrice}
  - |-
    message{m="Quote for <skill.var.sender-name>: prices <skill.var.prices>, total <skill.var.total>."} @Value{var=arg-recipient;targetself=true}

WorkshopPrices:
  Parameters:
    multiplier: {type: int, min: 1, max: 5}
  Returns: map
  Skills:
  - collection{op=list;var=prices;value=[3,1,2];type=int}
  - collection{op=sort;var=prices}
  - collection{op=transform;var=prices;expression="<skill.var.entry>*<skill.var.param-multiplier>";type=int}
  - collection{op=reduce;var=prices;reduce=sum;type=int;into=total}
  - collection{op=map;var=quote;value={"prices":"$prices","total":"$total"}}
  - sendresult{value=$quote}

WorkshopShowPrice:
  Parameters:
    value: int
  Returns: void
  Skills:
  - |-
    message{m="<gray>Component cost: <skill.var.param-value>"} @self

WorkshopLabelCommand:
  Command:
    name: workshop label
    console: false
    arguments:
    - {name: label, type: text, greedy: true}
  Skills:
  - |-
    message{m="Workshop label: <skill.var.arg-label>"} @self
```

## Usage

Replace `Alex` with an online player's name:

```text
/workshop quote Alex
/workshop quote Alex 3
/workshop label "Alex's Workshop" open for business
```

The default multiplier produces prices `[2,4,6]` and total `12`. A multiplier of `3`
produces `[3,6,9]` and total `18`. Component messages go to the sender; the quote goes to
the selected recipient, including the sender if selected. Invalid multipliers or offline
recipients fail before execution. Tab completion suggests routes and online players.

## Validation and tracing

```text
/ss validate WorkshopQuoteCommand
/ss trace next WorkshopQuoteCommand
/workshop quote Alex 3
/ss trace last
```

Validation reports the variable-based multiplier as checked at runtime. The trace shows
the real command cast, the nested function, collection operations, return and target UUIDs.
It does not run the command a second time.

## See Also

- [Custom Commands](Skills-CustomCommands)
- [Skills That Give Back a Result](Skills-Functions)
- [Lists and named values](Skills-Mechanics-collection)
- [Value targeter](Skills-Targeters-Value)
