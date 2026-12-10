# Problemi e domande frequenti

## 11. Problemi comuni

| Problema | Soluzione |
| --- | --- |
| Non vedo le card nuove, o vedo quelle vecchie | Ricarica la pagina svuotando la cache (Ctrl+Shift+R nel browser; nell'app chiudila del tutto e riaprila) |
| "La API key è stata rifiutata" | Hai copiato la chiave segreta e non il suo ID? È ancora attiva? Il progetto può usare il modello scelto? Il messaggio d'errore del servizio è riportato tra parentesi |
| Le *Durate AI* sono vuote | L'AI non ha ancora analizzato nulla: premi *Analizza ora* |
| Il blocco pioggia non scatta mai | Serve un sensore pioggia o un'entità meteo, e al momento dell'avvio devono indicare pioggia (sensore acceso o > 0; meteo `rainy`, `pouring`…). Il motivo di ogni blocco è nel calendario |
| Il blocco pioggia scatta anche quando non piove | Il meteo è una previsione per la zona: aggiungi un tuo sensore pioggia, che ha la precedenza. Se il motivo è "pioggia prevista", abbassa *Pioggia prevista entro* o mettila a 0 |
| Saltata per pioggia, gelo o vento ma voglio irrigare | Avvia con `force: true` da *Strumenti → Azioni*, oppure tocca il riquadro della zona per aprirla subito: vedi [Irrigare lo stesso](Meteo-e-pioggia#irrigare-lo-stesso-nonostante-un-blocco) |
| L'autoapprendimento non cambia il fattore | Servono un sensore di umidità, un ciclo con formula o AI (non un timer fisso) e 3 ore senza pioggia dopo l'irrigazione. La card mostra cosa sta facendo |
| "Poca o niente acqua" ma l'acqua passa | Probabilmente il sensore misura un'altra linea, o ha l'unità sbagliata: confronta il suo valore con l'acqua usata davvero. Con un contatore, controlla che si aggiorni durante l'irrigazione |
| Il form rifiuta il sensore di portata | Non ha un'unità da acqua: deve essere una portata (L/min, m³/h, gal/min…) o un volume (L, m³, gal…) |
| I litri restano a 0 | Controlla la portata della zona: con 0 L/min i litri sono sempre 0 |
| "Impossibile configurare" dopo un aggiornamento | *Impostazioni → Sistema → Registri*, cerca `irrigazione_ai` e apri una [issue](https://github.com/acaonweb/irrigazione-ai/issues) con il messaggio |
| Una valvola non si chiude | L'integrazione riprova tre volte e ti avvisa: controlla la batteria e la copertura radio della valvola |
| Ho cambiato le opzioni durante un ciclo e non succede niente | È voluto: le modifiche si applicano alla fine del ciclo, per non interrompere l'irrigazione |
| La Live Activity non compare o non si aggiorna | Manca uno dei requisiti: vedi il punto 5 |

## ❓ Domande frequenti

**Posso usarla senza sensori?** Sì. Meteo e sensori sono tutti facoltativi. Con la formula `{{ 20 }}` hai un timer fisso con programmazione, sicurezza e registro.

**Aggiorno dalla 0.9: cosa succede ai giorni?** Ogni zona eredita la frequenza che avevi (per esempio "una volta a settimana, lunedì" diventa "giorni scelti: lunedì"), quindi l'impianto continua a irrigare negli stessi giorni. Il vecchio selettore *Frequenza* sparisce.

**Aggiorno alla 0.16: cambia qualcosa da solo?** Due cose: i controlli di pioggia prevista (2 ore), gelo (3 °C) e vento forte (30 km/h) partono con le soglie di default, quindi in una sera di gelo o di vento il ciclo si salta e arriva una notifica. Le cambi o le spegni nelle opzioni. L'autoapprendimento invece parte spento in tutte le zone.

**In che lingua sono i testi?** Form, entità e card seguono la lingua del tuo profilo. Notifiche, Live Activity, eventi del calendario e motivazioni dell'AI seguono la lingua di sistema (Impostazioni → Sistema → Generale): oggi italiano e inglese, le altre lingue usano l'inglese.

**Quanto costa l'AI?** Una richiesta per ciclo, più quelle che lanci con *Analizza ora*. Con modelli piccoli (per esempio `gpt-4.1-mini` o `gemini-2.5-flash`) ogni richiesta costa una frazione di centesimo: con 2–3 cicli a settimana, 5 € di credito durano ben più di un anno. Con Ollama in locale, o con AI Task su un modello locale, è gratis.

**La Live Activity funziona su Android?** Sì, come Live Update da Android 16. Sulle versioni precedenti arriva come notifica normale, che si aggiorna al suo posto.

**La Live Activity non compare o resta ferma: perché?** Quasi sempre manca uno dei requisiti: app Companion non collegata o con le notifiche disattivate, Live Activity disattivate nelle impostazioni iOS dell'app, oppure accesso remoto assente o non inserito nell'app. Prova con il Wi-Fi spento: se l'app non apre Home Assistant, sistema prima l'accesso remoto (vedi [guida, punto 5](Live-Activity#5-live-activity-requisiti-e-impostazione)).

**Posso avere più impianti?** Sì: aggiungi l'integrazione più volte, una per impianto (per esempio terrazzo e giardino). Un solo impianto basta per zone con esposizione, piante o formule diverse; ne serve un secondo solo per un orario di partenza diverso, un altro meteo o sensore pioggia, un'altra configurazione AI o un luogo separato.
