<div align="center">

<img src="assets/logo.png" alt="Smart Service" width="160">

# Smart garden irrigation (Smart Service)

### Waters 1 to 12 sections when the garden really needs water, with a water balance kept separately for each section.

<br>

[![Import the blueprint into Home Assistant](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FSmartServicePL%2Fsmart_irrigation_automation%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fsmart_irrigation_automation%2Fsmart_irrigation_en.yaml)

[![Version](https://img.shields.io/github/v/release/SmartServicePL/smart_irrigation_automation?style=flat-square&label=version&color=1f6feb)](CHANGELOG.md)
![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2025.4%2B-41bdf5?style=flat-square&logo=homeassistant&logoColor=white)
![Blueprint](https://img.shields.io/badge/type-blueprint-555?style=flat-square)

[Polski](README.md) · **English**

</div>

---

## Features

- **Persistent water balance per section:** every day it adds plant water use (`ETc = ETo × Kc`) and subtracts only newly measured rain and the water applied by irrigation. The balance survives Home Assistant restarts. No fixed watering days: watering starts when the first section reaches the threshold for its soil and plants.
- **Runtime calculated for each section** from the sprinkler profile (Rain Bird, Hunter or custom mm/h), soil type, plants and a manual adjustment.
- **Mixed controllers in one automation:** native Rain Bird RC2 sections together with Sonoff, Shelly or ESPHome valves and relays. Sections run one after another.
- **Weather from any `weather` entity** with a daily forecast (for example Met.no). A weather station is optional: its sensors take priority over the forecast. Optional ET0 from solar radiation.
- **Valve safety:** a start not confirmed within 60 s is followed by a close command, every close is confirmed and repeated, open `switch`/`valve` sections are closed after a Home Assistant restart, and the runtime watchdog closes a section left open longer than the maximum runtime + 5 minutes.
- **Options:** rain source priority, a helper with the reason for the last decision, quiet night, no watering while the lawn mower is mowing, next watering time in a helper, Logbook entries.

Full description: [docs/smart-irrigation.md](docs/smart-irrigation.md).

## Requirements

- Home Assistant **2025.4.0** or newer.
- One `valve` or `switch` entity per section.
- A `weather` entity with a daily forecast.
- An `input_text` helper with a maximum length of `255` for the persistent water balance. It is required when any section is an ordinary `switch`/`valve`; without it only Rain Bird RC2 sections, which report their run history, work.
- Optional: weather station sensors (rain amount, rain sensor, temperature, wind, UV), an ETo sensor, a soil moisture sensor.

> **Important with ordinary relays:** set a hardware time limit in the device (Shelly **Auto OFF**, Sonoff **Inching** or in ESPHome `on_turn_on` with `delay` and `switch.turn_off`). Home Assistant can only close a valve while it is running.

## Installation

### One-click import

The blueprint comes in three languages. They work the same way; only the texts in the editor, in notifications and in the Logbook differ.

| Language | Import |
| --- | --- |
| Polski | [![Import the Polish blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FSmartServicePL%2Fsmart_irrigation_automation%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fsmart_irrigation_automation%2Fsmart_irrigation.yaml) |
| English | [![Import the English blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FSmartServicePL%2Fsmart_irrigation_automation%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fsmart_irrigation_automation%2Fsmart_irrigation_en.yaml) |
| Deutsch | [![Import the German blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FSmartServicePL%2Fsmart_irrigation_automation%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fsmart_irrigation_automation%2Fsmart_irrigation_de.yaml) |

### Manual

**Settings** → **Automations & scenes** → **Blueprints** → **Import blueprint**, then paste:

```text
https://github.com/SmartServicePL/smart_irrigation_automation/blob/main/blueprints/automation/smart_irrigation_automation/smart_irrigation_en.yaml
```

Switching the language later: import the other file, open your automation, choose **Edit in YAML** and change `use_blueprint.path` to the new file name. Your settings stay as they are.

## Configuration

1. Create a **Text** helper with a maximum length of `255` and select it as the persistent water balance helper. Do not edit its value manually. The first run starts from a safe zero balance.
2. Choose the number of sections (1–12) and, for each section: name, entity, soil type, plants, sprinkler type and runtime adjustment.
3. Select the weather entity with a daily forecast and, if you have a weather station, its sensors.
4. Optionally select an `input_datetime` helper for the next watering time.

Full guide: [docs/smart-irrigation.md](docs/smart-irrigation.md). Field descriptions in other languages: [docs/i18n](docs/i18n/README.md).

## Support

- Bugs and ideas: [GitHub issues](https://github.com/SmartServicePL/smart_irrigation_automation/issues)
- Contact: [kontakt.smart.service@gmail.com](mailto:kontakt.smart.service@gmail.com)
- If this project helps you, you can support Smart Service: [donate via Revolut](https://revolut.me/smartserwis)

> **Privacy:** do not publish Home Assistant `.storage` files, access tokens, your exact home address, raw API responses or screenshots showing private garden details.

Version history: [CHANGELOG.md](CHANGELOG.md). Translations are built from the Polish blueprint and the string catalog [i18n/smart_irrigation.yaml](i18n/smart_irrigation.yaml).

---

<div align="center">

**[smartservice.net.pl](https://smartservice.net.pl)** · [kontakt.smart.service@gmail.com](mailto:kontakt.smart.service@gmail.com)

<sub>MIT License. Rain Bird, Hunter, Shelly and Sonoff are trademarks of their respective owners. © Smart Service Tczew.</sub>

</div>
