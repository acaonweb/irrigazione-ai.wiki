# Entities, actions and automations

## 🧩 Entities

| Entity | What it's for |
| --- | --- |
| *Irrigation* switch | On = cycle running. Turning it on starts, turning it off stops and closes the valves |
| *Rain block* switch | If it's raining, or rain is expected within the set hours, the cycle doesn't start |
| *AI analysis* switch | At every cycle the AI decides whether and how much to water |
| *Manual timer* select | Off, or 15/30/60 minutes for every zone instead of the formula and the AI; stays until you change it |
| *Start now*, *Stop*, *Analyze now* buttons | Immediate commands |
| *Status*, *Time remaining*, *Next run*, *Last run*, *Last block* sensors | System status |
| *AI decision* sensor | Water / Skip / Error, with reason and liters per zone |
| *Water today*, *Water this month*, *Water total* sensors | Liters for all zones |
| *Irrigation log* calendar | Cycles, manual openings, skipped cycles, next watering |
| Per zone: *Dry soil* binary sensor | On after 5 minutes below the threshold; `moisture` and `threshold` attributes |
| Per zone: *Schedule* select | Off, every other day, chosen days, every day; the days (`days`) and the zone's next watering (`next_run`) in the attributes |
| Per zone: *Self-learning* switch | Turns self-learning on or off for the zone; factor, cycles learned, last peak and target in the attributes |
| Per zone: *Learned factor* sensor | The zone's correction factor (1 = none), with its history |
| Per zone: *Water problem* binary sensor | Only with a flow sensor: on for a leak, little or no water, or too much water (`problem` attribute: `leak`, `no_flow`, `high_flow`) |
| Per zone: *Planned duration*, *AI duration*, *Expected end*, *Water today*, *Water total* | The zone's minutes, liters and times; the planned duration also holds the formula used and any error; with water by liters, *Expected end* is an estimate and holds `liters_target` and `liters_done` |

## 🛠️ Actions

| Action | What it does |
| --- | --- |
| `irrigazione_ai.start` | Starts a cycle. Optional: `config_entry_id`, `duration` (minutes for every zone), `force` (ignores rain, rain expected, frost and wind) |
| `irrigazione_ai.stop` | Stops the cycle and closes the valves |
| `irrigazione_ai.set_schedule` | Changes a zone's schedule (target: its *Schedule* select). `mode`: `off`, `alternate`, `days`, `daily`; `days`: for example `[mon, wed, sat, sun]`. Days alone also set "chosen days"; an empty list turns the zone off |
| `irrigazione_ai.analyze` | Asks the AI for an assessment without watering and returns decision, reason, liters and minutes per zone |
| `irrigazione_ai.reset_learning` | Brings a zone's learned factor back to 1 (target: its *Self-learning* switch) |

## 9. Using the integration in your automations

Everything you see on the card is an entity or an action, so you can use it in automations. Some examples:

```yaml
# Turns a zone off from November to March and back on in spring
triggers:
  - trigger: time
    at: "08:00:00"
actions:
  - action: irrigazione_ai.set_schedule
    target:
      entity_id: select.balcony_schedule
    data:
      mode: "{{ 'off' if now().month in [11, 12, 1, 2, 3] else 'days' }}"
```

```yaml
# Starts an extra 10-minute cycle when it's very hot
triggers:
  - trigger: numeric_state
    entity_id: sensor.outdoor_temperature
    above: 35
actions:
  - action: irrigazione_ai.start
    data:
      duration: 10
```

```yaml
# Special notification when the AI decides not to water
triggers:
  - trigger: state
    entity_id: sensor.irrigation_ai_decision
    to: skip
actions:
  - action: notify.mobile_app_my_phone
    data:
      message: "No water today: {{ state_attr('sensor.irrigation_ai_decision', 'reason') }}"
```

Entity names depend on the names you gave the system and the zones: you find them in *Settings → Devices & services → Irrigazione AI*.
