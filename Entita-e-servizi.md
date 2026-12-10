# Entità, servizi e automazioni

## 🧩 Entità

| Entità | A cosa serve |
| --- | --- |
| Interruttore *Irrigazione* | Acceso = ciclo in corso. Accenderlo avvia, spegnerlo ferma e chiude le valvole |
| Interruttore *Blocco pioggia* | Se piove, o è prevista pioggia entro le ore impostate, il ciclo non parte |
| Interruttore *Analisi AI* | A ogni ciclo l'AI decide se e quanto irrigare |
| Selettore *Timer manuale* | Spento, oppure 15/30/60 minuti per ogni zona al posto di formula e AI; resta finché non lo cambi |
| Pulsanti *Avvia ora*, *Ferma*, *Analizza ora* | Comandi immediati |
| Sensori *Stato*, *Tempo rimanente*, *Prossima irrigazione*, *Ultima irrigazione*, *Ultimo blocco* | Stato dell'impianto |
| Sensore *Decisione AI* | Irrigare / Saltare / Errore, con motivo e litri per zona |
| Sensori *Acqua oggi*, *Acqua questo mese*, *Acqua totale* | Litri di tutte le zone |
| Calendario *Registro irrigazioni* | Cicli, aperture manuali, cicli saltati, prossima irrigazione |
| Per zona: sensore binario *Terriccio secco* | Acceso dopo 5 minuti sotto la soglia; attributi `moisture` e `threshold` |
| Per zona: selettore *Programmazione* | Spenta, un giorno sì e uno no, giorni scelti, tutti i giorni; negli attributi i giorni (`days`) e la prossima irrigazione della zona (`next_run`) |
| Per zona: interruttore *Autoapprendimento* | Accende o spegne l'autoapprendimento della zona; negli attributi fattore, cicli appresi, ultimo picco e obiettivo |
| Per zona: sensore *Fattore appreso* | Il fattore di correzione della zona (1 = nessuna), con il suo storico |
| Per zona: sensore binario *Problema acqua* | Solo con un sensore di portata: acceso con perdita, poca o niente acqua, o troppa acqua (attributo `problem`: `leak`, `no_flow`, `high_flow`) |
| Per zona: *Durata prevista*, *Durata AI*, *Fine prevista*, *Acqua oggi*, *Acqua totale* | Minuti, litri e orari della zona; nella durata prevista ci sono anche formula usata ed eventuale errore; con la dose a litri *Fine prevista* è una stima e contiene `liters_target` e `liters_done` |

## 🛠️ Servizi

| Servizio | Cosa fa |
| --- | --- |
| `irrigazione_ai.start` | Avvia un ciclo. Facoltativi: `config_entry_id`, `duration` (minuti per tutte le zone), `force` (ignora pioggia, pioggia prevista, gelo e vento) |
| `irrigazione_ai.stop` | Ferma il ciclo e chiude le valvole |
| `irrigazione_ai.set_schedule` | Cambia la programmazione di una zona (destinazione: il suo selettore *Programmazione*). `mode`: `off`, `alternate`, `days`, `daily`; `days`: per esempio `[mon, wed, sat, sun]`. Solo i giorni impostano anche "giorni scelti"; una lista vuota spegne la zona |
| `irrigazione_ai.analyze` | Chiede all'AI una valutazione senza irrigare e restituisce decisione, motivo, litri e minuti per zona |
| `irrigazione_ai.reset_learning` | Riporta a 1 il fattore appreso di una zona (destinazione: il suo interruttore *Autoapprendimento*) |

## 9. Usare l'integrazione nelle tue automazioni

Tutto quello che vedi nella card è un'entità o un'azione, quindi puoi usarlo nelle automazioni. Alcuni esempi:

```yaml
# Spegne una zona da novembre a marzo e la riaccende in primavera
triggers:
  - trigger: time
    at: "08:00:00"
actions:
  - action: irrigazione_ai.set_schedule
    target:
      entity_id: select.balcone_programmazione
    data:
      mode: "{{ 'off' if now().month in [11, 12, 1, 2, 3] else 'days' }}"
```

```yaml
# Avvia un ciclo extra di 10 minuti se fa molto caldo
triggers:
  - trigger: numeric_state
    entity_id: sensor.temperatura_esterna
    above: 35
actions:
  - action: irrigazione_ai.start
    data:
      duration: 10
```

```yaml
# Notifica speciale quando l'AI decide di non irrigare
triggers:
  - trigger: state
    entity_id: sensor.irrigazione_decisione_ai
    to: skip
actions:
  - action: notify.mobile_app_mio_telefono
    data:
      message: "Oggi niente acqua: {{ state_attr('sensor.irrigazione_decisione_ai', 'reason') }}"
```

I nomi delle entità dipendono dal nome che hai dato all'impianto e alle zone: li trovi in *Impostazioni → Dispositivi e servizi → Irrigazione AI*.
