# Flow sensor and water by liters

## 8c. Flow sensor: measured liters and water alerts

Without a sensor the integration **estimates** the liters: minutes the valve stays open × the zone's flow rate. It works well as long as the flow rate you entered is right and the pressure doesn't change. A flow sensor on the zone's line **measures** them instead.

**Which sensors work.** Two kinds, recognized by themselves from the unit of measurement:

| Kind | Example units | How liters are computed | Typical devices |
| --- | --- | --- | --- |
| **Flow rate** (how much is flowing now) | L/min, L/h, m³/h, gal/min, gal/h, ft³/min | Flow rate × time | Turbine flow sensors read by ESPHome or a Shelly |
| **Meter** (how much has flowed in total, only goes up) | L, m³, gal, ft³ | Difference between two readings | Zigbee or Wi-Fi smart water meters |

Everything is converted to liters internally, whatever the unit. The form refuses a sensor that doesn't measure water (for example a temperature). One sensor **per zone**, on that zone's line: a single meter on the main supply would count every zone's water together.

**How to add it.** *Reconfigure* the zone and pick the sensor in *Flow sensor*. The integration reloads.

**What changes.**
- **Measured liters** in the log, the *Water* counters and the Energy dashboard. If the sensor stops answering for a while, that stretch is counted with the estimate, so the totals never stay empty. A meter that updates late is waited for 2 minutes after the valve closes.
- **Self-calibrating flow rate.** After every opening of at least 2 minutes the measured flow rate updates a running average, which is then used instead of the one in the form: to turn the AI's liters into minutes, in the formula (`flow_rate`) and for the estimates. You'll find both in the attributes of the zone's *Water total* sensor (`configured_flow_rate`, `measured_flow_rate`, `flow_rate_used`). `irrigazione_ai.reset_learning` starts over.
- **Alerts**, as a notification on the *Other notifications* services and on the zone's *Water problem* binary sensor (the `problem` attribute says which one); the zone also turns red on the card:

| Alert | When | What happens |
| --- | --- | --- |
| **Leak** | At least 1 L flows with the valve closed | Notification; clears after an hour with no water or at the next opening |
| **Little or no water** | Less than 20% of the expected water (after 3 minutes with a flow rate sensor, at the end of the opening with a meter) | Notification: check the tap, the filter, the drippers |
| **Too much water** | More than 2.5 times the expected water after the first minute (5 times until the flow rate has been calibrated, in case the one in the form is far off) | **The valve is closed** and you get a notification: check for a broken or detached pipe |

An opening with an alert doesn't change the calibrated flow rate: a fault isn't the zone's real flow.

**Watering by liters.** Turn on *Water by liters* in the zone form (it needs the flow sensor) and the valve no longer closes after a number of minutes but when the right liters have flowed. Useful when the pressure changes during the day or between seasons.
- **How many liters.** The AI already decides in liters: those are used, multiplied by the self-learning factor if it's on. With the formula, which gives minutes, the liters are minutes × calibrated flow rate (20 min × 0.7 L/min = 14 L). Either way never less than the minimum duration's worth nor more than the maximum's.
- **Time is still there.** The end time becomes an estimate (liters left ÷ flow rate), and the **maximum duration** stays as a safety limit: the valve closes then even if the liters haven't arrived.
- **If something goes wrong** the zone finishes **by time**, with the planned minutes, as if it had no sensor: when the sensor stops answering during watering, or when it sees little or no water (so a faulty sensor can't keep the valve open until the maximum).
- **When it isn't used:** with the manual timer or with a duration given to `irrigazione_ai.start`, the minutes you chose apply.
- **On the card** the zone shows the dose (`🎯 14 L · ~20 min`) and, while watering, the progress (`💧 9 / 14 L`) with the end time preceded by `~`. The Live Activity shows the liters and the estimated end time too.
