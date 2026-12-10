# Cards

## 🎛️ Cards

Find them in *Add card* by searching **"Irrigazione AI"**, or in YAML:

```yaml
type: custom:irrigazione-ai-card          # controls
title: Irrigation                         # optional
entity: sensor.irrigation_status          # optional, if you have more than one system
time_format: "24"                         # optional: "24" or "12" (default: integration options or profile)
date_format: dmy                          # optional: dmy, mdy or ymd
```

```yaml
type: custom:irrigazione-ai-charts-card   # charts
title: Water, last 7 days                 # optional: title of the bar chart
```

```yaml
type: custom:irrigazione-ai-log-card      # log
log_rows: 3                               # optional: rows before "Show all"
log_items: 8                              # optional: maximum events
```

```yaml
type: custom:irrigazione-ai-moisture-card  # soil moisture of sensors of your choice
entities:
  - entity: sensor.parsley_moisture
    name: Parsley
  - entity: sensor.rosemary_moisture
    name: Rosemary
hours: 120                                 # optional: hours shown (default 5 days)
threshold: 25                              # optional: "dry" threshold (default: the system's)
```

The 7-day bars use Home Assistant statistics, computed at the end of every hour: on a new installation they appear after the first cycle and the first full hour.

**Ready-made view**, two columns: controls and log on the left, charts on the right (edit dashboard → ⋮ → *Raw configuration editor*, or a new view in YAML):

```yaml
title: Irrigation
path: irrigation
icon: mdi:sprinkler
type: sections
max_columns: 2
sections:
  - type: grid
    cards:
      - type: custom:irrigazione-ai-card
        grid_options: { columns: full }
  - type: grid
    cards:
      - type: custom:irrigazione-ai-log-card
        grid_options: { columns: full }
  - type: grid
    cards:
      - type: custom:irrigazione-ai-charts-card
        grid_options: { columns: full }
```

Tapping a zone opens or closes its valve (the safety close applies). Tapping a duration opens the sensor's details. The valve battery is found automatically if the valve's device has a battery sensor. Charts refresh every 10 minutes.
