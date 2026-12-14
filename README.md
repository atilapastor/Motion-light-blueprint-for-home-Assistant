# Motion Light Blueprint for Home Assistant

A flexible Home Assistant blueprint that turns a light on when a motion sensor detects movement and turns it off after a configurable period without motion. On top of the basics it adds a darkness check, color control, fade-in, dimming before turn-off, a night light mode with its own time window, and support for plain switches and relays as well as smart bulbs.

[![Open your Home Assistant instance and show the blueprint import dialog with this blueprint pre-filled.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2Fatilapastor%2FMotion-light-blueprint-for-home-Assistant%2Fblob%2Fmain%2Fmotion_light.yaml)



## Features

- **Motion-activated lighting** with a configurable "turn off after" time (default 20 minutes). Every new motion event restarts the countdown, so the light turns off only after the last detected movement.
- **Lights and switches.** Control smart bulbs (`light`) and/or plain on/off devices such as relays and smart plugs (`switch`, `input_boolean`) from the same automation.
- **Per-switch behavior.** For switches, choose whether the automation turns them on and off, only turns them on, or only turns them off.
- **Darkness checks.** Turn on only between sunset and sunrise, and/or only when a light sensor reports that the room is dark. Works with sensors that report lux values and with sensors that only report `dim` / `bright`.
- **Brightness and color.** Set brightness, color temperature (2000-6500 K) or an RGB color when the light turns on.
- **Fade-in.** Gradually brighten the light over a configurable number of seconds.
- **Dim before off.** Optionally dim the light to a chosen brightness for a chosen time before turning it off. New motion during the dimmed phase restores full brightness.
- **Night light mode.** Define a time window (it may cross midnight, for example 22:00 to 06:00) with separate brightness and color settings, for a soft night light.
- **Reusable.** Create one automation per room from the same blueprint.

## Requirements

- Home Assistant **2024.10 or newer**. The blueprint uses the newer `triggers:` / `actions:` / `action:` syntax.
- A motion or occupancy sensor exposed as a `binary_sensor`.
- At least one `light` or `switch` entity to control.
- Optional: a light level sensor (`sensor` with lux values, or a sensor/binary sensor reporting dim/bright or on/off).

## Installation

### Option 1: Import button

Click the badge at the top of this README (after you have replaced the placeholder repository path), then confirm the import in your Home Assistant instance.

### Option 2: Import by URL

1. In Home Assistant, go to **Settings → Automations & Scenes → Blueprints**.
2. Click **Import Blueprint**.
3. Paste the URL of `motion_light.yaml` in your GitHub repository (the normal `github.com/.../blob/...` URL works) and confirm.

### Option 3: Manual

1. Copy `motion_light.yaml` to `/config/blueprints/automation/` (a subfolder such as `/config/blueprints/automation/my_blueprints/` also works).
2. Reload automations: **Developer Tools → YAML → Reload Automations**, or restart Home Assistant.
3. The blueprint now appears under **Settings → Automations & Scenes → Blueprints**.

## Creating an automation

1. Go to **Settings → Automations & Scenes → Blueprints**.
2. Select **Motion Light (timer, dimming, color, night mode)** and click **Create Automation**.
3. Fill in at least the **Motion sensor** and either **Lights** or **Switches**.
4. Adjust the optional settings (see below) and save.

Create another automation from the same blueprint for each room.

## Configuration reference

### Devices

| Input | Description | Default |
|---|---|---|
| **Motion sensor** | `binary_sensor` that triggers the light. | required |
| **Lights (bulbs)** | One or more `light` entities, devices or areas. Supports brightness, color, fade-in and dimming. | empty |
| **Switches (plugs, relays)** | `switch` or `input_boolean` entities. These can only be turned on and off. | empty |
| **What the switch does** | `Turn on and off`, `Turn on only` or `Turn off only`. Applies to switches only. | Turn on and off |

You can fill in lights, switches, or both. An empty field is simply skipped.

### Timing

| Input | Description | Default |
|---|---|---|
| **Turn off after (minutes)** | Minutes without motion before the light turns off (or starts dimming). | 20 |

### Brightness and color

| Input | Description | Default |
|---|---|---|
| **Brightness (%)** | Brightness when the light turns on. | 100 |
| **Light color** | `Do not change`, `Color temperature` or `RGB color`. | Do not change |
| **Color temperature (K)** | Used with `Color temperature`. About 2700 K is warm white, 4000 K neutral, 6500 K cool white. | 2700 |
| **RGB color** | Used with `RGB color`. | 255, 255, 255 |
| **Fade-in (seconds)** | Time over which the light gradually brightens. `0` disables it. | 0 |

### Darkness conditions

| Input | Description | Default |
|---|---|---|
| **Turn on only when it is dark** | Turn on only while the sun is below the horizon. | off |
| **Light sensor (optional)** | Turn on only when this sensor reports darkness. Leave empty to skip. | empty |
| **Light threshold (lx)** | For lux sensors: turn on only if the value is below this threshold. Ignored for dim/bright sensors. | 30 |

How the light sensor is interpreted:

- Numeric state (lux): dark if the value is below the threshold.
- `dim`, `dark` or `off`: dark.
- `bright`, `on` or anything else: not dark.
- `unknown` or `unavailable`: the light turns on anyway, so a broken sensor does not leave you in the dark.

These conditions are only evaluated when the light is turned **on**. Turning it off always works.

### Dim before turning off

| Input | Description | Default |
|---|---|---|
| **Dim before turning off** | Enable dimming before turn-off. | off |
| **Dimming brightness (%)** | Brightness the light is dimmed to. | 20 |
| **Dimmed duration (seconds)** | How long the light stays dimmed before turning off. | 30 |

The dimmed duration is **added** to the no-motion time. With the defaults, the light turns off 20 minutes plus 30 seconds after the last motion. If motion is detected while the light is dimmed, it returns to full brightness and the countdown restarts.

### Night light

| Input | Description | Default |
|---|---|---|
| **Night light** | Enable the night mode. | off |
| **Night light - start** | Start time of the night window. | 00:00:00 |
| **Night light - end** | End time of the night window. | 06:00:00 |
| **Night light - brightness (%)** | Brightness during the night window. | 10 |
| **Night light - color** | `Same as daytime`, `Color temperature` or `RGB color`. | Same as daytime |
| **Night light - color temperature (K)** | Used with `Color temperature`. | 2200 |
| **Night light - RGB color** | Used with `RGB color`. | 255, 140, 40 |

The window may cross midnight (for example 22:00 to 06:00). The night or day settings are chosen at the moment the light turns on. A light that turned on at 05:59 stays in night mode until the sensor turns it off. If dimming before turn-off is enabled, the dimming brightness is capped at the night brightness so the light never gets brighter before turning off.

## How it works

The blueprint defines two triggers on the motion sensor:

1. **Motion** (`on`): evaluates the conditions (only when dark, light sensor), then turns on the lights with the day or night settings and turns on the switches.
2. **No motion** (`off` for the configured time): optionally dims the lights, waits, then turns lights and switches off.

The automation runs in `restart` mode. Any new trigger cancels a running instance, which is what resets the countdown and cancels a dimming phase.

## Sonoff SNZB-03P notes

The Sonoff SNZB-03P Zigbee motion sensor works well with this blueprint, with a few things to know:

- Use the **Occupancy** entity as the motion sensor. In Home Assistant the **Motion** entity of this device can get stuck in the "detected" state, so the light would never turn off.
- The built-in light sensor only reports **dim** or **bright** (not lux). Select it in the **Light sensor** field. It is shown as a binary sensor with states "Light" / "No light" in some setups, where "No light" counts as dark. Check the actual state in **Developer Tools → States**.
- The light value is only refreshed when motion is detected, so it is always fresh at the moment the light would turn on.
- ZHA exposes fewer entities for this device than Zigbee2MQTT. If the light entity is missing, check for hidden or disabled entities on the device page.

## Troubleshooting

- **Light never turns off.** Check that the motion sensor really returns to `off`. For the SNZB-03P use the Occupancy entity. Check **Settings → Automations → your automation → Traces**.
- **Light does not turn on.** Look at the trace to see which condition stopped the run. Common reasons: "only when dark" is enabled during the day, or the light sensor reports bright.
- **Color or brightness is ignored.** The light must support the selected option. A white-only bulb cannot do RGB, and a bulb without color temperature support will reject `color_temp_kelvin`. Check **Settings → System → Logs**.
- **Fade-in or dimming happens instantly.** The light or its integration does not support transitions.
- **Light turns on briefly after turning it off manually.** With "Dim before turning off" enabled, the dimming step turns the light on at the dimming brightness even if you switched it off manually during the countdown, then it is turned off again. Disable dimming if this bothers you.
- **New options do not appear in an existing automation.** After replacing the blueprint file, reload automations and reopen the automation (or recreate it) so it picks up the new inputs.

## Limitations

- Switches can only be turned on and off. Brightness, color, fade-in, dimming and night brightness do not apply to them.
- If Home Assistant restarts while a light is on, the running countdown is lost and the light stays on until the next motion event completes a cycle.
- Only one motion sensor per automation. For several sensors in one room, create a motion group (for example a binary sensor group) and use it as the motion sensor.

## Contributing

Issues and pull requests are welcome. If you report a bug, please include your Home Assistant version, the entity types you selected, and the automation trace.
