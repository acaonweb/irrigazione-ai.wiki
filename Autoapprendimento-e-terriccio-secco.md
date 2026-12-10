# Autoapprendimento e allarme terriccio secco

## 8 bis. Autoapprendimento: ogni zona trova la sua dose

La formula (o l'AI) dà una dose di partenza ragionevole, ma ogni vaso si comporta a modo suo: terriccio, drenaggio, sole, quanto sono grandi le radici. L'autoapprendimento corregge la dose sui risultati veri.

**Come si accende.** Nel form della zona (*Riconfigura*) spunta **Autoapprendimento**, oppure usa l'interruttore nel riquadro *Programmazione* della zona, sulla card. È spento di default e si sceglie **zona per zona**. La zona deve avere un sensore di umidità del terriccio; senza, l'interruttore non ha effetto.

**Cosa fa dopo ogni irrigazione.**
1. Annota l'umidità prima di aprire la valvola.
2. Dopo la chiusura segue il sensore per **3 ore** e tiene il valore più alto (il picco: l'acqua ci mette un po' a scendere).
3. Confronta il picco con l'**obiettivo** (60% di default, *Obiettivo dell'autoapprendimento* nelle opzioni):
   - entro ±5 punti: va bene, non cambia nulla;
   - sotto: la volta dopo più acqua, fino al 15% in più;
   - sopra: la volta dopo meno acqua, fino al 15% in meno.
4. Il nuovo fattore moltiplica i minuti della formula o dell'AI dei cicli successivi. Resta tra ×0,5 e ×2, e i minuti restano sempre tra minimo e massimo della zona.

**Quando un ciclo non conta:** se piove durante le 3 ore, se il sensore non manda valori, se il ciclo è stato fermato prima della fine della zona, oppure se era un ciclo a durata fissa (timer manuale o `duration`), perché lì il fattore non si applica.

**Dove si vede.** Sulla card, sotto l'interruttore: fattore, numero di cicli appresi e ultimo picco confrontato con l'obiettivo (per esempio `×1,12 · 6 cicli · 52% → 60%`). Il sensore *Fattore appreso* di ogni zona ne conserva lo storico. Per ricominciare da capo usa l'azione `irrigazione_ai.reset_learning` sull'interruttore *Autoapprendimento* della zona. Spegnere l'autoapprendimento conserva il fattore ma smette di applicarlo.

**Che obiettivo scegliere.** Il 60% va bene per la maggior parte delle piante in vaso con un sensore capacitivo. Abbassalo (50–55%) per piante mediterranee e grasse, alzalo (65–70%) per ortaggi e piante assetate. Se vuoi obiettivi diversi per zona, usa due impianti.

## 8. Allarme terriccio secco

Nel passo *Programmazione* imposta la **soglia** (25% di default; 0 = spento). Se una zona con sensore resta sotto la soglia per 5 minuti ricevi **una notifica** sulle *Altre notifiche* (punto 4) e si accende il sensore binario *Terriccio secco* della zona. Non ricevi altre notifiche finché l'umidità non risale almeno 3 punti sopra la soglia: un valore che oscilla intorno al 25% non ti tempesta di messaggi.
