# Live Activities

## 5. Live Activities: requirements and setup

The Live Activity works only when **all** of these are in place:

- **Home Assistant (Companion) app** installed, up to date and connected to your Home Assistant, with **notifications allowed**. On iPhone also check that *iOS Settings → Home Assistant → Live Activities* is on.
- **Working remote access.** The app must reach Home Assistant away from home too: with **Home Assistant Cloud (Nabu Casa)** or your own external URL (HTTPS, port forwarding, reverse proxy, Cloudflare Tunnel…). The URL must be entered in the app under *Settings → Companion app → server → External URL*. To test it, turn off your phone's Wi-Fi and open the app: if you see the dashboard, you're set. Without remote access the Live Activity may not appear or not update, and tapping it away from home won't open the dashboard.
- **iPhone and iPad:** iOS/iPadOS 17.2 or later. It appears on the lock screen and in the Dynamic Island.
- **Android:** Android 16 or later for the *Live Update*; on older versions it arrives as a regular notification that updates in place.

If your phone isn't in the device list below, the app isn't connected to this Home Assistant: open it and sign in.

In the *Scheduling* step, **Live Activity devices** lists the phones and tablets with the app by itself. Select every one you want it on.

**Page to open on tap** is the dashboard that opens when you tap the Live Activity. Enter it as a path, without the server address: open the dashboard in a browser and copy the part of the address after the server name. For example from `http://homeassistant.local:8123/lovelace/irrigation` enter `/lovelace/irrigation`.
