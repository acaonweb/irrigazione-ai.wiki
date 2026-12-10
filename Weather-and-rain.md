# Weather, rain, frost and wind

## Weather service and your own sensors

The first step of the wizard has a **weather entity** (any weather service in Home Assistant, for example Met.no) and some optional sensors. You can mix them: the sensors give the values of *now* measured at your home, the weather entity gives the *forecasts*, which a sensor can't give.

| Data | Comes from | Used for |
| --- | --- | --- |
| Temperature now | Outdoor temperature sensor, otherwise the weather entity | Formula (`temperature`), AI, frost now, "only when it's hot" |
| Humidity now | Outdoor humidity sensor, otherwise the weather entity | Formula (`humidity`), AI |
| Raining now | Rain sensor, otherwise the weather entity | Rain block |
| Wind now | Wind sensor, otherwise the weather entity | Wind block |
| Rain expected, frost expected, expected high, next 12 hours | Weather entity (hourly forecast) | Rain-expected block, frost block, second start, AI |

If a sensor stops answering, its value is taken from the weather entity; if that is missing too, the check that needs it is skipped and watering goes ahead.

## 3b. Rain: weather or your own sensor

The **rain block** (the *Rain block* switch, the yellow *Rain* button on the card) prevents a start while it's raining. To know that, the integration uses:

1. the **rain sensor**, if you set one in the first wizard step (or in *Configure*);
2. otherwise the **weather entity**, which however is a forecast for your area and doesn't know whether it's raining right on your balcony.

The rain sensor can be:

| Type | Examples | When it means "raining" |
| --- | --- | --- |
| Binary sensor | Zigbee rain sensor, wetness contact, a weather station's `binary_sensor.rain` | When it's **on** |
| Numeric sensor | Rain rate (mm/h) or rainfall (mm) from Ecowitt, Netatmo, a rain gauge | When the value is **greater than 0** |
| Text sensor | State "rain"/"raining"/"wet" (Italian "pioggia", "bagnato" too) | When the text means rain |

For the block a **rate** sensor (mm/h) or a binary sensor works best: a *today's rainfall* counter stays above 0 until midnight and would also block evening watering after a morning shower. If that's exactly what you want, fine.

If the sensor stops responding (unavailable), the integration falls back to the weather: you're never left without a block. The sensor is also used by the **AI** (whether it's raining now and how many of the last 12 hours had rain) and in the **formula**, through the `raining` variable (true or false).

**Rain expected, frost and wind.** In the options (*Scheduling*) there are three more checks, made when a cycle is about to start:

| Check | Default | Data used | Turn off |
| --- | --- | --- | --- |
| **Rain expected within** | 2 hours | Hourly forecast of the weather entity: an hour counts as rainy with a rainy condition, at least 0.5 mm or a probability of 70% or more | 0 hours (or turn off the rain block) |
| **Frost: don't water below** | 3 °C | Outdoor temperature (sensor or weather) and the next 3 hours of forecast | Empty field |
| **Strong wind: don't water above** | 30 km/h | Wind sensor, or the weather entity's wind if the sensor is missing or not responding | 0 km/h |

The rain expected check follows the *Rain block* switch, like the rain falling now; frost and wind are always active as long as they have a threshold. If a datum is missing (no hourly forecast, no wind, no temperature) that check is **skipped** and watering goes ahead. Every skipped cycle is in the calendar with the reason, and you get a notification.

### Watering anyway, despite a block

When you start from the card (main tile or *Irrigation* switch), or at the scheduled time, the active blocks always apply. If you've decided you want to water this time anyway, you have four options.

**1. A full cycle, ignoring the blocks.** The `irrigazione_ai.start` action has a `force` option: with `force: true` the cycle starts even if it's raining, rain is expected, it's freezing or the wind is strong. It applies to that start only; the thresholds stay as they are.

- From the menu: **Tools → Actions** (before 2026.8: *Developer tools → Actions*), pick **Irrigazione AI: Start irrigation**, turn on **Ignore weather blocks** and press **Perform action**. You can also give a **Duration** in minutes for every zone; leave it empty and the formula or the AI decide.
- In YAML, in an automation or a script:

```yaml
action: irrigazione_ai.start
data:
  force: true
  duration: 15   # optional: minutes for each zone
```

- **A button on the dashboard:** create a script with the action above (*Settings → Automations & scenes → Scripts → Add script*, then *Edit in YAML*), then add a *Button* card that runs it.

**2. One zone, right now.** Tap the zone's tile on the card: the valve opens without any weather check and closes by itself after the *safety close* minutes. Tap it again to close it earlier. Handy for a quick watering of a single pot.

**3. Rain only: turn off the *Rain* button.** With the card's yellow *Rain* button off (*Rain block* switch), rain now and rain expected no longer stop anything: both scheduled cycles and cycles started from the card go ahead. Frost and wind stay active. Remember to turn it back on, since it stays off after a restart too.

**4. If the block triggers too often,** don't force it every time: change the thresholds in *Settings → Devices & services → Irrigazione AI → Configure*, *Scheduling* step. An empty frost field, wind at 0 or rain expected at 0 hours turns the matching check off.
