# Zone

## 2. I dati di una zona, spiegati

**Portata (L/min).** Quanta acqua esce dalla zona in un minuto. Serve a trasformare minuti in litri e viceversa. Due modi per ricavarla:
- *dai gocciolatori*: numero di gocciolatori × litri/ora di ciascuno ÷ 60. Per esempio 22 gocciolatori da 2 L/h danno 22 × 2 ÷ 60 = **0,73 L/min**;
- *misurandola*: metti un gocciolatore (o l'uscita della linea) in un contenitore graduato per 5 minuti, dividi i litri per 5 e, se hai misurato un solo gocciolatore, moltiplica per il numero di gocciolatori.

**Durata minima e massima.** Qualunque calcolo (formula o AI) viene tenuto dentro questi limiti. La minima evita irrigazioni inutili da 1 minuto, la massima ti protegge da un valore sbagliato. Fa eccezione l'AI quando decide 0 litri per una zona: in quel caso la zona resta chiusa.

**Coefficiente.** Un moltiplicatore della formula predefinita: 1 = invariata, 1,2 = 20% di acqua in più, 0,8 = 20% in meno. Comodo per una zona che si asciuga prima delle altre.

**Volume del terriccio (L).** Quanta terra c'è da bagnare. L'AI lo usa per dosare i litri: più terra, più acqua per arrivare alla stessa umidità. Per stimarlo:
- fioriera rettangolare: lunghezza × larghezza × altezza della terra, in cm, ÷ 1000. Per esempio 100 × 20 × 18 cm = **36 L**;
- vaso tondo: 3,14 × raggio × raggio × altezza, in cm, ÷ 1000;
- più vasi sulla stessa linea: somma i volumi.

**Esposizione.** Da che parte prende il sole la zona (nord, sud, est, ovest). Sud e ovest asciugano di più, nord di meno. La usa l'AI; nella formula è disponibile come variabile `exposure`.

**Piante.** Scrivi con parole tue cosa cresce nella zona, il più precise possibile: "rosmarino, lavanda e timo in fioriera", "pomodori e basilico", "limone in vaso da 50 cm", "gerani appena trapiantati". L'AI conosce il fabbisogno d'acqua delle piante comuni e dosa di conseguenza: le mediterranee ne vogliono poca, ortaggi, fiori e piante giovani di più. Puoi usarle anche nella formula con la variabile `plants`.

**Formula della zona.** Facoltativa: se la scrivi, vale solo per questa zona e sostituisce quella dell'impianto (vedi il punto 6).

**Più passate (facoltativo).** In fondo al form della zona c'è la sezione **Più passate (facoltativo)**, chiusa finché la zona fa una passata sola. Serve quando l'acqua scorre via invece di penetrare: terriccio argilloso o compatto, pendii, vasi piccoli che drenano subito dal fondo.
- **Passate:** in quante parti dividere la dose (da 1 a 6). Con 1 la zona irriga tutta in una volta, come sempre.
- **Pausa fra le passate:** minuti a valvola chiusa fra una passata e l'altra (15 di default), il tempo che serve all'acqua per scendere.

La dose totale non cambia: 24 minuti in 3 passate sono 3 aperture da 8 minuti. Con la dose a litri, ogni passata eroga la sua parte di litri. In parallelo ogni zona fa le sue passate con le sue pause. In sequenza si fa prima la prima passata di tutte le zone, poi la seconda e così via: la pausa di una zona serve a irrigare le altre, e si aspetta solo se le altre finiscono prima che la pausa sia passata. Durante la pausa la card mostra *⏸ pausa · passata 1/3* e la fine prevista, che conta anche le pause. L'autoapprendimento osserva l'umidità dopo l'ultima passata.
