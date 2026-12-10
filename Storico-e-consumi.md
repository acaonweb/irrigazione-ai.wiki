# Storico e consumi

## 📒 Storico e consumi

I litri si calcolano come tempo di apertura per portata, oppure si misurano se la zona ha un sensore di portata, per ogni apertura (cicli e manuali), e si aggiornano ogni 30 secondi mentre una valvola è aperta. "Oggi" si azzera a mezzanotte, "questo mese" il primo del mese. Storico e contatori restano dopo i riavvii (sono salvati in `.storage`) e vengono cancellati se rimuovi l'integrazione. Il registro conserva gli ultimi 1000 eventi.

### Nella dashboard Energia

Home Assistant ha una dashboard già pronta per i consumi di casa, **Energia**, con grafici per giorno, settimana, mese e anno. Non compare nella dashboard Panoramica: è una voce a parte nella barra laterale, e appare solo dopo che le hai dato almeno una fonte. I sensori *Acqua* dell'integrazione sono già nel formato giusto (litri, contatore che sale), quindi puoi usarli lì.

1. **Impostazioni → Dashboard → Energia** (oppure apri direttamente `/config/energy`).
2. Nella sezione **Consumo d'acqua** premi **Aggiungi fonte d'acqua**.
3. Scegli **Acqua totale** dell'impianto, per il consumo complessivo dell'irrigazione, oppure **Acqua totale** di ogni zona, aggiungendole una per una, per vedere i consumi separati. Non mettere sia il totale dell'impianto sia quelli delle zone, altrimenti i litri si contano due volte.
4. Salva. Nella barra laterale compare **Energia**; i grafici si riempiono dalla prima ora completa dopo l'aggiunta (lo storico precedente non viene ricostruito).
