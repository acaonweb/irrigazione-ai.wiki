# Card

## 🎛️ Card

Le trovi in *Aggiungi scheda* cercando **"Irrigazione AI"**, oppure in YAML:

```yaml
type: custom:irrigazione-ai-card          # comandi
title: Irrigazione Generale               # facoltativo
entity: sensor.irrigazione_stato          # facoltativo, se hai più impianti
time_format: "24"                         # facoltativo: "24" o "12" (default: opzioni dell'integrazione o profilo)
date_format: dmy                          # facoltativo: dmy, mdy o ymd
```

```yaml
type: custom:irrigazione-ai-charts-card   # grafici
title: Consumo 7 giorni                   # facoltativo: titolo del grafico a colonne
```

```yaml
type: custom:irrigazione-ai-log-card      # registro
log_rows: 3                               # facoltativo: righe prima di "Mostra tutti"
log_items: 8                              # facoltativo: eventi massimi
```

```yaml
type: custom:irrigazione-ai-moisture-card  # umidità del terriccio di sensori a scelta
entities:
  - entity: sensor.prezzemolo_umidita
    name: Prezzemolo
  - entity: sensor.rosmarino_umidita
    name: Rosmarino
hours: 120                                 # facoltativo: ore mostrate (default 5 giorni)
threshold: 25                              # facoltativo: soglia "secco" (default quella dell'impianto)
```

Le colonne dei 7 giorni usano le statistiche di Home Assistant, calcolate alla fine di ogni ora: su un'installazione nuova compaiono dopo il primo ciclo e la prima ora completa.

**Vista pronta**, due colonne: comandi e registro a sinistra, grafici a destra (modifica dashboard → ⋮ → *Editor di configurazione*, oppure una nuova vista in YAML):

```yaml
title: Irrigazione
path: irrigazione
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

Toccando una zona apri o chiudi la sua valvola (vale la chiusura di sicurezza). Toccando una durata si aprono i dettagli del sensore. La batteria della valvola viene trovata da sola, se il dispositivo della valvola ha un sensore batteria. I grafici si aggiornano ogni 10 minuti.
