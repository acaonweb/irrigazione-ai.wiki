# Il wizard, campo per campo

## 🧭 Il wizard, passo per passo

| Passo | Cosa chiede |
| --- | --- |
| 1. Impianto | Nome; entità meteo, sensori di temperatura e umidità esterna, sensore pioggia, sensore vento: tutti facoltativi (senza meteo né sensore pioggia il blocco pioggia resta inattivo) |
| 2. Zone | Una o più zone: valvola, sensore del terriccio, portata, durata minima e massima, coefficiente, volume, esposizione, piante, quando irrigarla (spenta, un giorno sì e uno no, giorni scelti, tutti i giorni), autoapprendimento, sensore di portata e dose a litri facoltativi, formula propria facoltativa; in una sezione facoltativa, chiusa, più passate con la pausa fra l'una e l'altra |
| 3. Programmazione | Formato di orari e date; partenza riferita al tramonto, all'alba (con scostamento in minuti, anche negativo) o a un orario fisso; in una sezione facoltativa, chiusa, una seconda partenza con la soglia "solo se fa caldo"; zone in parallelo o in sequenza, chiusura di sicurezza, chiusura al riavvio, dispositivi per la Live Activity, pagina da aprire, altre notifiche (per esempio Pushover), soglia dell'allarme terriccio secco, soglie di pioggia prevista, gelo e vento, obiettivo dell'autoapprendimento; in una sezione facoltativa, chiusa, pompa o valvola principale con il suo ritardo |
| 4. Formula | Editor Jinja con anteprima dei minuti per zona |
| 5. Analisi AI | Nessuna, AI Task, OpenAI, Anthropic, Gemini od Ollama; API key o indirizzo, poi il modello da una tendina con quelli che puoi usare; comportamento se l'AI non risponde; note per l'AI (piante, vasi, clima); editor del prompt |

Tutto si può cambiare dopo da **Configura** (opzioni) e da **Aggiungi zona / Riconfigura** sulle singole zone.

## Tutti i campi

### Passo 1. Nuovo impianto di irrigazione

Dai un nome all'impianto e scegli il meteo e i sensori esterni. Le zone le aggiungi al passo successivo.

| Campo | Cos'è |
| --- | --- |
| **Nome** | — |
| **Entità meteo** | Facoltativa: usata dalla formula, dal blocco pioggia e dall'analisi AI. Senza meteo e senza sensore pioggia, il blocco pioggia resta inattivo |
| **Sensore temperatura esterna** | Facoltativo: altrimenti si usa la temperatura dell'entità meteo |
| **Sensore umidità esterna** | Facoltativo: altrimenti si usa l'umidità dell'entità meteo |
| **Sensore pioggia** | Facoltativo: un tuo dispositivo che sa se sta piovendo (sensore binario acceso = pioggia, oppure un sensore di intensità o quantità di pioggia > 0). Se c'è decide lui al posto del meteo; se smette di rispondere si usa il meteo |
| **Sensore vento** | Facoltativo: velocità del vento da una tua stazione meteo. Senza, si usa il vento dell'entità meteo, se lo fornisce |

### Passo 2. Zona

Configura una zona: una valvola con i suoi gocciolatori.

| Campo | Cos'è |
| --- | --- |
| **Nome della zona** | Per esempio Secondo piano, Sottotetto, Orto |
| **Valvola** | Entità switch o valve che apre l'acqua per questa zona |
| **Sensore umidità del terriccio** | Facoltativo: senza, la formula considera il 50% |
| **Portata** | Litri al minuto erogati dai gocciolatori di questa zona |
| **Durata minima** | Il tempo calcolato non scende mai sotto questo valore |
| **Durata massima** | Il tempo calcolato non supera mai questo valore |
| **Coefficiente** | 1 = formula così com'è; 1,2 = 20% di acqua in più; 0,8 = 20% in meno |
| **Volume del terriccio** | Litri di substrato in questa zona (usato dall'analisi AI) |
| **Esposizione** | Orientamento principale della zona (usato dall'analisi AI) |
| **Piante** | Cosa cresce in questa zona, con parole tue: per esempio rosmarino e lavanda, pomodori, limone in vaso. L'AI lo usa per dosare l'acqua |
| **Quando irrigare** | Un giorno sì e uno no parte dal giorno in cui lo scegli. Si cambia poi anche dalla card |
| **Giorni (solo con 'Giorni scelti')** | Ignorati con le altre scelte |
| **Autoapprendimento** | Dopo ogni irrigazione la zona guarda fin dove sale l'umidità del terriccio e corregge da sola la dose successiva. Serve un sensore di umidità. Si accende e si spegne anche dalla card |
| **Sensore di portata** | Facoltativo: un sensore dell'acqua sulla linea di questa zona, di portata (L/min, L/h, m³/h, gal/min...) oppure un contatore che sale sempre (L, m³, gal...). Con il sensore i litri sono misurati invece che stimati, la portata si tara da sola e arrivano avvisi per perdite, acqua assente o eccessiva |
| **Dose a litri** | Serve un sensore di portata: la valvola si chiude quando sono passati i litri decisi dalla formula o dall'AI, non dopo un numero di minuti. La durata massima resta come limite di sicurezza; se il sensore smette di rispondere, la zona finisce a tempo |
| **Formula della zona** | Facoltativa: sostituisce la formula dell'impianto solo per questa zona. Lascia vuoto per usare quella dell'impianto |

*Esposizione* — Scelte: Nord, Sud, Est, Ovest

*Quando irrigare* — Scelte: Spenta, Un giorno sì e uno no, Giorni scelti, Tutti i giorni

*Giorni (solo con 'Giorni scelti')* — Scelte: Lunedì, Martedì, Mercoledì, Giovedì, Venerdì, Sabato, Domenica

**Sezione facoltativa: Più passate (facoltativo).** Per terriccio argilloso, pendii o vasi che drenano in fretta: la dose si divide in più passate con una pausa in mezzo, così l'acqua penetra invece di scorrere via. Con 1 passata la zona irriga tutta in una volta, come sempre

| Campo | Cos'è |
| --- | --- |
| **Passate** | In quante parti dividere la dose (1 = tutta insieme) |
| **Pausa fra le passate** | Minuti a valvola chiusa fra una passata e l'altra. In sequenza, durante la pausa irrigano le altre zone |

### Passo 3. Programmazione

Quando e come irrigare. Puoi cambiare tutto anche dopo, dalle opzioni dell'integrazione.

| Campo | Cos'è |
| --- | --- |
| **Orario di partenza riferito a** | Tramonto, alba oppure un orario fisso scelto da te |
| **Orario fisso** | Usato solo con 'Orario fisso' |
| **Scostamento in minuti** | Solo per alba e tramonto: minuti dopo l'evento; negativo = prima (per esempio -30 = mezz'ora prima dell'alba) |
| **Zone** | In parallelo si aprono tutte insieme; in sequenza una dopo l'altra (utile se la pressione dell'acqua è bassa) |
| **Chiusura di sicurezza** | Una valvola aperta a mano si chiude da sola dopo questi minuti (0 = mai) |
| **Chiudi le valvole all'avvio** | Se Home Assistant si riavvia con una valvola aperta e nessun ciclo in corso, la chiude |
| **Dispositivi per la Live Activity** | Telefoni e tablet con l'app Home Assistant: durante l'irrigazione mostrano una Live Activity (iPhone, Dynamic Island) o un Live Update (Android 16+) con ogni zona e la sua ora di fine |
| **Pagina da aprire al tocco** | Facoltativa: dashboard aperta toccando la Live Activity, per esempio /lovelace/irrigazione |
| **Altre notifiche** | Dove mandare i messaggi semplici (avvio, fine, cicli saltati, terriccio secco, errori): un'azione di notifica come notify.pushover o notify.mobile_app_mio_telefono, oppure un'entità di notifica come quelle create da Telegram, ntfy o email. Il servizio deve essere già configurato in Home Assistant |
| **Formato orario** | Per le card e la Live Activity. Automatico = il formato del profilo di ogni utente (Live Activity: 12 ore negli Stati Uniti, 24 altrove) |
| **Formato data** | Per le card. Automatico = il formato del profilo di ogni utente |
| **Allarme terriccio secco** | Se l'umidità del terriccio di una zona resta sotto questo valore per 5 minuti arriva una notifica (0 = spento) |
| **Pioggia prevista entro** | Con il blocco pioggia attivo, il ciclo si salta se le previsioni orarie danno pioggia entro queste ore (0 = solo pioggia in corso). Si salta il controllo se il meteo non ha previsioni orarie |
| **Gelo: non irrigare sotto** | Temperatura attuale o delle prossime 3 ore di previsione. Lascia vuoto per spegnere il controllo |
| **Vento forte: non irrigare sopra** | Vento dal sensore vento o dall'entità meteo (0 = spento). Si salta il controllo se manca il dato del vento |
| **Obiettivo dell'autoapprendimento** | Umidità del terriccio che una zona con autoapprendimento dovrebbe raggiungere dopo l'irrigazione |

*Orario di partenza riferito a* — Scelte: Tramonto, Alba, Orario fisso

*Zone* — Scelte: In parallelo, In sequenza

*Formato orario* — Scelte: Automatico, 24 ore (15:30), 12 ore (3:30 PM)

*Formato data* — Scelte: Automatico, Giorno/mese (24/11), Mese/giorno (11/24), Anno-mese-giorno (2026-11-24)

**Sezione facoltativa: Seconda partenza (facoltativa).** Per i periodi caldi: un secondo ciclo nello stesso giorno, per esempio all'alba se il primo è al tramonto. Ogni partenza è un ciclo completo per le zone in programma quel giorno; formula e AI ricalcolano tutto con i dati del momento

| Campo | Cos'è |
| --- | --- |
| **Seconda partenza** | Spenta, all'alba, al tramonto o a un orario fisso |
| **Orario fisso** | Usato solo con 'Orario fisso' |
| **Scostamento in minuti** | Solo per alba e tramonto: minuti dopo l'evento; negativo = prima |
| **Solo se fa caldo: sopra** | La seconda partenza si fa solo se la temperatura massima prevista nelle prossime 12 ore arriva a questo valore. Lascia vuoto per farla sempre. Senza dati di temperatura si fa sempre |

*Seconda partenza* — Scelte: Spenta, All'alba, Al tramonto, Orario fisso

**Sezione facoltativa: Pompa o valvola principale (facoltativa).** Solo se il tuo impianto ha una pompa (pozzo, cisterna, autoclave) o una valvola generale da aprire prima delle zone. Lascia vuoto se non ce l'hai

| Campo | Cos'è |
| --- | --- |
| **Pompa o valvola principale** | Entità switch o valve. Si accende qualche secondo dopo l'apertura di una zona e si spegne qualche secondo prima della chiusura dell'ultima, così la pompa non spinge mai contro valvole chiuse. Segue ogni apertura: cicli, card e valvole aperte a mano |
| **Ritardo** | Secondi tra valvola della zona e pompa, all'accensione e allo spegnimento |

### Passo 4. Formula della durata

Scrivi un template Jinja che restituisce i minuti di irrigazione. Variabili disponibili: `moisture` umidità del terriccio % (minimo 10, 50 senza sensore), `temperature` °C esterni (20 se manca), `humidity` umidità esterna %, `weather` stato meteo (sunny, rainy...), `raining` (true/false, dal sensore pioggia o dal meteo), `weather_factor` (sereno 1,1, poco nuvoloso 0,8, nuvoloso 0,5, pioggia 0,2), `coefficient`, `flow_rate` L/min, `soil_volume` L, `exposure` (north, south, east, west), `min_duration`, `max_duration`, `plants` (testo). Puoi leggere anche qualsiasi entità con `states('sensor.xxx')`. Il risultato resta sempre tra minimo e massimo della zona.

| Campo | Cos'è |
| --- | --- |
| **Formula** | Quella predefinita è la formula classica: modificala come preferisci |

### Passo 5. Analisi AI

Facoltativa: un modello AI decide se irrigare e quanti litri dare a ogni zona, in base a meteo attuale, pioggia delle ultime 12 ore e previsioni. Puoi usare un'entità AI Task già configurata in Home Assistant oppure una tua API key. L'analisi si accende e spegne poi con l'interruttore 'Analisi AI'.

Dove ottenere la API key: [OpenAI](https://platform.openai.com/api-keys) · [Anthropic Claude](https://platform.claude.com/settings/keys) · [Google Gemini](https://aistudio.google.com/apikey) · [Ollama](https://ollama.com/download) (gratis, in locale) · [AI Task](https://www.home-assistant.io/integrations/ai_task/)

| Campo | Cos'è |
| --- | --- |
| **Servizio AI** | — |

*Servizio AI* — Scelte: Nessuna AI (solo formula), Entità AI Task di Home Assistant, OpenAI (API key), Anthropic Claude (API key), Google Gemini (API key), Ollama (in locale)

### Passo 6. Impostazioni del servizio AI

🔑 Dove ottenere la API key (o come preparare il servizio): [platform.openai.com/api-keys](https://platform.openai.com/api-keys) · [platform.claude.com/settings/keys](https://platform.claude.com/settings/keys) · [aistudio.google.com/apikey](https://aistudio.google.com/apikey) · [ollama.com/download](https://ollama.com/download) · [home-assistant.io/integrations/ai_task/](https://www.home-assistant.io/integrations/ai_task/)

Con la chiave l'integrazione scarica l'elenco dei modelli che puoi usare (è gratuito). Con AI Task, prima di salvare viene inviata una piccola richiesta di prova per verificare i dati.

| Campo | Cos'è |
| --- | --- |
| **Entità AI Task** | Creata da un'integrazione AI (OpenAI, Anthropic, Google, Ollama...) in Home Assistant |
| **API key** | Salvata nella configurazione di Home Assistant |
| **Indirizzo di Ollama** | Per esempio http://192.168.1.10:11434 |
| **Modello** | Scegli dall'elenco o scrivi il nome come lo chiama il servizio |
| **Se l'analisi non riesce** | Cosa fare se l'AI non risponde o risponde male. In ogni caso arriva una notifica |
| **Note per l'AI** | Facoltative: piante, vasi, clima della zona... per esempio 'pomodori in vasi da 40 L, terrazzo ventoso' |
| **Prompt dell'AI** | Template Jinja con le istruzioni per l'AI. Variabili: data_json (tutti i dati), zones, weather_now, rain_last_hours, forecast_next_hours, notes, language. Il formato della risposta viene sempre aggiunto in fondo. Svuotalo per tornare al prompt predefinito |

*Se l'analisi non riesce* — Scelte: Irriga con la formula, Irriga con la formula e spegni l'analisi AI, Salta il ciclo

### Passo 7. Modello AI

Scegli il modello dall'elenco, oppure scrivine il nome se non c'è (per esempio un modello appena uscito). In cima trovi quello consigliato.

Prima di salvare viene inviata una piccola richiesta di prova per verificare i dati.

| Campo | Cos'è |
| --- | --- |
| **Modello** | Scegli dall'elenco o scrivi il nome come lo chiama il servizio |
| **Se l'analisi non riesce** | Cosa fare se l'AI non risponde o risponde male. In ogni caso arriva una notifica |
| **Note per l'AI** | Facoltative: piante, vasi, clima della zona... per esempio 'pomodori in vasi da 40 L, terrazzo ventoso' |
| **Prompt dell'AI** | Template Jinja con le istruzioni per l'AI. Variabili: data_json (tutti i dati), zones, weather_now, rain_last_hours, forecast_next_hours, notes, language. Il formato della risposta viene sempre aggiunto in fondo. Svuotalo per tornare al prompt predefinito |

*Se l'analisi non riesce* — Scelte: Irriga con la formula, Irriga con la formula e spegni l'analisi AI, Salta il ciclo

### Aggiungi zona / Riconfigura

Le zone si aggiungono e si modificano dopo dalla pagina dell'integrazione, con gli stessi campi del passo 2.

### Configura (opzioni)

*Configura* ripropone tutto quello dei passi 1 e 3 (sistema e programmazione), poi la formula e l'AI.
