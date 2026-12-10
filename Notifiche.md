# Notifiche

## 4. Notifiche: come riceverle

L'integrazione invia notifiche per: avvio (con i minuti di ogni zona), fine, interruzione, ciclo saltato (pioggia, pioggia prevista, gelo, vento o AI), errore dell'AI, valvola chiusa dalla sicurezza, valvola che non si chiude, terriccio secco.

Le manda ai servizi che scrivi nel campo *Altre notifiche* (passo *Programmazione*). Puoi metterne più di uno: ogni messaggio arriva a tutti.

**Prima di tutto il servizio va aggiunto a Home Assistant.** Irrigazione AI non si collega da sola a Telegram, Pushover o alla posta: usa i servizi di notifica che Home Assistant ha già. Quasi tutti si aggiungono da *Impostazioni → Dispositivi e servizi → Aggiungi integrazione*, cercando il nome del servizio; pochi si configurano ancora in `configuration.yaml`. Ognuno ha la sua guida ufficiale, con i passaggi e cosa ti serve (account, chiave, bot…).

Nel campo puoi scrivere due tipi di nomi, e vanno bene tutti e due:
- un'**azione di notifica**, come `notify.pushover` o `notify.mobile_app_mio_telefono`;
- un'**entità di notifica**, come `notify.telegram_bot_chat`: le integrazioni più recenti (Telegram, ntfy, email…) creano entità invece di azioni, e l'integrazione le usa con `notify.send_message`.

I servizi più usati:

| Servizio | Cosa scrivere | Come aggiungerlo a Home Assistant |
| --- | --- | --- |
| **App Home Assistant** (iPhone, Android) | `notify.mobile_app_<nome_telefono>` | Installa l'app e collegala: [guida alle notifiche dell'app](https://companion.home-assistant.io/docs/notifications/notifications-basic/) |
| **Telegram** | l'entità del chat, es. `notify.telegram_bot_chat` | Crei un bot con BotFather, poi l'integrazione [Telegram bot](https://www.home-assistant.io/integrations/telegram_bot/) |
| **Pushover** | `notify.pushover` | App a pagamento una tantum, poi l'integrazione [Pushover](https://www.home-assistant.io/integrations/pushover/) |
| **ntfy** | l'entità del topic, es. `notify.mio_topic` | Gratuito, anche self-hosted: integrazione [ntfy](https://www.home-assistant.io/integrations/ntfy/) |
| **Email** | l'entità del destinatario, es. `notify.mario` | Un account di posta con SMTP: integrazione [SMTP](https://www.home-assistant.io/integrations/smtp/) |
| **Discord** | l'entità del canale, oppure l'azione col nome della tua app | Un bot Discord: integrazione [Discord](https://www.home-assistant.io/integrations/discord/) |
| **Slack** | `notify.<nome_del_team>` | Un'app Slack: integrazione [Slack](https://www.home-assistant.io/integrations/slack/) |
| **Signal** | `notify.signal` (il nome che scegli tu) | Serve il servizio Signal REST API e un numero dedicato; si configura in YAML: [Signal Messenger](https://www.home-assistant.io/integrations/signal_messenger/) |
| **Notifiche di Home Assistant** (la campanella) | `notify.persistent_notification` | Niente, c'è sempre |

Ce ne sono molti altri (Pushbullet, Matrix, SMS, Alexa…): l'elenco completo è nella pagina delle [integrazioni di notifica](https://www.home-assistant.io/integrations/#notifications), e come funzionano le notifiche in generale è spiegato nella guida [Notifications](https://www.home-assistant.io/integrations/notify/).

**Come trovare il nome esatto:**
- per un'**azione**: apri *Strumenti → Azioni* (prima della 2026.8 *Strumenti per sviluppatori*), scrivi `notify.` nella ricerca e copia il nome;
- per un'**entità**: apri *Impostazioni → Dispositivi e servizi → Entità*, cerca `notify.` e copia l'ID entità.

Per provare un servizio prima di metterlo nell'integrazione, da *Strumenti → Azioni* manda un messaggio di prova: se arriva lì, arriva anche da Irrigazione AI.

Le notifiche e la Live Activity sono due cose diverse e si possono usare insieme: le notifiche sono messaggi singoli, la Live Activity è un riquadro che resta sullo schermo e si aggiorna durante l'irrigazione.
