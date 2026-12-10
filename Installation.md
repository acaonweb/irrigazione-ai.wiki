# Installation and updates

## 📦 Installation

[![Open in Home Assistant](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=acaonweb&repository=irrigazione-ai&category=integration)

The button opens the Irrigazione AI page right in your Home Assistant. Otherwise:

1. In Home Assistant open **Settings → Marketplace** (before 2026.11: **HACS**) and search for **Irrigazione AI**.
2. Install **Irrigazione AI** and restart Home Assistant.
3. **Settings → Devices & services → Add integration → Irrigazione AI.**
4. Follow the wizard (the field-by-field guide is below), then add the cards to a dashboard.

## 1. What you need before you start

| What | Required? | How to find it |
| --- | --- | --- |
| One **valve** per zone, seen by Home Assistant as a `switch.…` or `valve.…` entity | Yes | *Settings → Devices & services → Entities*, search for the valve's name. Turning it on and off must open and close the water |
| One **soil moisture sensor** per zone (`sensor.…` in %) | No | Without a sensor the formula assumes 50%, the AI gets "unknown" and there is no dry soil alarm |
| A **weather entity** (`weather.…`), for example the Met.no one Home Assistant installs by itself | No, but recommended | Used by the rain block, the formula (`weather_factor`) and the AI (forecast) |
| **Outdoor temperature and humidity** sensors | No | If missing, those of the weather entity are used |
| Your own **rain sensor** (rain gauge, rain detector, weather station) | No | More reliable than the weather for the rain block: see step 3b |
| A **wind sensor** (`sensor.…` in km/h, m/s, mph or knots) | No | Only if your weather entity has no wind, or you have a weather station: see step 3b |
| A **flow sensor** or water meter per zone | No | For measured liters and leak alerts: see step 8c |
| A **pump** or a **main valve** (`switch.…` or `valve.…`) | No | Only if your water comes from a well, tank or booster, or goes through a main valve: see step 8d |
| The **Home Assistant (Companion) app** on your phone | Only for Live Activities and phone notifications | App Store or Google Play, signed in to your Home Assistant |
| **Remote access** to Home Assistant | Only for Live Activities | Home Assistant Cloud (Nabu Casa) or your own external HTTPS URL, also entered in the app |

## Updating

When a new version comes out, Home Assistant shows it among the updates (*Settings → Updates*) and in the Marketplace, usually a few hours after the release on GitHub. Each release has its notes, taken from the [changelog](https://github.com/acaonweb/irrigazione-ai/blob/main/CHANGELOG.md).

1. Leave **Create backup** ticked: it's your safety net.
2. Install the update and restart Home Assistant.
3. If the cards look old, reload the page in the browser or close and reopen the app.

Your settings, zones, log and learned factors stay as they are.

## Going back to an earlier version

1. Open **Irrigazione AI** in the Marketplace.
2. Three-dot menu → **Redownload**, pick the version (for example `v0.20.0`) and confirm.
3. Restart Home Assistant.

Settings made with a newer version (for example the pump) are simply ignored by an older one and come back when you update again. If something really went wrong, restore the backup made before the update. Every version stays available on GitHub, under [Releases](https://github.com/acaonweb/irrigazione-ai/releases).

## Removing the integration

*Settings → Devices & services → Irrigazione AI → three-dot menu → Delete*, then remove it from the Marketplace. Valves, sensors and your other automations are not touched; remove the cards from your dashboards by hand. If you were using it instead of older automations, turn those back on.
