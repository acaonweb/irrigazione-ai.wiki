# Notifications

## 4. Notifications: how to get them

The integration sends notifications for: start (with each zone's minutes), end, interruption, cycle skipped (rain, rain expected, frost, wind or AI), AI error, valve closed by the safety close, valve that won't close, dry soil.

It sends them to the services you enter in the *Other notifications* field (*Scheduling* step). You can enter more than one: every message goes to all of them.

**First of all, the service must be added to Home Assistant.** Irrigazione AI doesn't connect to Telegram, Pushover or email by itself: it uses the notification services Home Assistant already has. Almost all of them are added from *Settings → Devices & services → Add integration*, searching for the service's name; a few are still set up in `configuration.yaml`. Each one has its own official guide, with the steps and what you need (account, key, bot…).

You can enter two kinds of names in the field, and both work:
- a **notify action**, such as `notify.pushover` or `notify.mobile_app_my_phone`;
- a **notify entity**, such as `notify.telegram_bot_chat`: newer integrations (Telegram, ntfy, email…) create entities instead of actions, and the integration uses them with `notify.send_message`.

The most popular services:

| Service | What to enter | How to add it to Home Assistant |
| --- | --- | --- |
| **Home Assistant app** (iPhone, Android) | `notify.mobile_app_<phone_name>` | Install the app and connect it: [app notifications guide](https://companion.home-assistant.io/docs/notifications/notifications-basic/) |
| **Telegram** | the chat entity, e.g. `notify.telegram_bot_chat` | Create a bot with BotFather, then the [Telegram bot](https://www.home-assistant.io/integrations/telegram_bot/) integration |
| **Pushover** | `notify.pushover` | One-time paid app, then the [Pushover](https://www.home-assistant.io/integrations/pushover/) integration |
| **ntfy** | the topic entity, e.g. `notify.my_topic` | Free, self-hosted too: the [ntfy](https://www.home-assistant.io/integrations/ntfy/) integration |
| **Email** | the recipient entity, e.g. `notify.john` | A mail account with SMTP: the [SMTP](https://www.home-assistant.io/integrations/smtp/) integration |
| **Discord** | the channel entity, or the action named after your app | A Discord bot: the [Discord](https://www.home-assistant.io/integrations/discord/) integration |
| **Slack** | `notify.<team_name>` | A Slack app: the [Slack](https://www.home-assistant.io/integrations/slack/) integration |
| **Signal** | `notify.signal` (the name you choose) | Needs the Signal REST API service and a dedicated number; set up in YAML: [Signal Messenger](https://www.home-assistant.io/integrations/signal_messenger/) |
| **Home Assistant notifications** (the bell) | `notify.persistent_notification` | Nothing, it's always there |

There are many more (Pushbullet, Matrix, SMS, Alexa…): the full list is on the [notifications integrations](https://www.home-assistant.io/integrations/#notifications) page, and how notifications work in general is explained in the [Notifications](https://www.home-assistant.io/integrations/notify/) guide.

**How to find the exact name:**
- for an **action**: open *Tools → Actions* (before 2026.8 *Developer tools*), type `notify.` in the search and copy the name;
- for an **entity**: open *Settings → Devices & services → Entities*, search for `notify.` and copy the entity ID.

To try a service before adding it to the integration, send a test message from *Tools → Actions*: if it arrives there, it will arrive from Irrigazione AI too.

Notifications and the Live Activity are two different things and can be used together: notifications are single messages, the Live Activity is a tile that stays on screen and updates while watering.
