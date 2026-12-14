# Analisi AI

## 7. Configurare l'AI

1. **Scegli il servizio** nel passo *Analisi AI*:
   - **AI Task**: usa un'integrazione AI già configurata in Home Assistant (OpenAI, Google Gemini, Anthropic, Ollama…). È la scelta più semplice se ne hai già una;
   - **OpenAI, Anthropic, Gemini**: serve una **API key** del servizio. Il wizard mostra il link alla pagina dove crearla. Attenzione a copiare la **chiave segreta** (per OpenAI inizia con `sk-`, per Anthropic con `sk-ant-`, per Gemini con `AIza`) e non l'identificativo della chiave. Su OpenAI e Anthropic l'account deve avere un po' di credito prepagato (bastano pochi euro, vedi la FAQ sui costi);
   - **Ollama**: un modello che gira gratis su un computer della tua rete. Indica l'indirizzo (per esempio `http://192.168.1.20:11434`).
2. **Scegli il modello dalla tendina.** Con la chiave (o l'indirizzo di Ollama) l'integrazione scarica, gratis, l'elenco dei modelli che puoi usare: solo quelli che scrivono testo, in cima quello consigliato e poi i più recenti. Per Ollama vedi i modelli che hai scaricato. Se un modello non è nell'elenco (per esempio uno appena uscito) puoi scriverne il nome; se l'elenco non si riesce a scaricare, il campo diventa una casella di testo. Con AI Task non c'è niente da scegliere: il modello è quello dell'entità AI Task.
3. Prima di salvare viene inviata **una richiesta di prova**: se qualcosa non va, l'errore del servizio compare nel form. Una chiave sbagliata viene scoperta già scaricando l'elenco.
4. Scegli **cosa fare se l'AI non risponde**: irrigare con la formula (consigliato), irrigare con la formula e spegnere l'AI, oppure saltare il ciclo.
5. **Note per l'AI** (facoltative): tutto quello che non sta nei campi, per esempio "terrazzo molto ventoso", "vasi in terracotta che asciugano in fretta".
6. Accendi l'interruttore **Analisi AI** (o il pulsante giallo *AI* della card) e premi **Analizza ora**: vedi cosa deciderebbe adesso, zona per zona, senza aprire le valvole.

L'AI viene interpellata **all'inizio di ogni ciclo**, programmato o avviato a mano, dopo il controllo della pioggia. Non viene interpellata se il timer manuale è attivo o se avvii con una durata fissa.

## 🤖 L'AI nel dettaglio

**Cosa riceve:**
- data e ora;
- posizione approssimata (un solo decimale);
- meteo attuale, vento compreso;
- se piove adesso, e ore e percentuale di pioggia nelle ultime 12 ore (dal sensore pioggia se c'è, altrimenti dal meteo);
- previsioni orarie delle prossime 12 ore;
- per ogni zona: piante, umidità del terriccio, volume, esposizione, portata, limiti, minuti della formula e acqua già data nelle ultime 24 ore;
- le tue note.

**Le regole che segue:**
- stima l'evapotraspirazione del substrato;
- sottrae la pioggia caduta e quella prevista;
- dimensiona i litri sul **volume del terriccio** di ogni zona: più substrato, più acqua per arrivare alla stessa umidità;
- non irriga se ha piovuto per più di metà delle ore recenti o se è attesa pioggia significativa;
- dà 0 litri sopra il 70% di umidità del terriccio;
- dà un minimo di mantenimento tra 50% e 65%, anche con volumi grandi (oltre 1000 L);
- se ha piovuto meno di metà delle ore, riduce i litri in proporzione;
- dosa l'acqua sulle **piante**: poca per quelle resistenti alla siccità (succulente, cactus, rosmarino, lavanda, olivo, aromatiche mediterranee), di più per ortaggi, piante da fiore o a foglia larga, agrumi in vaso e piante giovani, tenendo conto della stagione;
- con l'esposizione a sud aumenta l'acqua, a nord la riduce.

**Il prompt è modificabile.** Nelle opzioni AI c'è l'editor (template Jinja), già compilato con il prompt predefinito. Variabili:

| Variabile | Contenuto |
| --- | --- |
| `data_json` | Tutti i dati qui sopra in JSON (se il tuo prompt non usa i dati, vengono aggiunti in fondo da soli) |
| `data` | Gli stessi dati come oggetto, per esempio `data.weather_now.temperature_c` |
| `zones`, `weather_now`, `rain_last_hours`, `forecast_next_hours` | Le singole parti dei dati |
| `notes` | Le tue note per l'AI |
| `language` | La lingua in cui l'AI deve rispondere |

In fondo l'integrazione aggiunge sempre le istruzioni sul formato della risposta (chiavi JSON e lingua dei motivi), perché è da lì che ricava i litri. Un prompt che non funziona viene rifiutato prima di salvare. Svuotando il campo torni al prompt predefinito, che riceve i miglioramenti delle nuove versioni.

```jinja
Sei un agronomo esperto di piante in vaso su un terrazzo ventoso.
{% for z in zones %}- {{ z.name }}: {{ z.soil_moisture_percent }}% di umidità, {{ z.soil_volume_liters }} L
{% endfor %}
Oggi ci sono {{ weather_now.temperature_c }} °C. Dati completi: {{ data_json }}
```

**Cosa restituisce:** se irrigare, un motivo breve (nella lingua di Home Assistant) e, per ogni zona, i litri e un breve riassunto tecnico ("ha piovuto a sufficienza" quando i litri sono 0 per la pioggia). I litri diventano minuti con la portata della zona, arrotondati per eccesso e limitati tra minimo e massimo. Con l'autoapprendimento acceso, quei minuti vengono poi moltiplicati per il fattore appreso della zona. Una zona con 0 litri resta chiusa.

**Se qualcosa va storto:**
- *irriga con la formula* (predefinito);
- *irriga con la formula e spegni l'analisi AI*;
- *salta il ciclo*.

In ogni caso arriva una notifica. Con il timer manuale, o con una durata passata a `irrigazione_ai.start`, l'AI non viene interpellata.
