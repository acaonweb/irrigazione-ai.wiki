# Overview

## ✨ What it does

### 🧭 A wizard instead of automations
System, zones, scheduling, formula, AI and notifications are set up in a few guided steps, with a clear description for every field. Zones can be added and edited at any time from the integration page. No YAML files, no restarts.

### 🌱 Every zone is different
A zone is a valve (`switch` or `valve`) with its own data:
- soil moisture sensor;
- flow rate in L/min;
- minimum and maximum duration;
- coefficient;
- soil volume;
- exposure;
- the **plants** growing there, in your own words (for example "rosemary and lavender" or "tomatoes").

Zones run in parallel or one after another, useful when water pressure is low.

### 📅 Every zone has its own days
For each zone you choose when to water, also straight from the card:
- **off**;
- **every other day**, starting from the day you choose it;
- **chosen days**, as many as you like (for example Monday, Wednesday, Saturday and Sunday);
- **every day**.

At the scheduled time only the zones due that day start. *Start now* waters every zone except those that are off. Changing the days does not reload the integration and does not interrupt a running cycle.

In summer you can add a **second start** on the same day, for example at sunrise as well as at sunset, even **only when it's hot** (expected high above a threshold of your choice). It's optional: if you don't turn it on, there's just one start time.

### 🧪 You write the formula
The duration is computed by a **Jinja template** in the same editor Home Assistant uses. You have moisture, temperature, weather, flow rate, volume, exposure and any `states('sensor.xxx')` at hand. Before saving you see a **preview of how many minutes each zone would get** with the current values. Just want a fixed timer? `{{ 20 }}` and you're done.

### 🤖 An AI agronomist, no external servers
Turn on *AI analysis* and before every cycle a model decides **whether to water and how many liters to give each zone**. It takes into account:
- evapotranspiration;
- rain over the last 12 hours (from Home Assistant's history);
- hourly forecast;
- exposure and soil volume;
- the **plants** of each zone: rosemary, lavender and succulents want little water, vegetables and young plants more.

It works with an **AI Task entity** already set up in Home Assistant, with **your own API key** (OpenAI, Anthropic Claude, Google Gemini), or with **local Ollama**. Before saving, the key is checked with a test request. The *Analyze now* button shows what the AI would do without opening a valve.

And the **prompt is yours**: you edit it in the options as a Jinja template, with all the data available. The integration always appends the response format, so no edit can break the liters calculation.

### 🌵 Dry soil alarm
If a zone's soil moisture stays **below the threshold for 5 minutes** (25% by default, changeable in the options; 0 = off) you get a notification on the *Other notifications* services, for example Pushover. Only one per episode: the zone goes back to "normal" once it rises at least 3 points above the threshold. Every zone with a sensor has a *Dry soil* binary sensor, handy for dashboards or your own automations, and the card turns the zone red at the same threshold.

### 🧠 Every zone learns its own dose
Turn on **self-learning** for a zone (in the zone form or straight from the card) and it corrects its own dose. After each watering it watches how far the soil moisture rises over the next 3 hours. If the peak stays below the target (60% by default), the zone gets a bit more water next time; if it goes above, a bit less. The correction is a factor that multiplies the formula or AI minutes, up to 15% per cycle and between ×0.5 and ×2, always within the zone's minimum and maximum. It needs a soil moisture sensor; a sample is discarded if it rains in the meantime, and fixed-duration cycles don't count. You choose zone by zone: on the balcony yes, in the attic no.

### ☔ Rain on the way, frost and wind
Besides rain falling now, a cycle is skipped when:
- **rain is expected** within the next hours (2 by default), from the weather entity's hourly forecast;
- it's **frosty**: temperature below 3 °C now or in the next 3 hours;
- the **wind is strong**: above 30 km/h, from your wind sensor or the weather entity.

Every threshold can be changed or turned off, and **every check only uses the data that's there**: if your weather service has no hourly forecast or no wind, that check is skipped and watering goes ahead. A missing data point never blocks the system.

### 📏 Optional flow sensor per zone
Got a water flow sensor or a smart water meter on a zone's line? Add it to the zone and:
- the liters are **measured** instead of estimated, in the log, the counters and the Energy dashboard;
- the zone's flow rate **calibrates itself** from the measurements;
- you get **alerts**: water flowing with the valve closed (leak), little or no water with the valve open (closed tap, clogged drippers), much more water than usual (broken pipe; the zone is closed right away);
- optionally the zone **waters by liters**: the valve closes when the liters decided by the formula or the AI have flowed, whatever the pressure.

It works with flow rate sensors (L/min, L/h, m³/h, gal/min…) and with meters that only go up (L, m³, gal, ft³…), recognized from their unit. Without a sensor, or if it stops answering, liters are counted as before: minutes × flow rate.

### 📱 Live Activities on iPhone and Android
While watering, your phone shows a **Live Activity** (lock screen and Dynamic Island on iPhone) or a **Live Update** (Android 16+):

```
💧 Watering · AI                                               17:41
1️⃣ Second floor · ends 17:41
2️⃣ Attic · ends 17:30
```

> You need the **Home Assistant (Companion) app** on your phone and **working remote access** to Home Assistant (Home Assistant Cloud / Nabu Casa or your own external URL). Details in the [guide, step 5](Live-Activities#5-live-activities-requirements-and-setup).

Updates are silent; sound plays only at start and end. At the end a liters summary appears (`☑️ Second floor · 30 min · 21.8 L`) and after 5 minutes the activity goes away by itself. It also works for valves opened by hand, showing the safety-close time. A tap opens the dashboard of your choice.

### 📒 Log and water use
A **calendar** records:
- every cycle, with real minutes and liters per zone and what started it;
- manual openings;
- skipped cycles, with the reason (rain, AI decision);
- the **next planned watering**.

The *Water today / this month / total* sensors, for the system and for each zone, can be added to the **Energy dashboard**.

### 🌊 Several passes, for soil that won't drink
Clay soil, slopes or pots that drain fast: instead of giving all the water at once, the zone splits it into **several passes with a pause in between**, so the water soaks in instead of running off. In sequence, the other zones water during the pause. It's optional, zone by zone: with a single pass nothing changes.

### 🔌 Pump or main valve, if you have one
If your water comes from a pump (well, tank, booster) or goes through a main valve, the integration turns it on and off together with the zones, in the right order: valve first, then pump; at the end pump first, then valve. It's an optional section of the wizard: if you don't have a pump, nothing changes.

### 🛡️ Built not to flood anything
- **Rain block** tied to the weather or, better, to **your own rain sensor**, plus **rain expected**, **frost** and **strong wind**.
- **Safety close** for valves opened by hand.
- **Automatic closing** of valves left open if Home Assistant restarts mid-cycle.
- **Three closing attempts** per valve, with an alert if it won't close.
- With a **pump**, never a pump running with every valve closed: it turns on after the valve and off before it.
- If the AI doesn't answer, you choose whether to water with the formula, turn the AI off or skip the cycle. Either way you get a notification.

### 🎛️ Four ready-to-use cards
They register themselves on install and need no mushroom, button-card or apexcharts.

- **`custom:irrigazione-ai-card`, the controls:**
  - the main tile with the status (running, idle with the next watering, skipped for rain, rain expected, frost, wind or by the AI);
  - the yellow *AI* and *Rain* buttons;
  - one tile per zone, with moisture (🔴 dry, 🟢 optimal, 💧 wet), planned and AI minutes, liters, end time and valve battery. It lights up blue with a swinging sprinkler while watering, and red when the soil is dry;
  - the manual timer row: the first button lets the formula or the AI decide, 15/30/60 fix the minutes of every zone ([details](Scheduling#6b-the-manual-timer-the-15-30-60-buttons));
  - the **schedule of each zone**: Off, every other day, Days, 7/7 and the weekdays to tap (today is marked with a dot under its name), with the next watering, plus the **self-learning** switch with the learned factor;
  - planned or AI durations, the AI decision with the *Analyze* button and the time remaining.
- **`custom:irrigazione-ai-log-card`, the irrigation log:** compact, one row per event (cycles, manual openings, skipped cycles with the reason) with day, time and liters, plus the next planned watering. Tap a row to see each zone's minutes and liters; "Show all" expands the list.
- **`custom:irrigazione-ai-moisture-card`, soil moisture of sensors of your choice:** the same chart with red, green and blue bands, for plants that aren't zones of the system (hand-watered pots, herbs…).
- **`custom:irrigazione-ai-charts-card`, the charts:** liters today, this month and in total; water use of the last 7 days as bars; outdoor weather of the last 24 hours; soil moisture of each zone over the last 5 days, with red, green and blue bands.

## 🔄 How a cycle comes about

```mermaid
flowchart LR
    A[Sunrise, sunset or fixed time<br/>day scheduled] --> B{Raining, rain expected,<br/>frost or strong wind?}
    M[Start now / action] --> B
    B -- yes --> X[Skipped<br/>logged in the calendar]
    B -- no --> C{Manual timer<br/>or given duration?}
    C -- yes --> F[Fixed minutes]
    C -- no --> D{AI analysis<br/>on?}
    D -- yes --> E[AI decides<br/>liters per zone] --> G[liters ÷ flow rate = minutes]
    D -- no --> H[Jinja formula<br/>per zone]
    E -. no answer .-> H
    E -- don't water --> X
    G --> L[× learned factor<br/>zones with self-learning]
    H --> L
    F --> R[Valves open<br/>Live Activity]
    L --> R
    R --> Z[Liters summary<br/>calendar + water use]
    R -. next 3 hours .-> K[Moisture peak<br/>updates the factor]
```
