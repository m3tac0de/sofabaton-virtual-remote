![HEADER](https://raw.githubusercontent.com/m3tac0de/sofabaton-virtual-remote/main/screenshots/virtualremote-header.png)

# Sofabaton Virtual Remote for Home Assistant

[![Marketplace / HACS](https://img.shields.io/badge/Marketplace%20%2F%20HACS-Available-green.svg)](#-installation)
![Version](https://img.shields.io/badge/version-0.3.0-blue)

A highly customizable virtual remote for your lovelace dashboard. It works with the **Sofabaton X1, X1S, and X2** remotes.

> [!NOTE]
> This is an unofficial community project and is not affiliated with or endorsed by Sofabaton.

## ⚠️ Before installing

> [!IMPORTANT]
> **Using the Sofabaton X integration? Then don't install this card.** Sofabaton X already includes the Virtual Remote and updates it with each integration release. Just add **Sofabaton Virtual Remote** from the dashboard card picker. A separately installed copy replaces the included card and stops updating with the integration.

The card only draws the remote; an integration does the talking to the hub through Home Assistant. That integration has to be installed and working before you can use the card. Use **Marketplace** on Home Assistant 2026.11 or newer, or **HACS** on older supported versions. The repository buttons below work with both.

- **[X1, X1S, X2]** The **Sofabaton X** integration includes this card. Install and configure it via [Marketplace / HACS](https://my.home-assistant.io/redirect/hacs_repository/?owner=m3tac0de&repository=home-assistant-sofabaton-x1s&category=integration) or [`Github`](https://github.com/m3tac0de/home-assistant-sofabaton-x1s), and there is nothing else to install.
- **[X2]** The **Official Sofabaton Hub** integration does not include the card. Install and configure it via [Marketplace / HACS](https://my.home-assistant.io/redirect/hacs_repository/?owner=yomonpet&repository=ha-sofabaton-hub&category=integration) or [`Github`](https://github.com/yomonpet/ha-sofabaton-hub), then install this card as described under [Installation](#-installation).

Activity mode (including the X2 number pad), card styling, and hold-to-repeat work with both integrations. Device mode, per-device shortcuts, device power control, and configured hub long-press assignments require the **Sofabaton X integration 0.6.7 or newer** with **Persistent Cache** enabled.

## ✨ Features

- **It's your remote, in Home Assistant**: Mirrors how you've set up your physical remote. Control Activities, including their macros and favorites.
- **Works with all Sofabaton hubs**: Compatible with the Sofabaton X1, X1S, and X2 hubs.
- **Theming friendly**: Use flat, tinted, elevated, or glossy buttons, optionally add accent-tinted group panels, and follow your dashboard theme or apply a different theme to the card.
- **Custom Layouts**: Show only the button groups you need (Direction Pad, Volume, etc.), and create layouts per Activity or device.
- **Touchpad**: Swipe to move one step, tap anywhere for OK. On a touchscreen, a button in the Direction Pad's corner switches between the two. Turn the Direction Pad off to show only the touchpad; it then also works on a computer, with the mouse or the arrow keys. See [Touchpad](#touchpad).
- **Device mode** _(Sofabaton X integration only)_: Control any device configured on the hub using its button bindings, complete searchable command list, up to three custom shortcuts, and configured Power control. Device mode works independently of Activities. See [`docs/device_mode.md`](https://github.com/m3tac0de/sofabaton-virtual-remote/blob/main/docs/device_mode.md).
- **Long-press support** _(Sofabaton X integration only)_: Hold a supported button for 500 ms to send the long-press assignment configured on the hub. This works automatically when Persistent Cache is enabled.
- **Hold-to-repeat**: Hold a selected Volume, Channel, or Direction Pad button to send its command repeatedly, as on the physical remote. This is off by default, and you can choose which button groups take part.
- **Automation Assist**: Record keypresses in the virtual remote and receive ready-to-use YAML for your own dashboard or automations. X2 users can also create MQTT device triggers.
- **Responsive Design**: The card scales to however much space it has. Tweak its behavior by setting a maximum width.
- **Configure via the UI**: No need for YAML.

## 📸 Screenshots

<img src="https://raw.githubusercontent.com/m3tac0de/sofabaton-virtual-remote/refs/heads/main/screenshots/virtual-remote-01.png" width="220"> <img src="https://raw.githubusercontent.com/m3tac0de/sofabaton-virtual-remote/refs/heads/main/screenshots/virtual-remote-02.png" width="220"> <img src="https://raw.githubusercontent.com/m3tac0de/sofabaton-virtual-remote/refs/heads/main/screenshots/virtual-remote-03.png" width="220">

---

## 🚀 Installation

### Included with Sofabaton X

The **Sofabaton X** integration includes the card, sets it up for you and updates it with each integration release. Don't install the card separately: add it straight from the dashboard card picker.

**Installed the card separately in the past?** Remove that copy, so the card from the integration takes over again:

1. Open **Settings → Marketplace** (or **HACS** on Home Assistant 2026.10 or older), find **Sofabaton Virtual Remote** and remove it.
2. Restart Home Assistant, then reload your browser.

Your dashboards keep working, because the included card has the same name and reads the same settings. If you added the card by hand, delete its `/local/sofabaton-virtual-remote.js` dashboard resource and the file in `<config>/www/` instead.

### Official Sofabaton Hub: install the card

The **Official Sofabaton Hub** integration does not include the card, so you install it yourself in one of these ways.

#### Marketplace (Home Assistant 2026.11 or newer)

1. Go to **Settings → Marketplace**. Accept the Marketplace notice if this is your first visit.
2. Search for **Sofabaton Virtual Remote**, open its page, and select **Install**.
3. Review the version and confirm **Install**.
4. If Home Assistant asks for a restart, restart first. Reload your browser, then add **Sofabaton Virtual Remote** from the dashboard card picker.

Marketplace normally registers the dashboard resource automatically. If you manage resources in YAML, add the JavaScript module URL shown in the install dialog. New Marketplace resource URLs use `/local/community/`; existing `/hacsfiles/` URLs remain compatible, but follow any repair asking you to update a YAML resource URL. If your Home Assistant configuration had no `www` folder at startup, Marketplace asks for a restart before the resource can be served.

#### HACS (Home Assistant 2026.10 or older)

1. Open **HACS** in Home Assistant.
2. Search for **Sofabaton Virtual Remote** and select **Download**.
3. Reload your browser, then add the card from the dashboard card picker.

When upgrading Home Assistant to 2026.11, HACS installations migrate to Marketplace automatically. You do not need to reinstall the card.

#### Manual installation

1. Download the `sofabaton-virtual-remote.js` from the [latest release](https://github.com/m3tac0de/sofabaton-virtual-remote/releases/latest).
2. Upload it to your `<config>/www/` directory.
3. Add the resource to your Dashboard configuration:
   - **URL:** `/local/sofabaton-virtual-remote.js`
   - **Type:** `JavaScript Module`

---

## 🛠 Configuration

The card is best configured using the Visual Editor. Just add a new card to your dashboard and search for **Sofabaton Virtual Remote**.

Once in the card configuration panel, select your remote/hub from the dropdown. The dropdown will only contain remote entities that are compatible with the card, so you can't go wrong here.
After that, just play around with the settings.

If you prefer YAML, this is the minimal implementation. Replace `remote.x2_hub` with your actual remote entity ID from **Settings → Devices & services → Entities**. New IDs can include area names or follow your chosen entity-ID format. Upgrading to Home Assistant 2026.11 or changing a displayed name does not change existing entity IDs:

```yaml
type: custom:sofabaton-virtual-remote
entity: remote.x2_hub # the remote entity added by the Sofabaton integration.
```

### Card-wide options

These settings belong at the top level of the card configuration and apply in both Activity and Device modes. Layout visibility and ordering are listed separately below.

| Key | Type | Description | Default |
| --- | --- | --- | --- |
| `type` | string | Lovelace card type. | Required: `custom:sofabaton-virtual-remote` |
| `entity` | string | The `remote.` entity supplied by your Sofabaton integration. | Required |
| `max_width` | number / string / null | Maximum width: a number in pixels, or a CSS length such as `"100%"`. Use `0`, `null`, or `""` for no card-specific limit. The visual editor offers 230–1200 px; YAML also accepts the other forms. | `360` |
| `key_style` | string | Button style: `flat`, `tinted`, `elevated`, or `glossy`. Legacy `panel` is treated as flat buttons with tinted panels. | `flat` |
| `tinted_panels` | boolean | Accent-tinted backgrounds behind button groups; combines with any button style. | `false` |
| `theme` | string | Home Assistant theme for this card; empty follows the dashboard theme. | `""` |
| `background_override` | RGB list / object / null | Card background, for example `[33, 33, 33]` or `{r: 33, g: 33, b: 33}`. `null` uses the theme. The editor's background switch manages this value; `use_background_override` is not a saved setting. | `null` |
| `show_automation_assist` | boolean | Enable **General Options → Key capture**. | `false` |
| `hold_repeat` | object | Hold-to-repeat settings; see the table below. | `{}` |
| `layouts` | object | Activity layout defaults and per-Activity overrides; see below. | `{}` |
| `device_mode` | object | Device mode enablement, initial device, layouts, and shortcuts. Sofabaton X only; see the [complete Device mode reference](https://github.com/m3tac0de/sofabaton-virtual-remote/blob/main/docs/device_mode.md#configuration-reference). | Enabled when available |

`hold_repeat` has these fields:

| Field | Type | Description | Default |
| --- | --- | --- | --- |
| `enabled` | boolean | Enable repeated commands while holding selected controls. The first hold command fires after 400 ms, then every 250 ms until release. | `false` |
| `volume` | boolean | Repeat Volume Up/Down; Mute does not repeat. | `true` when enabled |
| `channel` | boolean | Repeat Channel Up/Down. | `true` when enabled |
| `dpad` | boolean | Repeat Up/Down/Left/Right; OK does not repeat. | `true` when enabled |

These are the only groups that support hold-to-repeat. It works with both integrations. Configured hub long-press assignments are a separate feature; see [Long-press support](#long-press-support).

### Activity layout options

Put shared layout settings in `layouts.default`, and overrides in `layouts["<activity id>"]`. Top-level layout keys remain supported: the order of precedence is built-in defaults, top-level layout keys, `layouts.default`, then the selected Activity's overrides. The visual editor saves shared settings under `layouts.default`.

Device layouts are independent and use `device_mode.layouts`; they do not inherit Activity layout settings. Styling, sizing, and other card-wide settings cannot be overridden per layout.

| Key | Type | Description | Default |
| --- | --- | --- | --- |
| `show_activity` | boolean | Show the Activity selector row. Hiding it also hides the mode switch in that row. | `true` |
| `show_device_toggle` | boolean | Show the Activity/Device mode switch when Device mode is available. Hiding the switch does not disable Device mode; use `device_mode.enabled` for that. | `true` |
| `show_dpad` | boolean | Show the Direction Pad. An available number pad, and the touchpad, can remain visible with this off. | `true` |
| `show_touchpad` | boolean | Offer the Direction Pad's touchpad. With `show_dpad` on, a device with a touchscreen gets a toggle in the Direction Pad's corner; with `show_dpad` off, the card shows only the touchpad, which also works on a computer with the mouse or the arrow keys. See [Touchpad](#touchpad). | `true` |
| `show_numpad` | boolean | Allow the X2 number pad when at least one numeric key is assigned. Open it with the dialpad button in the Direction Pad's corner. | `true` |
| `show_nav` | boolean | Show Back, Home, and Menu. | `true` |
| `show_volume` | boolean | Show Volume Up/Down and Mute. | `true` |
| `show_channel` | boolean | Show Channel controls. | `true` |
| `show_mid` | boolean | Legacy fallback for Volume and Channel when their individual switches are absent. Prefer `show_volume` and `show_channel`. | `true` |
| `show_media` | boolean | Show the playback controls (Rewind, Play/Pause, Fast Forward). | `true` |
| `show_dvr` | boolean | Show the X2 DVR, Pause, and Exit controls. | `true` |
| `show_colors` | boolean | Show Red, Green, Yellow, and Blue. | `true` |
| `show_abc` | boolean | Show the X2 A/B/C buttons. | `true` |
| `show_macros_button` | boolean | Show Macros, either as a drawer button or an inline row. | `true` |
| `show_favorites_button` | boolean | Show Favorites, either as a drawer button or an inline row. | `true` |
| `show_favorite_device_names` | boolean | Label Favorites with their device names. Requires Sofabaton X and Persistent Cache. | `false` |
| `mf_as_rows` | boolean | Show Macros and Favorites as separate scrollable rows instead of drawers. | `false` |
| `mf_row_visible_rows` | number | Visible button rows in each inline Macros/Favorites group before scrolling, from 1 to 6. Applies when `mf_as_rows` is `true`. | `2` |
| `group_order` | list | Order the groups using the names below. Omitted groups are appended in default order; use visibility switches to hide them. | Order below |

Default `group_order`:

```yaml
group_order:
  - activity
  - macro_favorites
  - macros_row
  - favorites_row
  - dpad
  - nav
  - mid
  - media
  - colors
  - abc
  - shortcuts
```

`macros_row` and `favorites_row` render only with `mf_as_rows: true`; `macro_favorites` renders in drawer mode. `shortcuts` is used only in Device mode. Volume and Channel share `mid`; playback and DVR controls share `media`. The number pad and the touchpad share `dpad` and have no separate group name.

Per-activity layout example: hide the color buttons everywhere, but in Activity 101 also hide the activity selector and reorder the groups:

```yaml
type: custom:sofabaton-virtual-remote
entity: remote.x2_hub
layouts:
  default:
    show_colors: false # color buttons hidden in every Activity
  "101":
    show_activity: false # Activity select hidden in Activity 101
    group_order: # Custom group order for Activity 101
      - activity
      - dpad
      - nav
      - mid
      - media
      - colors
      - abc
      - macro_favorites
```
### Long-press support

Long-press support is separate from `hold-to-repeat` and requires no card setting. With the Sofabaton X integration 0.6.7 or newer and Persistent Cache enabled, the card automatically follows long-press assignments configured on the hub in both Activity and Device modes.

A short tap sends the normal command. Holding an assigned button for 500 ms sends its configured long-press command once, with haptic feedback where available. Releasing the button does not also send the short-press command.

> If `hold-to-repeat` and a configured hub long-press assignment apply to the same button, hold-to-repeat takes precedence.

### Touchpad

The Direction Pad can switch to a touchpad, for use without looking at your phone. In the layout editor, the Direction pad row has a **Touchpad** switch for Activity and device layouts (`show_touchpad`), on by default.

- With the Direction Pad and the Touchpad both switched on, a device with a touchscreen gets a toggle in the Direction Pad's corner. The choice is remembered in that browser, and shared with the Sofabaton X sidebar remote. Devices without a touchscreen keep the Direction Pad.
- With the Direction Pad switched off and the Touchpad on, the card shows only the touchpad, also on a computer without a touchscreen. There you drag across it with the mouse and click for OK. Once you have clicked it or reached it with the Tab key, the arrow keys move and Enter is OK.

On the touchpad, a swipe moves one step in its direction and shows a wave towards that edge, and a tap anywhere on it is OK. Holding at the end of a swipe repeats that step when [hold-to-repeat](#card-wide-options) covers the Direction Pad. When OK has a long-press assignment, holding still runs it, following the card's long-press support. A held swipe counts as one press in Key capture. While nothing can be sent, for example when the Activity is off, the touchpad is disabled like the Direction Pad's keys. On an X2, the number pad still opens over the touchpad.

### Device mode

_(Sofabaton X integration only)_

Device mode lets the remote control one device configured on the hub. The card uses that device's button bindings and adds a searchable drawer containing its complete command list. It also provides up to three per-device shortcut buttons and a Power button for devices with power control configured. It works independently of Activities, so you can reach any command on any device even when no Activity is running. This is useful for occasional commands that are not part of an Activity or for building a dedicated per-device remote.

It requires the Sofabaton X integration with persistent caching enabled; the card hides all Device mode functionality when it is not available. Full documentation, including the `device_mode` configuration block and per-device layouts: [`docs/device_mode.md`](https://github.com/m3tac0de/sofabaton-virtual-remote/blob/main/docs/device_mode.md).

### Automation Assist

<img src="https://raw.githubusercontent.com/m3tac0de/sofabaton-virtual-remote/refs/heads/main/screenshots/virtual-remote-04.png" height="300"> <img src="https://raw.githubusercontent.com/m3tac0de/sofabaton-virtual-remote/refs/heads/main/screenshots/virtual-remote-05.png" height="300"> <img src="https://raw.githubusercontent.com/m3tac0de/sofabaton-virtual-remote/refs/heads/main/screenshots/virtual-remote-06.png" height="300">

Automation Assist provides two ways to help build your own dashboards and automations. Enable **General Options → Key capture** to use them.

- **Key capture → copy/paste code (X1 / X1S / X2)**

  When enabled, the card captures button presses and Activity changes on your virtual remote and sends a Notification, available in your Home Assistant sidebar, containing YAML to reproduce that button press in:
  - your dashboard (a Lovelace button that triggers the same command)
  - a script / automation action (a ready-to-use service call)

  For more details, see here [`docs/keycapture.md`](https://github.com/m3tac0de/sofabaton-virtual-remote/blob/main/docs/keycapture.md).

- **MQTT device triggers (X2 only)**

  This feature creates descriptive Home Assistant triggers for MQTT commands and Activity changes — without having to copy/paste MQTT topics and JSON payloads by hand.

  Instead of:
  - **Topic**: `F19879827938423/up`
  - **Payload**: `{"device_id":1,"key_id":1}`

  You get:
  - **Device**: `X2 → [YOUR DEVICE NAME]`
  - **Trigger**: `Dim the lights`

  For more details, see here [`docs/automation_triggers.md`](https://github.com/m3tac0de/sofabaton-virtual-remote/blob/main/docs/automation_triggers.md).

---

## License

MIT © 2026 m3tac0de.
