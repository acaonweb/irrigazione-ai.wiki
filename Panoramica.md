# Panoramica

## ✨ Cosa sa fare

### 🧭 Un wizard al posto delle automazioni
Impianto, zone, programmazione, formula, AI e notifiche si configurano in pochi passi guidati, con descrizioni chiare per ogni campo. Le zone si aggiungono e si modificano quando vuoi dalla pagina dell'integrazione. Nessun file YAML, nessun riavvio.

### 🌱 Ogni zona è diversa
Una zona è una valvola (`switch` o `valve`) con i suoi dati:
- sensore di umidità del terriccio;
- portata in L/min;
- durata minima e massima;
- coefficiente;
- volume del terriccio;
- esposizione;
- **piante** che ci crescono, scritte con parole tue (per esempio "rosmarino e lavanda" o "pomodori").

Le zone partono in parallelo o una dopo l'altra, utile se la pressione dell'acqua è bassa.

### 📅 Ogni zona ha i suoi giorni
Per ogni zona scegli quando irrigare, anche direttamente dalla card:
- **spenta**;
- **un giorno sì e uno no**, a partire dal giorno in cui lo scegli;
- **giorni scelti**, quanti ne vuoi (per esempio lunedì, mercoledì, sabato e domenica);
- **tutti i giorni**.

All'orario programmato partono solo le zone in programma quel giorno. *Avvia ora* irriga tutte le zone tranne quelle spente. Cambiare i giorni non ricarica l'integrazione e non interrompe un ciclo in corso.

D'estate puoi aggiungere una **seconda partenza** nello stesso giorno, per esempio all'alba oltre che al tramonto, anche **solo quando fa caldo** (massima prevista sopra una soglia a tua scelta). È facoltativa: se non la accendi, l'orario resta uno solo.

### 🧪 La formula la scrivi tu
La durata si calcola con un **template Jinja** nello stesso editor di Home Assistant. Hai a disposizione umidità, temperatura, meteo, portata, volume, esposizione e qualsiasi `states('sensor.xxx')`. Prima di salvare vedi **in anteprima quanti minuti darebbe a ogni zona** con i valori di adesso. Vuoi solo un timer fisso? `{{ 20 }}` e hai finito.

### 🤖 Un agronomo AI, senza server esterni
Accendi *Analisi AI* e prima di ogni ciclo un modello decide **se irrigare e quanti litri dare a ogni zona**. Tiene conto di:
- evapotraspirazione;
- pioggia caduta nelle ultime 12 ore (dallo storico di Home Assistant);
- previsioni orarie;
- esposizione e volume del terriccio;
- le **piante** di ogni zona: rosmarino, lavanda e succulente vogliono poca acqua, ortaggi e piante giovani di più.

Funziona con un'**entità AI Task** già configurata in Home Assistant oppure con la **tua API key** (OpenAI, Anthropic Claude, Google Gemini), o con **Ollama in locale**. Prima di salvare la chiave viene verificata con una richiesta di prova. Il pulsante *Analizza ora* ti fa vedere cosa farebbe l'AI senza aprire una valvola.

E il **prompt è tuo**: si modifica nelle opzioni come template Jinja, con tutti i dati a disposizione. Il formato della risposta lo aggiunge sempre l'integrazione, quindi nessuna modifica può rompere il calcolo dei litri.

### 🌵 Allarme terriccio secco
Se l'umidità del terriccio di una zona resta **sotto la soglia per 5 minuti** (25% di default, si cambia nelle opzioni; 0 = spento) arriva una notifica sui servizi di *Altre notifiche*, per esempio Pushover. Una sola per episodio: la zona torna "normale" quando risale di almeno 3 punti sopra la soglia. Ogni zona con sensore ha il sensore binario *Terriccio secco*, utile per la dashboard o per le tue automazioni, e la card colora di rosso la zona con la stessa soglia.

### 🧠 Ogni zona impara la sua dose
Accendi l'**autoapprendimento** su una zona (nel form della zona o direttamente dalla card) e la zona corregge da sola la sua dose. Dopo ogni irrigazione guarda fin dove sale l'umidità del terriccio nelle 3 ore successive. Se il picco resta sotto l'obiettivo (60% di default), la volta dopo la zona riceve un po' più d'acqua; se lo supera, un po' meno. La correzione è un fattore che moltiplica i minuti della formula o dell'AI, al massimo del 15% per ciclo e tra ×0,5 e ×2, sempre entro minimo e massimo della zona. Serve un sensore di umidità del terriccio; un campione si scarta se nel frattempo piove, e i cicli a durata fissa non contano. Scegli tu zona per zona: sul balcone sì, in mansarda no.

### ☔ Pioggia in arrivo, gelo e vento
Oltre alla pioggia in corso, un ciclo si salta quando:
- è **prevista pioggia** nelle prossime ore (2 di default), dalle previsioni orarie dell'entità meteo;
- c'è **rischio gelo**: temperatura sotto i 3 °C adesso o nelle prossime 3 ore;
- c'è **vento forte**: sopra i 30 km/h, dal tuo sensore vento o dall'entità meteo.

Ogni soglia si cambia o si spegne, e **ogni controllo usa solo i dati che ci sono**: se il tuo servizio meteo non dà le previsioni orarie o il vento, quel controllo si salta e l'irrigazione va avanti. Un dato mancante non blocca mai l'impianto.

### 📏 Sensore di portata facoltativo per zona
Hai un sensore di portata o un contatore d'acqua smart sulla linea di una zona? Aggiungilo alla zona e:
- i litri sono **misurati** invece che stimati, nel registro, nei contatori e nella dashboard Energia;
- la portata della zona **si tara da sola** con le misure;
- arrivano gli **avvisi**: acqua che passa a valvola chiusa (perdita), poca o niente acqua a valvola aperta (rubinetto chiuso, gocciolatori intasati), molta più acqua del solito (tubo rotto; la zona si chiude subito);
- se vuoi, la zona **irriga a litri**: la valvola si chiude quando sono passati i litri decisi da formula o AI, qualunque sia la pressione.

Funziona con i sensori di portata (L/min, L/h, m³/h, gal/min…) e con i contatori che salgono sempre (L, m³, gal, ft³…), riconosciuti dall'unità di misura. Senza sensore, o se smette di rispondere, i litri si contano come prima: minuti × portata.

### 📱 Live Activity su iPhone e Android
Durante l'irrigazione il telefono mostra una **Live Activity** (schermata di blocco e Dynamic Island su iPhone) o un **Live Update** (Android 16+):

```
💧 Irrigazione in corso · AI                                   17:41
1️⃣ Secondo piano · fine 17:41
2️⃣ Sottotetto · fine 17:30
```

> Serve l'**app Home Assistant (Companion)** sul telefono e un **accesso remoto funzionante** a Home Assistant (Home Assistant Cloud / Nabu Casa o un tuo indirizzo esterno). Dettagli nella [guida, punto 5](Live-Activity#5-live-activity-requisiti-e-impostazione).

Gli aggiornamenti sono silenziosi, il suono arriva solo all'avvio e alla fine. Alla fine compare il riepilogo dei litri (`☑️ Secondo piano · 30 min · 21,8 L`) e dopo 5 minuti l'attività sparisce da sola. Funziona anche per le valvole aperte a mano, con l'ora della chiusura di sicurezza. Un tocco apre la dashboard che scegli.

### 📒 Registro e consumi d'acqua
Un **calendario** registra:
- ogni ciclo, con minuti e litri reali per zona e da dove è partito;
- le aperture manuali;
- i cicli saltati, con il motivo (pioggia, decisione dell'AI);
- la **prossima irrigazione prevista**.

I sensori *Acqua oggi / questo mese / totale*, per l'impianto e per ogni zona, si possono aggiungere alla **dashboard Energia**.

### 🌊 Più passate, per la terra che non beve
Terriccio argilloso, pendii o vasi che drenano in fretta: invece di dare tutta l'acqua in una volta, la zona la divide in **più passate con una pausa in mezzo**, così l'acqua penetra invece di scorrere via. In sequenza, durante la pausa irrigano le altre zone. È facoltativo, zona per zona: con una passata sola non cambia niente.

### 🔌 Pompa o valvola principale, se ce l'hai
Se l'acqua arriva da una pompa (pozzo, cisterna, autoclave) o passa da una valvola generale, l'integrazione la accende e la spegne insieme alle zone, nell'ordine giusto: prima la valvola, poi la pompa; alla fine prima la pompa, poi la valvola. È una sezione facoltativa del wizard: chi non ha la pompa non vede cambiare niente.

### 🛡️ Pensato per non allagare niente
- **Blocco pioggia** collegato al meteo o, meglio, a un **tuo sensore pioggia**, più **pioggia prevista**, **gelo** e **vento forte**.
- **Chiusura di sicurezza** per le valvole aperte a mano.
- **Chiusura automatica** delle valvole rimaste aperte se Home Assistant si riavvia a metà ciclo.
- **Tre tentativi** di chiusura per ogni valvola, con avviso se non si chiude.
- Con una **pompa**, mai pompa accesa con tutte le valvole chiuse: si accende dopo la valvola e si spegne prima.
- Se l'AI non risponde scegli tu se irrigare con la formula, spegnere l'AI o saltare il ciclo. In ogni caso ricevi una notifica.

### 🎛️ Quattro card pronte all'uso
Si registrano da sole all'installazione e non richiedono mushroom, button-card o apexcharts.

- **`custom:irrigazione-ai-card`, i comandi:**
  - il riquadro *Irrigazione Generale*, con lo stato (attiva, inattiva con la prossima irrigazione, saltata per pioggia, pioggia prevista, gelo, vento o dall'AI);
  - i pulsanti gialli *AI* e *Pioggia*;
  - una scheda per zona, con umidità (🔴 secco, 🟢 ottimale, 💧 umido), minuti previsti e AI, litri, ora di fine e batteria della valvola. Si illumina di blu con l'irrigatore che oscilla mentre irriga, e di rosso se il terriccio è secco;
  - la riga del timer manuale: il primo pulsante lascia decidere formula o AI, 15/30/60 fissano i minuti di ogni zona ([dettagli](Programmazione#6-bis-il-timer-manuale-i-pulsanti-15-30-60));
  - la **programmazione di ogni zona**: Off, 1 sì 1 no, Giorni, 7/7 e i giorni della settimana da toccare (oggi ha un puntino sotto il nome), con la prossima irrigazione, più l'interruttore dell'**autoapprendimento** con il fattore appreso;
  - le durate previste o quelle dell'AI, la decisione dell'AI con il pulsante *Analizza* e il tempo rimanente.
- **`custom:irrigazione-ai-log-card`, il registro delle irrigazioni:** compatto, una riga per evento (cicli, aperture manuali, cicli saltati con il motivo) con giorno, ora e litri, più la prossima irrigazione prevista. Tocca una riga per vedere minuti e litri di ogni zona; "Mostra tutti" espande la lista.
- **`custom:irrigazione-ai-moisture-card`, umidità del terriccio di sensori a scelta:** lo stesso grafico con le fasce rosso, verde e blu, per piante che non sono zone dell'impianto (vasi annaffiati a mano, aromatiche…).
- **`custom:irrigazione-ai-charts-card`, i grafici:** litri di oggi, del mese e totali; consumo d'acqua degli ultimi 7 giorni a colonne; meteo esterno delle ultime 24 ore; umidità del terriccio di ogni zona negli ultimi 5 giorni, con le fasce rosso, verde e blu.

## 🔄 Come nasce un ciclo

```mermaid
flowchart LR
    A[Alba, tramonto o orario fisso<br/>giorno previsto] --> B{Piove, pioggia prevista,<br/>gelo o vento forte?}
    M[Avvia ora / servizio] --> B
    B -- sì --> X[Saltato<br/>registrato nel calendario]
    B -- no --> C{Timer manuale<br/>o durata data?}
    C -- sì --> F[Minuti fissi]
    C -- no --> D{Analisi AI<br/>accesa?}
    D -- sì --> E[L'AI decide<br/>litri per zona] --> G[litri ÷ portata = minuti]
    D -- no --> H[Formula Jinja<br/>per zona]
    E -. non risponde .-> H
    E -- non irrigare --> X
    G --> L[× fattore appreso<br/>zone con autoapprendimento]
    H --> L
    F --> R[Valvole aperte<br/>Live Activity]
    L --> R
    R --> Z[Riepilogo litri<br/>calendario + consumi]
    R -. 3 ore dopo .-> K[Picco di umidità<br/>aggiorna il fattore]
```
