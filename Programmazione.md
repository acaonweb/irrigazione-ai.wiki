# Programmazione

## 3. Quando irrigare: orario e giorni

**L'orario** vale per tutto l'impianto e si sceglie in *Programmazione*:
- **tramonto** o **alba**, più uno scostamento in minuti. Positivo = dopo, negativo = prima: `-30` con l'alba vuol dire mezz'ora prima che sorga il sole;
- **orario fisso**, per esempio 21:00. Lo scostamento in questo caso non conta.

Irrigare la sera o all'alba riduce l'evaporazione: è la scelta migliore d'estate.

**Seconda partenza (facoltativa).** In *Programmazione* c'è la sezione **Seconda partenza (facoltativa)**, chiusa finché è spenta. Aprendola scegli una seconda partenza nello stesso giorno: all'alba, al tramonto (con il suo scostamento) o a un orario fisso. La combinazione tipica d'estate è tramonto + alba.

- **Ogni partenza è un ciclo completo** per le zone in programma quel giorno. Formula e AI ricalcolano tutto con i dati del momento: se al mattino il terriccio è ancora umido per l'irrigazione della sera, la dose viene più bassa da sola. L'AI riceve anche quanta acqua ha già avuto ogni zona nelle ultime 24 ore. Solo una formula fissa come `{{ 20 }}` dà davvero il doppio dell'acqua.
- **Solo se fa caldo: sopra.** Facoltativo: la seconda partenza si fa solo se la temperatura massima prevista nelle prossime 12 ore (o quella attuale) arriva alla soglia, per esempio 28 °C. Così in primavera irriga una volta al giorno e in piena estate due, senza toccare niente. Senza dati di temperatura si fa sempre. Una seconda partenza saltata per il fresco non finisce nel calendario e non manda notifiche.
- Valgono gli stessi blocchi meteo della partenza principale. Se all'orario della seconda è ancora in corso il ciclo della prima, la seconda non parte.
- La *Prossima irrigazione* mostra la più vicina delle due.

**I giorni** si scelgono per ogni zona, nel form della zona o dalla card (sezione 📅 Programmazione):

| Scelta | Cosa succede | Esempio |
| --- | --- | --- |
| Spenta | La zona non irriga mai, neanche con *Avvia ora* | D'inverno, o una zona temporaneamente vuota |
| Un giorno sì e uno no | Irriga il giorno in cui lo scegli, poi a giorni alterni, senza guardare la settimana | Scelto martedì: mar, gio, sab, lun, mer… |
| Giorni scelti | Irriga nei giorni della settimana che indichi | Lun, mer, sab e dom |
| Tutti i giorni | Ogni giorno | Piena estate, vasi piccoli |

Nel form, il campo *Giorni* conta **solo** con "Giorni scelti" e viene ignorato con le altre scelte. Dalla card basta toccare i giorni: la riga si accende in blu e la modifica vale subito.

All'orario partono solo le zone in programma quel giorno. *Avvia ora* (o l'interruttore *Irrigazione*) avvia invece tutte le zone che non sono spente.

## 3 ter. Formato di orari e date

Nelle opzioni (*Programmazione*) scegli:
- **Formato orario**: automatico, 24 ore (15:30) o 12 ore (3:30 PM). Vale per le card e per la Live Activity;
- **Formato data**: automatico, giorno/mese (24/11), mese/giorno (11/24) o anno-mese-giorno. Vale per le card.

*Automatico* nelle card segue il formato scelto nel **profilo** di ogni utente di Home Assistant (*Profilo → Generale → Formato orario / Formato data*): in casa ognuno può vedere il suo. Nella Live Activity, che viene generata da Home Assistant e non dal telefono, *automatico* vuol dire 12 ore se il paese impostato in Home Assistant sono gli Stati Uniti, altrimenti 24 ore.

Una singola card può anche forzare il suo formato con `time_format: "12"` / `"24"` e `date_format: dmy` / `mdy` / `ymd`.

## 6 bis. Il timer manuale (i pulsanti 15, 30, 60)

Nella card, sotto le zone, c'è una riga di quattro pulsanti. Scelgono **quanti minuti dura ogni zona** nei prossimi cicli:

| Pulsante | Cosa succede |
| --- | --- |
| ⏱ con la spunta (il primo) | Timer spento: i minuti li decidono la formula o l'AI, zona per zona. È la scelta normale |
| 15, 30, 60 | Ogni zona irriga esattamente 15, 30 o 60 minuti, al posto di formula e AI |

Quello acceso è evidenziato in blu. Alcune cose da sapere:
- **Non fa partire l'irrigazione.** Cambia solo la durata dei cicli successivi: quelli programmati e quelli avviati con *Avvia ora* o con il riquadro principale.
- **Resta attivo finché non lo cambi**, anche dopo un riavvio. Quando hai finito, ricordati di tornare sul primo pulsante, altrimenti tutti i cicli successivi useranno quei minuti fissi.
- Con il timer acceso **l'AI non viene consultata** e l'**autoapprendimento non impara** da quei cicli, perché la dose non l'hanno decisa loro.
- I blocchi meteo valgono lo stesso.

Serve per esempio dopo un trapianto, quando vuoi dare per qualche giorno una dose precisa, o per provare l'impianto. Corrisponde al selettore *Timer manuale*, che puoi usare anche nelle tue automazioni.
