# Geyser and Floodgate

Give Bedrock players native menus, check their controls and device, and react to their forms
and emotes from StarScript. This integration is built into **StarScript Premium**.
Free does not load it.

```yaml
BedrockWelcome:
  Skills:
    - geyserform{id=welcome} @self ~onGeyserJoin{delay=20}

OpenBedrockSettings:
  Skills:
    - geyserform{id=settings} @self ~onGeyserFormSubmit{id=welcome;button-id=settings}
```

## Setup

1. Install StarScript Premium and leave `Geyser.Enabled: true` in StarScript's `config.yml`.
2. Install Geyser-Spigot and/or Floodgate in the server's regular `plugins/` directory.
   The integration uses Geyser API 2.9.4 and Floodgate API 2.2.5. At least one provider must
   be installed on this backend to provide player data.
3. Restart. A fresh install creates `plugins/StarScript/geyser/forms.yml`.
   Remove the old Geyser addon JAR from `plugins/StarScript/addons/`; leftover copies are skipped.
   Keep its data folder: if `geyser/` does not exist, StarScript reuses
   `plugins/StarScript/addons/StarScriptGeyser/`, including its forms.
4. Copy `examples/geyser-support.yml` from the StarScript Premium JAR into
   `plugins/StarScript/scripts/` and use `/ss reload`. The example is not installed automatically.

The paths below describe a fresh install. On an upgrade, edit the forms in the existing
addon data folder unless you have moved that folder to `plugins/StarScript/geyser/` while
the server is stopped. Restart after changing `Geyser.Enabled`.

Free does not bundle the forms or example, or create a `geyser/` folder, even with
`Geyser.Enabled: true`. On Premium, `Geyser.Enabled: false` prevents the integration from
starting or creating its files. Existing forms are kept when disabling it or changing
editions. See [edition configs and generated files](Free-and-Premium#configuration-and-generated-files)
and [addon upgrade instructions](Free-and-Premium#upgrading-from-the-web-or-geyser-addon).

For a proxy setup, install Floodgate on this backend, enable `send-floodgate-data` on the
proxy's Floodgate, and use the same Floodgate key on the proxy and backend. See the
[official Floodgate setup requirements](https://geysermc.org/wiki/floodgate/api/).

| Feature | Geyser on this Paper server | Floodgate backend with Geyser on a proxy |
|---|---|---|
| Join/quit, client data, conditions, linked accounts | Yes | Yes, with forwarding configured |
| Simple, modal and custom forms, responses, transfer | Yes | Yes, with forwarding configured |
| Emote trigger, close form, camera shake, fog, ping/protocol | Yes | Requires local Geyser |

API libraries are compile-only. Each provider resolves its API and Cumulus classes through
the plugin that owns them, so both providers remain optional and neither API is bundled into StarScript.

## Mechanics

Mechanics target a player with `@self` or another player targeter. Without a targeter they use
the caster. An explicit non-player/location target is rejected. Bedrock operations return
`CONDITION_FAILED` for unsupported players or unavailable providers. A successful form or
transfer means the API accepted the request; it does not prove the client displayed it or
connected to the destination. Invalid configuration sets `<skill.var.geyser-error>`.

| Mechanic | Parameters and defaults |
|---|---|
| `geyserform` | `id=welcome`, `timeout=2400` ticks; sends a named form from `forms.yml` |
| `geysersimpleform` | `id=simple`, `title=`, `content=`, `buttons=OK`; separate buttons with `\|`; `timeout=2400` |
| `geysermodalform` | `id=confirm`, `title=`, `content=`, `button1=Yes`, `button2=No`, `timeout=2400`; result IDs are `yes` and `no` |
| `geysercloseform` | Closes the local Geyser player's current form, including one opened by another plugin |
| `geyserformresult` | `id=` (optional), `field=status`, `var=geyserresult`; copies a field from this player's last StarScript form reply into a skill variable |
| `geyserdata` | `field=device`, `var=geyserdata`; copies a client data field into a skill variable |
| `geysertransfer` | Required `address=`, `port=19132`; destination must be a Bedrock/Geyser endpoint |
| `geysercamerashake` | `intensity=0.5` (greater than 0, at most 4), `duration=1` seconds (greater than 0, at most 60), `type=positional` or `rotational`; local Geyser |
| `geyserstopcamerashake` | Stops local Geyser camera shake |
| `geyserfog` | Required `ids=minecraft:fog_hell`; comma-separated fog IDs, local Geyser |
| `geyserremovefog` | `ids=`; removes named fogs, or all fogs when empty, local Geyser |
| `geyserreloadforms` | Reloads `forms.yml`; a parse/validation failure preserves the previous definitions |

Use a Bedrock address with `geysertransfer`, not a BungeeCord/Velocity server name. Existing
StarScript proxy connection mechanics are appropriate for moving between Java backend servers.

```yaml
  Skills:
    - geyserdata{field=input;var=controls} @self
    - |-
      message{m="Your controls: <skill.var.controls>"} @self
    - geysercamerashake{intensity=0.25;duration=1;type=positional} @self
```

## Conditions

| Condition | Meaning |
|---|---|
| `isgeyserplayer` | Detected through local Geyser or Floodgate |
| `isfloodgateplayer` | Detected through the backend Floodgate API |
| `isgeyserlinked` | Bedrock player linked to a Java account |
| `haslocalgeyser` | This player's connection is available through local Geyser |
| `geyserdevice{value=android}` | Matches device/platform |
| `geyserinput{value=touch}` | Matches input mode |
| `geyserui{value=pocket}` | Matches UI profile |
| `geyserlanguage{value=en_us}` | Matches language code |
| `geyserversion{value=1.21.130}` | Exact reported client version, not a version range |
| `hasgeyserform{id=welcome}` | This player has a pending StarScript form; omit `id` to match any |

Value filters accept comma-separated alternatives and ignore case. All conditions fail for
non-players, Java players, missing data or unavailable integrations. `hasgeyserform` tracks
only this integration's pending request, not menus opened by other plugins.

Device values use Geyser/Floodgate enum names such as `GOOGLE`, `IOS`, `UWP`, `WIN32`, `NX`,
`PS4`, `XBOX`, `OSX`, `AMAZON`, `TVOS`, `GEARVR`, `HOLOLENS`, `WINDOWS_PHONE`, `DEDICATED`
and `UNKNOWN`; local Geyser also exposes `LINUX` when supported. Filters additionally accept
`android` for `GOOGLE`, `windows` for `UWP`, `switch`/`nintendo_switch` for `NX`,
`playstation` for `PS4`, and `macos` for `OSX`.
Input values are `KEYBOARD_MOUSE`, `TOUCH`, `CONTROLLER`, `VR`, `UNKNOWN`.
`keyboard`/`mouse_keyboard` and `gamepad` are accepted aliases. UI values are `CLASSIC` and `POCKET`.
These are client-reported values, not a permission or authentication check.

```yaml
TouchWelcome:
  Conditions:
    - geyserinput{value=touch} true
  Skills:
    - message{m="Touch-friendly menus are available here."} @self ~onGeyserJoin
```

## Triggers and response values

| Trigger | When it runs |
|---|---|
| `~onGeyserJoin` | A Bedrock player joins this Paper server; supports `firstjoin=true` |
| `~onGeyserQuit` | A Bedrock player leaves this Paper server; uses their cached client data |
| `~onGeyserEmote{emote=...}` | Local Geyser receives an emote; optional exact emote ID filter |
| `~onGeyserFormSubmit{id=settings}` | A valid reply to a form sent by this integration |
| `~onGeyserFormClose{id=settings}` | The form is closed, server-closed, or its response times out |
| `~onGeyserFormInvalid{id=settings}` | Cumulus or the integration rejects the form response |

All triggers accept filters for applicable fields: `id`, `type`, `status`, `button-id`,
`emote`, `device`, `input`, `ui`, `language`. Missing fields cannot match a nonempty filter.
Filters are literal comma-separated alternatives. These events are synchronous notifications;
they cannot cancel login, disconnect, or the original Geyser emote event.

Common event variables are `<skill.var.geyser-device>`, `geyser-input`, `geyser-ui`,
`geyser-language`, `geyser-version`, `geyser-username`, `geyser-xuid`, `geyser-linked`,
`geyser-local`, `geyser-floodgate` and `geyser-bedrock`, each under `<skill.var.NAME>`.
Join adds `geyser-first-join`; emotes add `geyser-emote`.

Form events add `geyser-id`, `geyser-type`, and `geyser-status`. Status is `submitted`,
`closed`, `invalid` or `timeout`. Simple/modal submissions add `geyser-button` (zero-based),
`geyser-button-id` and `geyser-button-text`. Custom submissions add `geyser-field-ID` for
each non-label component. Dropdowns and step sliders also add `geyser-field-ID-text`.
Inputs are strings, toggles booleans, sliders numbers, and choice fields zero-based indices.

```yaml
SettingsChosen:
  Skills:
    - |-
      message{m="Menu: <skill.var.geyser-field-menu-text>. Hints: <skill.var.geyser-field-hints>"} @self ~onGeyserFormSubmit{id=settings}
```

Use event variables inside response triggers. To read the last reply later, use
`geyserformresult{id=settings;field=field-menu-text;var=menu} @self`. Its `field` names omit
the `geyser-` prefix. Failed lookups leave the destination variable unchanged.

## Defining forms

Edit `plugins/StarScript/geyser/forms.yml` and call `geyserreloadforms` from
a script, or restart. `/ss reload` reloads scripts only. Forms already sent keep the original
definition and callback. Text placeholders resolve at send time; numeric defaults and IDs
must be valid when the file loads. Quote YAML IDs such as `'yes'` and `'no'`.

```yaml
forms:
  feedback:
    type: custom
    title: 'Feedback from <target.name>'
    components:
      - type: label
        text: 'Tell us what you think.'
      - id: comment
        type: input
        text: 'Comment'
        placeholder: 'Type here'
        default: ''
      - id: recommend
        type: toggle
        text: 'Would you recommend this server?'
        default: true
```

Supported component types: `label`, `input`, `toggle`, `dropdown`, `slider`, `step-slider`.
Dropdown/step-slider components use `options: [...]` and an integer `default`.
Sliders use `min`, `max`, `step`, `default`. See the shipped `forms.yml` for every component,
simple forms with button images (`image-type: path` or `url`), and modal confirmations.

Only one StarScript form is pending per player. A second send returns `CONDITION_FAILED` until
the first replies, closes or expires. The default timeout is 2400 ticks, configurable from
20 to 72000 ticks. A timeout forgets the callback and fires a close event with
`status=timeout`; it does not close the client UI. Late replies are ignored. Form results
are held in memory, replaced by the next successful send, and cleared on quit or disable.
Logout/reconnect, timeout and plugin shutdown invalidate earlier callbacks. No player,
inventory, world or script callback work is done on Geyser's network threads.

IDs are limited to 1-64 letters, numbers, underscores or hyphens. Forms allow at most 128
buttons/components/options per list and 8192 characters per text field. Replies with input
strings longer than 4096 characters are rejected. Invalid replies never run submit triggers.
Input fields remain untrusted player text; the integration never executes them as commands.

## Placeholders

The integration keeps the former addon's placeholder names for compatibility:

```text
<addon.starscript.geyser_device>
<addon.starscript.geyser_input>
%starscript_addon_starscript_geyser_device%
```

Available suffixes: `bedrock`, `floodgate`, `local`, `username`, `xuid`, `device`, `input`,
`ui`, `language`, `version`, `linked`, `from_proxy`, `ping`, `protocol`.
`from_proxy` requires Floodgate; `ping` and `protocol` require local Geyser. The boolean
flags `bedrock`, `floodgate`, `local`, `linked` return `false` for an unavailable player;
other unavailable fields return empty text. PlaceholderAPI syntax requires PlaceholderAPI.

API references: [Geyser API](https://geysermc.org/wiki/geyser/api/),
[Floodgate API](https://geysermc.org/wiki/floodgate/api/),
[forms](https://geysermc.org/wiki/geyser/forms/),
[events](https://geysermc.org/wiki/geyser/events/).
