# Pump or main valve

## 8d. Pump or main valve

Only if your zones get their water from a **pump** (well, tank, booster) or through a **main valve** that must open before the others. If you don't have one, skip this step: without a pump nothing changes.

You set it in *Settings → Devices & services → Irrigazione AI → Configure*, in the **Pump or main valve (optional)** section at the bottom of the *Scheduling* step: it stays collapsed until you open it. It asks for the entity (`switch.…` or `valve.…`, not one of the zone valves) and a **delay** in seconds (5 by default).

What it does:

- **It follows the zones.** The pump is on whenever at least one zone is open, whatever the reason: scheduled cycle, start from the card, tap on a zone, a valve opened by hand or by another automation. When the last zone closes, the pump turns off.
- **Safe order.** When starting, the zone valve opens first and the pump turns on after the delay. At the end the pump turns off first and the last valve closes after the delay. This way the pump never pushes against closed valves, which is harmful for many pumps. With a plain main valve the order makes no difference.
- **Zones in sequence.** The next zone opens just before the previous one closes, so the pump stays on for the whole cycle instead of stopping and restarting at every zone.
- **Stop, errors and restarts.** Stopping the cycle, or on an error, the pump turns off first and then the valves close. With *Close valves on startup* on, a pump left on with no zone open after a restart is turned off. Turning it off uses the same three attempts as the valves, with an alert if it won't turn off.

If you turn the pump on yourself, by hand, with the zones closed, the integration leaves it alone: it only turns it off when the last zone closes.
