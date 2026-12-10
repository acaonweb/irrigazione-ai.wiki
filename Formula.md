# The duration formula

## 6. Writing your own formula

The formula is a **Jinja template**, the same language as Home Assistant templates. It must return **a number: the zone's watering minutes**. The result is always kept between minimum and maximum duration.

**Step 1, try it safely.** Open *Tools → Template* (before 2026.8: *Developer tools → Template*) and paste, for example:

```jinja
{% set moisture = states('sensor.soil_moisture') | float(50) %}
{{ 40 - moisture / 2 }}
```

On the right you see the result with the current values. The integration's variables (`moisture`, `temperature`…) don't exist there, so you define them yourself with `{% set %}` to test.

**Step 2, put it in the integration.** *Configure → Formula*: paste the formula **without** the `{% set %}` lines for the variables the integration already provides (see the table in *The formula in detail*). Before saving, a **preview** shows the minutes each zone would get: if a number looks wrong, go back and fix it.

**Step 3, if needed, a formula per zone.** In the zone form, the *Zone formula* field replaces the system's formula for that zone only.

Examples, simplest first:

```jinja
{# Always 20 minutes #}
{{ 20 }}

{# Drier = more minutes: 15 min at 70% moisture, 35 min at 30% #}
{{ 50 - moisture / 2 }}

{# As above, but more water when hot (over 25 °C) and less if the weather is cloudy or rainy #}
{{ (50 - moisture / 2) * (1.3 if temperature > 25 else 1) * weather_factor }}

{# Half the minutes if it's raining now (to skip watering entirely, use the rain block) #}
{{ (50 - moisture / 2) * (0.5 if raining else 1) }}

{# Liters needed to bring the soil back to 60%, turned into minutes #}
{{ soil_volume * (60 - moisture) / 100 / flow_rate }}

{# Half the water if the zone has Mediterranean plants #}
{{ (50 - moisture / 2) * (0.5 if 'rosemary' in plants | lower or 'lavender' in plants | lower else 1) }}

{# Minutes set by a helper of yours (input_number) #}
{{ states('input_number.irrigation_minutes') | float(20) }}
```

If a custom formula stops working (for example a sensor becomes *unavailable*), the integration uses the default one and writes the error in the `formula_error` attribute of the zone's *Planned duration* sensor. So you're never left without watering.

## 🧪 The formula in detail

Default formula:

```jinja
{{ (20 + 20 * (100 - moisture) / moisture + 20 * temperature / 25) * 0.9 * weather_factor * coefficient }}
```

| Variable | Meaning |
| --- | --- |
| `moisture` | The zone's soil moisture in % (minimum 10; 50 without a sensor) |
| `moisture_raw` | Soil moisture as is (`none` if missing) |
| `temperature` | Outdoor temperature in °C (20 if missing) |
| `humidity` | Outdoor humidity in % (`none` if missing) |
| `weather` | State of the weather entity (`sunny`, `cloudy`, `rainy`…) |
| `raining` | True if it's raining now (rain sensor or, if missing, weather) |
| `weather_factor` | Sunny 1.1 · partly cloudy 0.8 · cloudy 0.5 · fog 0.6 · rain 0.2 · other 1 |
| `coefficient`, `flow_rate`, `soil_volume`, `exposure` | Zone data (flow rate in L/min, volume in L, `north`/`south`/`east`/`west`) |
| `min_duration`, `max_duration` | The zone's limits in minutes |
| `plants` | The zone's plants, as you wrote them (empty text if not set) |

The result always stays between minimum and maximum duration. If a custom formula stops working, for example because a sensor becomes unavailable, the default one is used and the error shows up in the `formula_error` attribute.

```jinja
{# Liters based on soil volume, converted to minutes #}
{{ soil_volume * (60 - moisture) / 100 / flow_rate }}

{# More water with southern exposure #}
{{ (40 - moisture / 2) * (1.3 if exposure == 'south' else 1) * weather_factor }}

{# Less water for Mediterranean plants #}
{{ (40 - moisture / 2) * (0.6 if 'rosemary' in plants | lower else 1) * weather_factor }}

{# Fixed time set by a helper #}
{{ states('input_number.irrigation_minutes') | float(20) }}
```
