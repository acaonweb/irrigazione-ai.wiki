# Troubleshooting and FAQ

## 11. Common problems

| Problem | Solution |
| --- | --- |
| I don't see the new cards, or I see the old ones | Reload the page clearing the cache (Ctrl+Shift+R in the browser; in the app close it completely and reopen it) |
| "The API key was rejected" | Did you copy the secret key and not its ID? Is it still active? Can the project use the chosen model? The service's error message is shown in brackets |
| *AI duration* is empty | The AI hasn't analyzed anything yet: press *Analyze now* |
| The rain block never triggers | You need a rain sensor or a weather entity, and at start time they must indicate rain (sensor on or > 0; weather `rainy`, `pouring`…). The reason for every block is in the calendar |
| The rain block triggers even when it's not raining | The weather is a forecast for your area: add your own rain sensor, which takes precedence. If the reason is "rain expected", lower *Rain expected within* or set it to 0 |
| Skipped for rain, frost or wind but I want to water | Start with `force: true` from *Tools → Actions*, or tap the zone's tile to open it right away: see [Watering anyway](Weather-and-rain#watering-anyway-despite-a-block) |
| Self-learning doesn't change the factor | It needs a moisture sensor, a cycle with formula or AI (not a fixed timer) and 3 hours without rain after watering. The card shows what it's doing |
| "Little or no water" but water is flowing | The sensor probably measures a different line, or its unit is wrong: compare its value with the water actually used. With a meter, check that it updates while watering |
| The flow sensor is refused in the form | It doesn't have a water unit: it must be a flow rate (L/min, m³/h, gal/min…) or a volume (L, m³, gal…) |
| Liters stay at 0 | Check the zone's flow rate: with 0 L/min liters are always 0 |
| "Failed to set up" after an update | *Settings → System → Logs*, search for `irrigazione_ai` and open an [issue](https://github.com/acaonweb/irrigazione-ai/issues) with the message |
| A valve won't close | The integration retries three times and alerts you: check the valve's battery and radio coverage |
| I changed the options during a cycle and nothing happens | That's intended: changes apply at the end of the cycle, so watering isn't interrupted |
| The Live Activity doesn't appear or doesn't update | One of the requirements is missing: see step 5 |

## ❓ FAQ

**Can I use it without sensors?** Yes. Weather and sensors are all optional. With the formula `{{ 20 }}` you get a fixed timer with scheduling, safety and log.

**Upgrading from 0.9: what happens to the days?** Each zone inherits the frequency you had (for example "once a week, Monday" becomes "chosen days: Monday"), so the system keeps watering on the same days. The old *Frequency* select goes away.

**Upgrading to 0.16: does anything change by itself?** Two things: the checks for rain expected (2 hours), frost (3 °C) and strong wind (30 km/h) start with their default thresholds, so on a frosty or windy evening the cycle is skipped and you get a notification. Change or turn them off in the options. Self-learning instead starts off in every zone.

**What language are the texts in?** Forms, entities and cards follow your profile language. Notifications, Live Activities, calendar events and AI reasons follow the system language (Settings → System → General): Italian and English today, other languages fall back to English.

**How much does the AI cost?** One request per cycle, plus those you run with *Analyze now*. With small models (for example `gpt-4.1-mini` or `gemini-2.5-flash`) each request costs a fraction of a cent: with 2–3 cycles a week, $5 of credit lasts well over a year. With local Ollama, or AI Task on a local model, it's free.

**Does the Live Activity work on Android?** Yes, as a Live Update from Android 16. On older versions it arrives as a regular notification that updates in place.

**The Live Activity doesn't appear or stays frozen: why?** Almost always one of the requirements is missing: Companion app not connected or with notifications off, Live Activities turned off in the app's iOS settings, or remote access missing or not entered in the app. Try with Wi-Fi off: if the app can't open Home Assistant, fix remote access first (see the [guide, step 5](Live-Activities#5-live-activities-requirements-and-setup)).

**Can I have more than one system?** Yes: add the integration more than once, one per system (for example terrace and garden). One system is enough for zones with different exposure, plants or formulas; you need a second one only for a different start time, weather or rain sensor, AI setup, or a separate location.
