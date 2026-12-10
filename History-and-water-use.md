# History and water use

## 📒 History and water use

Liters are computed as opening time × flow rate, or measured when the zone has a flow sensor, for every opening (cycles and manual), and update every 30 seconds while a valve is open. "Today" resets at midnight, "this month" on the first of the month. History and counters survive restarts (they're saved in `.storage`) and are deleted if you remove the integration. The log keeps the last 1000 events.

### In the Energy dashboard

Home Assistant has a built-in dashboard for household consumption, **Energy**, with daily, weekly, monthly and yearly charts. It's not part of the Overview dashboard: it's a separate item in the sidebar, and it only shows up once you've given it at least one source. The integration's *Water* sensors are already in the right format (liters, a counter that only goes up), so you can use them there.

1. **Settings → Dashboards → Energy** (or open `/config/energy` directly).
2. In the **Water consumption** section press **Add water source**.
3. Pick the system's **Water total**, for the total water used by irrigation, or each zone's **Water total**, adding them one by one, to see usage per zone. Don't add both the system total and the zones, or the liters get counted twice.
4. Save. **Energy** appears in the sidebar; the charts fill in from the first full hour after adding it (earlier history isn't rebuilt).
