# Meteo, pioggia, gelo e vento

## Servizio meteo e sensori tuoi

Il primo passo del wizard ha un'**entità meteo** (qualsiasi servizio meteo di Home Assistant, per esempio Met.no) e alcuni sensori facoltativi. Si possono combinare: i sensori danno i valori di *adesso* misurati a casa tua, l'entità meteo dà le *previsioni*, che un sensore non può dare.

| Dato | Da dove arriva | A cosa serve |
| --- | --- | --- |
| Temperatura adesso | Sensore temperatura esterna, altrimenti l'entità meteo | Formula (`temperature`), AI, gelo adesso, "solo se fa caldo" |
| Umidità adesso | Sensore umidità esterna, altrimenti l'entità meteo | Formula (`humidity`), AI |
| Piove adesso | Sensore di pioggia, altrimenti l'entità meteo | Blocco pioggia |
| Vento adesso | Anemometro, altrimenti l'entità meteo | Blocco vento |
| Pioggia prevista, gelo previsto, massima prevista, prossime 12 ore | Entità meteo (previsione oraria) | Blocco pioggia prevista, blocco gelo, seconda partenza, AI |

Se un sensore smette di rispondere, il suo valore si prende dall'entità meteo; se manca anche quello, il controllo che lo usa si salta e l'irrigazione va avanti.

## 3 bis. Pioggia: meteo o sensore tuo

Il **blocco pioggia** (interruttore *Blocco pioggia*, pulsante giallo *Pioggia* della card) impedisce l'avvio se sta piovendo. Per saperlo l'integrazione usa:

1. il **sensore pioggia**, se l'hai indicato nel primo passo del wizard (o in *Configura*);
2. altrimenti l'**entità meteo**, che però è una previsione per la tua zona e non sa se piove proprio sul tuo balcone.

Il sensore pioggia può essere:

| Tipo | Esempi | Quando dice "piove" |
| --- | --- | --- |
| Sensore binario | Sensore di pioggia Zigbee, contatto bagnato, `binary_sensor.rain` di una stazione meteo | Quando è **acceso** |
| Sensore numerico | Intensità di pioggia (mm/h) o pioggia caduta (mm) di Ecowitt, Netatmo, pluviometro | Quando il valore è **maggiore di 0** |
| Sensore di testo | Stato "rain"/"raining"/"wet" (anche in italiano: "pioggia", "bagnato") | Quando il testo indica pioggia |

Per il blocco conviene un sensore di **intensità** (mm/h) o un sensore binario: un contatore della pioggia caduta *oggi* resta sopra 0 fino a mezzanotte e bloccherebbe anche le irrigazioni della sera dopo un acquazzone del mattino. Se ti serve proprio quel comportamento, va bene così.

Se il sensore smette di rispondere (non disponibile), l'integrazione torna a usare il meteo: non resti senza blocco. Il sensore viene usato anche dall'**AI** (se piove adesso e quante ore ha piovuto nelle ultime 12) e nella **formula**, con la variabile `raining` (vero o falso).

**Pioggia prevista, gelo e vento.** Nelle opzioni (*Programmazione*) ci sono altri tre controlli, fatti al momento di partire:

| Controllo | Default | Dati usati | Per spegnerlo |
| --- | --- | --- | --- |
| **Pioggia prevista entro** | 2 ore | Previsioni orarie dell'entità meteo: un'ora conta come piovosa con condizione di pioggia, almeno 0,5 mm o probabilità dal 70% in su | 0 ore (o spegni il blocco pioggia) |
| **Gelo: non irrigare sotto** | 3 °C | Temperatura esterna (sensore o meteo) e le prossime 3 ore di previsione | Campo vuoto |
| **Vento forte: non irrigare sopra** | 30 km/h | Sensore vento, oppure il vento dell'entità meteo se il sensore manca o non risponde | 0 km/h |

La pioggia prevista segue l'interruttore *Blocco pioggia*, come la pioggia in corso; gelo e vento sono sempre attivi finché hanno una soglia. Se un dato manca (niente previsioni orarie, niente vento, niente temperatura) quel controllo **si salta** e l'irrigazione va avanti. Ogni ciclo saltato finisce nel calendario con il motivo e arriva una notifica.

### Irrigare lo stesso, nonostante un blocco

Avviando dalla card (riquadro principale o interruttore *Irrigazione*), o all'orario programmato, i blocchi attivi valgono sempre. Se hai deciso che stavolta vuoi irrigare comunque, hai quattro strade.

**1. Un ciclo intero, ignorando i blocchi.** L'azione `irrigazione_ai.start` ha l'opzione `force`: con `force: true` il ciclo parte anche se piove, se è prevista pioggia, se gela o se c'è vento forte. Vale solo per quella partenza; le soglie restano come sono.

- Dal menu: **Strumenti → Azioni** (prima della 2026.8: *Strumenti per sviluppatori → Azioni*), scegli **Irrigazione AI: Avvia irrigazione**, attiva **Ignora i blocchi meteo** e premi **Esegui azione**. Puoi anche indicare una **Durata** in minuti per tutte le zone; se la lasci vuota decidono formula o AI.
- In YAML, in un'automazione o in uno script:

```yaml
action: irrigazione_ai.start
data:
  force: true
  duration: 15   # facoltativo: minuti per ogni zona
```

- **Un pulsante nella dashboard:** crea uno script con l'azione qui sopra (*Impostazioni → Automazioni e scene → Script → Aggiungi script*, poi *Modifica in YAML*), quindi aggiungi alla dashboard una card *Pulsante* che lo esegue.

**2. Una sola zona, subito.** Tocca il riquadro della zona nella card: la valvola si apre senza controlli meteo e si richiude da sola dopo i minuti della *chiusura di sicurezza*. Toccala di nuovo per chiuderla prima. È l'ideale per una bagnata veloce a un vaso.

**3. Solo per la pioggia: spegni il pulsante *Pioggia*.** Con il pulsante giallo *Pioggia* della card spento (interruttore *Blocco pioggia*), pioggia in corso e pioggia prevista non fermano più niente: partono sia i cicli programmati sia quelli avviati dalla card. Gelo e vento restano attivi. Ricordati di riaccenderlo, perché resta spento anche dopo un riavvio.

**4. Se il blocco scatta troppo spesso,** non forzarlo ogni volta: cambia le soglie in *Impostazioni → Dispositivi e servizi → Irrigazione AI → Configura*, passo *Programmazione*. Un campo del gelo vuoto, vento a 0 o pioggia prevista a 0 ore spengono il controllo corrispondente.
