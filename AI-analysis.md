# AI analysis

## 7. Setting up the AI

1. **Choose the service** in the *AI analysis* step:
   - **AI Task**: uses an AI integration already set up in Home Assistant (OpenAI, Google Gemini, Anthropic, Ollama…). The simplest choice if you already have one;
   - **OpenAI, Anthropic, Gemini**: you need an **API key** for the service. The wizard shows the link to the page where you create it. Make sure you copy the **secret key** (for OpenAI it starts with `sk-`, for Anthropic with `sk-ant-`, for Gemini with `AIza`) and not the key's ID. On OpenAI and Anthropic the account needs some prepaid credit (a few dollars are enough, see the FAQ on costs);
   - **Ollama**: a model running for free on a computer on your network. Enter the address (for example `http://192.168.1.20:11434`).
2. **Pick the model from the dropdown.** With the key (or the Ollama address) the integration fetches the list of models you can use, for free: only the ones that write text, the recommended one at the top, then the newest. For Ollama you see the models you've downloaded. If a model isn't in the list (for example one that has just come out) you can type its name; if the list can't be fetched, the field becomes a text box. With AI Task there's nothing to choose: the model is the AI Task entity's.
3. Before saving, **a test request** is sent: if something is wrong, the service's error shows up in the form. A wrong key is caught already when fetching the list.
4. Choose **what to do if the AI doesn't answer**: water with the formula (recommended), water with the formula and turn the AI off, or skip the cycle.
5. **Notes for the AI** (optional): anything that doesn't fit in the fields, for example "very windy terrace", "terracotta pots that dry out fast".
6. Turn on the **AI analysis** switch (or the yellow *AI* button on the card) and press **Analyze now**: you see what it would decide right now, zone by zone, without opening the valves.

The AI is consulted **at the start of every cycle**, scheduled or started by hand, after the rain check. It isn't consulted if the manual timer is on or if you start with a fixed duration.

## 🤖 The AI in detail

**What it receives:**
- date and time;
- approximate location (one decimal place);
- current weather, wind included;
- whether it's raining now, and hours and percentage of rain over the last 12 hours (from the rain sensor if there is one, otherwise from the weather);
- hourly forecast for the next 12 hours;
- for each zone: plants, soil moisture, volume, exposure, flow rate, limits, formula minutes and water already given in the last 24 hours;
- your notes.

**The rules it follows:**
- estimates the substrate's evapotranspiration;
- subtracts rain that fell and rain expected;
- sizes the liters on each zone's **soil volume**: more substrate, more water to reach the same moisture;
- doesn't water if it rained for more than half of the recent hours or if significant rain is expected;
- gives 0 liters above 70% soil moisture;
- gives a maintenance minimum between 50% and 65%, even with large volumes (over 1000 L);
- if it rained for less than half of the hours, reduces the liters proportionally;
- doses water on the **plants**: little for drought-tolerant ones (succulents, cacti, rosemary, lavender, olive, Mediterranean herbs), more for vegetables, flowering or broad-leaf plants, potted citrus and young plants, taking the season into account;
- increases water with southern exposure, reduces it with northern.

**The prompt is editable.** The AI options contain the editor (Jinja template), prefilled with the default prompt. Variables:

| Variable | Content |
| --- | --- |
| `data_json` | All the data above as JSON (if your prompt doesn't use the data, it's appended at the end automatically) |
| `data` | The same data as an object, for example `data.weather_now.temperature_c` |
| `zones`, `weather_now`, `rain_last_hours`, `forecast_next_hours` | The individual parts of the data |
| `notes` | Your notes for the AI |
| `language` | The language the AI must answer in |

At the end the integration always appends the instructions on the response format (JSON keys and language of the reasons), because that's where it reads the liters from. A prompt that doesn't work is rejected before saving. Clearing the field takes you back to the default prompt, which gets the improvements of new versions.

```jinja
You are an agronomist expert in potted plants on a windy terrace.
{% for z in zones %}- {{ z.name }}: {{ z.soil_moisture_percent }}% moisture, {{ z.soil_volume_liters }} L
{% endfor %}
Today it's {{ weather_now.temperature_c }} °C. Full data: {{ data_json }}
```

**What it returns:** whether to water, a short reason (in Home Assistant's language) and, for each zone, the liters and a short technical summary ("enough rain fell" when the liters are 0 because of rain). Liters become minutes using the zone's flow rate, rounded up and kept between minimum and maximum. With self-learning on, those minutes are then multiplied by the zone's learned factor. A zone with 0 liters stays closed.

**If something goes wrong:**
- *water with the formula* (default);
- *water with the formula and turn AI analysis off*;
- *skip the cycle*.

Either way a notification is sent. With the manual timer, or with a duration passed to `irrigazione_ai.start`, the AI isn't consulted.
