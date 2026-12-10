# Live Activity

## 5. Live Activity: requisiti e impostazione

La Live Activity funziona solo se ci sono **tutte** queste condizioni:

- **App Home Assistant (Companion)** installata, aggiornata e collegata al tuo Home Assistant, con le **notifiche consentite**. Su iPhone controlla anche *Impostazioni iOS → Home Assistant → Live Activity* attivo.
- **Accesso remoto funzionante.** L'app deve raggiungere Home Assistant anche fuori casa: con **Home Assistant Cloud (Nabu Casa)** oppure con un tuo indirizzo esterno (HTTPS, port forwarding, reverse proxy, Cloudflare Tunnel…). L'indirizzo va inserito nell'app in *Impostazioni → Companion app → server → URL esterno*. Per provarlo, spegni il Wi-Fi del telefono e apri l'app: se vedi la dashboard, ci sei. Senza accesso remoto la Live Activity può non comparire o non aggiornarsi, e toccandola fuori casa la dashboard non si apre.
- **iPhone e iPad:** iOS/iPadOS 17.2 o successivo. Compare nella schermata di blocco e nella Dynamic Island.
- **Android:** Android 16 o successivo per il *Live Update*; sulle versioni precedenti arriva come notifica normale che si aggiorna al suo posto.

Se il telefono non compare nell'elenco dei dispositivi qui sotto, l'app non è collegata a questo Home Assistant: aprila ed effettua l'accesso.

Nel passo *Programmazione*, in **Dispositivi per la Live Activity**, l'elenco propone da solo i telefoni e tablet con l'app. Selezionali tutti quelli su cui la vuoi.

**Pagina da aprire** è la dashboard che si apre toccando la Live Activity. Si scrive come percorso, senza l'indirizzo del server: apri la dashboard dal browser e copia la parte dell'indirizzo dopo il nome del server. Per esempio da `http://homeassistant.local:8123/lovelace/irrigazione` scrivi `/lovelace/irrigazione`.
