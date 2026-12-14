# The setup wizard, field by field

## 🧭 The wizard, step by step

| Step | What it asks |
| --- | --- |
| 1. System | Name; weather entity, outdoor temperature and humidity sensors, rain sensor, wind sensor: all optional (without weather or rain sensor the rain block stays inactive) |
| 2. Zones | One or more zones: valve, soil sensor, flow rate, minimum and maximum duration, coefficient, volume, exposure, plants, when to water it (off, every other day, chosen days, every day), self-learning, optional flow sensor and water by liters, optional own formula; in an optional, collapsed section, several passes with the pause between them |
| 3. Scheduling | Time and date format; start based on sunset, sunrise (with an offset in minutes, negative too) or a fixed time; in an optional, collapsed section, a second start with the "only when it's hot" threshold; zones in parallel or in sequence; safety close; close on startup; Live Activity devices; page to open; other notifications (for example Pushover); dry soil alarm threshold; rain expected, frost and wind thresholds; self-learning target; in an optional, collapsed section, pump or main valve with its delay |
| 4. Formula | Jinja editor with a per-zone minutes preview |
| 5. AI analysis | None, AI Task, OpenAI, Anthropic, Gemini or Ollama; API key or address, then the model from a dropdown of the ones available to you; behavior when the AI doesn't answer; notes for the AI (plants, pots, climate); prompt editor |

Everything can be changed later from **Configure** (options) and from **Add zone / Reconfigure** on each zone.

## Every field

### Step 1. New irrigation system

Give the system a name and choose the weather and outdoor sensors. You will add the zones in the next step.

| Field | What it is |
| --- | --- |
| **Name** | — |
| **Weather entity** | Optional: used by the formula, the rain block and the AI analysis. Without it (and without a rain sensor) the rain block stays inactive |
| **Outdoor temperature sensor** | Optional: otherwise the weather entity temperature is used |
| **Outdoor humidity sensor** | Optional: otherwise the weather entity humidity is used |
| **Rain sensor** | Optional: your own device that knows whether it is raining (binary sensor on = rain, or a rain rate/amount sensor > 0). When set it decides instead of the weather; if it stops answering the weather is used |
| **Wind sensor** | Optional: wind speed from your own weather station. Without it the weather entity wind is used, if it has one |

### Step 2. Zone

Configure one zone: one valve with its drippers.

| Field | What it is |
| --- | --- |
| **Zone name** | e.g. Second floor, Attic, Vegetable garden |
| **Valve** | Switch or valve entity that opens the water for this zone |
| **Soil moisture sensor** | Optional: without it the formula assumes 50% |
| **Flow rate** | Liters per minute delivered by the drippers of this zone |
| **Minimum duration** | The calculated time never goes below this |
| **Maximum duration** | The calculated time never goes above this |
| **Coefficient** | 1 = formula as is; 1.2 = 20% more water; 0.8 = 20% less |
| **Soil volume** | Liters of substrate in this zone (used by the AI analysis) |
| **Exposure** | Main orientation of the zone (used by the AI analysis) |
| **Plants** | What grows in this zone, in your words: e.g. rosemary and lavender, tomatoes, potted lemon tree. The AI uses it to size the water |
| **When to water** | Every other day counts from the day you choose it. You can change it later from the card |
| **Days (only with 'Chosen days')** | Ignored with the other choices |
| **Self-learning** | After each watering the zone checks how far its soil moisture rises and adjusts the next dose by itself. Needs a soil moisture sensor. You can also switch it on and off from the card |
| **Flow sensor** | Optional: a water flow sensor on this zone's line, either a flow rate (L/min, L/h, m³/h, gal/min...) or a meter that only goes up (L, m³, gal...). With it the liters are measured instead of estimated, the flow rate calibrates itself and you get alerts for leaks, missing or excessive water |
| **Water by liters** | Needs a flow sensor: the valve closes when the liters decided by the formula or the AI have flowed, not after a number of minutes. The maximum duration stays as a safety limit; if the sensor stops answering, the zone finishes by time |
| **Zone formula** | Optional: replaces the system formula for this zone only. Leave empty to use the system formula |

*Exposure* — Choices: North, South, East, West

*When to water* — Choices: Off, Every other day, Chosen days, Every day

*Days (only with 'Chosen days')* — Choices: Monday, Tuesday, Wednesday, Thursday, Friday, Saturday, Sunday

**Optional section: Several passes (optional).** For clay soil, slopes or pots that drain fast: the dose is split into passes with a pause in between, so the water soaks in instead of running off. With 1 pass the zone waters in one go, as usual

| Field | What it is |
| --- | --- |
| **Passes** | How many parts to split the dose into (1 = all at once) |
| **Pause between passes** | Minutes with the valve closed between one pass and the next. In sequence, the other zones water during the pause |

### Step 3. Scheduling

When and how to water. You can change everything later from the integration options.

| Field | What it is |
| --- | --- |
| **Start time based on** | Sunset, sunrise or a fixed time of your choice |
| **Fixed time** | Used only with 'Fixed time' |
| **Offset in minutes** | Only for sunrise and sunset: minutes after the event; negative = before (e.g. -30 = half an hour before sunrise) |
| **Zones** | In parallel all zones open together; in sequence one after the other (useful with low water pressure) |
| **Safety close** | A valve opened by hand closes automatically after these minutes (0 = never) |
| **Close valves on startup** | If Home Assistant restarts with a valve open and no cycle running, it closes it |
| **Live Activity devices** | Phones and tablets with the Home Assistant app: during watering they show a Live Activity (iPhone, Dynamic Island) or a Live Update (Android 16+) with each zone and its end time |
| **Page to open on tap** | Optional: dashboard opened by tapping the Live Activity, e.g. /lovelace/irrigation |
| **Other notifications** | Where to send simple messages (start, end, skipped cycles, dry soil, errors): a notify action such as notify.pushover or notify.mobile_app_my_phone, or a notify entity such as the ones created by Telegram, ntfy or email. The service must already be set up in Home Assistant |
| **Time format** | For the cards and the Live Activity. Automatic = the format of each user's profile (Live Activity: 12 h in the United States, 24 h elsewhere) |
| **Date format** | For the cards. Automatic = the format of each user's profile |
| **Dry soil alarm** | If a zone's soil moisture stays below this for 5 minutes you get a notification (0 = off) |
| **Rain expected within** | With the rain block on, the cycle is skipped if the hourly forecast shows rain within these hours (0 = only rain falling now). Skipped if the weather service has no hourly forecast |
| **Frost: don't water below** | Current temperature or the next 3 hours of forecast. Leave empty to turn the check off |
| **Strong wind: don't water above** | Wind from the wind sensor or the weather entity (0 = off). Skipped if no wind data is available |
| **Self-learning target** | Soil moisture a zone with self-learning should reach after watering |

*Start time based on* — Choices: Sunset, Sunrise, Fixed time

*Zones* — Choices: In parallel, In sequence

*Time format* — Choices: Automatic, 24 hours (15:30), 12 hours (3:30 PM)

*Date format* — Choices: Automatic, Day/month (24/11), Month/day (11/24), Year-month-day (2026-11-24)

**Optional section: Second start (optional).** For hot periods: a second cycle on the same day, for example at sunrise if the first one is at sunset. Each start is a full cycle for the zones due that day; the formula and the AI recalculate everything with fresh data

| Field | What it is |
| --- | --- |
| **Second start** | Off, at sunrise, at sunset or at a fixed time |
| **Fixed time** | Used only with 'Fixed time' |
| **Offset in minutes** | Only for sunrise and sunset: minutes after the event; negative = before |
| **Only when it's hot: above** | The second start runs only if the highest temperature expected in the next 12 hours reaches this value. Leave empty to always run it. Without temperature data it always runs |

*Second start* — Choices: Off, At sunrise, At sunset, Fixed time

**Optional section: Pump or main valve (optional).** Only if your system has a pump (well, tank, booster) or a main valve to open before the zones. Leave empty if you don't have one

| Field | What it is |
| --- | --- |
| **Pump or main valve** | Switch or valve entity. It turns on a few seconds after a zone opens and turns off a few seconds before the last zone closes, so the pump never pushes against closed valves. It follows every opening: cycles, the card and valves opened by hand |
| **Delay** | Seconds between the zone valve and the pump, when starting and when stopping |

### Step 4. Duration formula

Write a Jinja template that returns the minutes of watering. Available variables: `moisture` soil moisture % (min 10, 50 if no sensor), `temperature` outdoor °C (20 if missing), `humidity` outdoor %, `weather` weather state (sunny, rainy...), `raining` (true/false, from the rain sensor or the weather), `weather_factor` (sunny 1.1, partlycloudy 0.8, cloudy 0.5, rain 0.2), `coefficient`, `flow_rate` L/min, `soil_volume` L, `exposure` (north, south, east, west), `min_duration`, `max_duration`, `plants` (text). You can also read any entity with `states('sensor.xxx')`. The result is always kept between the zone minimum and maximum.

| Field | What it is |
| --- | --- |
| **Formula** | The default is the classic formula: change it as you like |

### Step 5. AI analysis

Optional: an AI model can decide whether to water and how many liters each zone needs, using current weather, rain of the last 12 hours and the forecast. You can use an AI Task entity already set up in Home Assistant or your own API key. You can turn the analysis on and off later with the 'AI analysis' switch.

Where to get the API key: [OpenAI](https://platform.openai.com/api-keys) · [Anthropic Claude](https://platform.claude.com/settings/keys) · [Google Gemini](https://aistudio.google.com/apikey) · [Ollama](https://ollama.com/download) (free, local) · [AI Task](https://www.home-assistant.io/integrations/ai_task/)

| Field | What it is |
| --- | --- |
| **AI service** | — |

*AI service* — Choices: No AI (formula only), AI Task entity of Home Assistant, OpenAI (API key), Anthropic Claude (API key), Google Gemini (API key), Ollama (local)

### Step 6. AI service settings

🔑 Where to get the API key (or how to set up the service): [platform.openai.com/api-keys](https://platform.openai.com/api-keys) · [platform.claude.com/settings/keys](https://platform.claude.com/settings/keys) · [aistudio.google.com/apikey](https://aistudio.google.com/apikey) · [ollama.com/download](https://ollama.com/download) · [home-assistant.io/integrations/ai_task/](https://www.home-assistant.io/integrations/ai_task/)

With the key, the integration fetches the list of models available to you (it's free). With AI Task, a small test request checks the settings before saving.

| Field | What it is |
| --- | --- |
| **AI Task entity** | Created by an AI integration (OpenAI, Anthropic, Google, Ollama...) in Home Assistant |
| **API key** | Stored in the Home Assistant configuration |
| **Ollama address** | e.g. http://192.168.1.10:11434 |
| **Model** | Pick from the list or type the name as the service calls it |
| **If the analysis fails** | What to do if the AI does not answer or answers badly. You always get a notification |
| **Notes for the AI** | Optional: plants, pots, local climate... e.g. 'tomatoes in 40 L pots, windy terrace' |
| **AI prompt** | Jinja template with the instructions for the AI. Variables: data_json (all the data), zones, weather_now, rain_last_hours, forecast_next_hours, notes, language. The answer format is always added at the end. Empty it to go back to the default prompt |

*If the analysis fails* — Choices: Water with the formula, Water with the formula and turn off the AI analysis, Skip the cycle

### Step 7. AI model

Pick the model from the list, or type its name if it isn't there (for example a model that has just come out). The recommended one is at the top.

A small test request is sent to check the settings before saving.

| Field | What it is |
| --- | --- |
| **Model** | Pick from the list or type the name as the service calls it |
| **If the analysis fails** | What to do if the AI does not answer or answers badly. You always get a notification |
| **Notes for the AI** | Optional: plants, pots, local climate... e.g. 'tomatoes in 40 L pots, windy terrace' |
| **AI prompt** | Jinja template with the instructions for the AI. Variables: data_json (all the data), zones, weather_now, rain_last_hours, forecast_next_hours, notes, language. The answer format is always added at the end. Empty it to go back to the default prompt |

*If the analysis fails* — Choices: Water with the formula, Water with the formula and turn off the AI analysis, Skip the cycle

### Add zone / Reconfigure

Zones are added and changed later from the integration page, with the same fields as step 2.

### Configure (options)

*Configure* asks again everything in steps 1 and 3 (system and scheduling), then the formula and the AI.
