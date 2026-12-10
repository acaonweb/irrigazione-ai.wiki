# Pompa o valvola principale

## 8 quater. Pompa o valvola principale

Solo se l'acqua delle zone arriva da una **pompa** (pozzo, cisterna, autoclave) o passa da una **valvola generale** da aprire prima delle altre. Se non ce l'hai, salta questo punto: senza pompa non cambia niente.

La imposti in *Impostazioni → Dispositivi e servizi → Irrigazione AI → Configura*, nella sezione **Pompa o valvola principale (facoltativa)** in fondo al passo *Programmazione*: è chiusa finché non la apri. Ti chiede l'entità (`switch.…` o `valve.…`, non una delle valvole delle zone) e un **ritardo** in secondi (5 di default).

Cosa fa:

- **Segue le zone.** La pompa è accesa ogni volta che almeno una zona è aperta, qualunque sia il motivo: ciclo programmato, avvio dalla card, tocco su una zona, valvola aperta a mano o da un'altra automazione. Quando l'ultima zona si chiude, la pompa si spegne.
- **Ordine sicuro.** All'avvio si apre prima la valvola della zona e, dopo il ritardo, si accende la pompa. Alla fine si spegne prima la pompa e, dopo il ritardo, si chiude l'ultima valvola. Così la pompa non spinge mai contro valvole tutte chiuse, che per molte pompe è dannoso. Con una semplice valvola generale questo ordine non fa differenza.
- **Zone in sequenza.** La zona successiva si apre un attimo prima che la precedente si chiuda, così la pompa resta accesa per tutto il ciclo invece di fermarsi e ripartire a ogni zona.
- **Stop, errori e riavvii.** Fermando il ciclo o in caso di errore si spegne prima la pompa e poi si chiudono le valvole. Con *Chiudi le valvole all'avvio* attivo, una pompa rimasta accesa senza zone aperte dopo un riavvio si spegne. Per spegnerla si fanno gli stessi tre tentativi delle valvole, con avviso se non si spegne.

Se accendi la pompa tu, a mano, con le zone chiuse, l'integrazione non la tocca: la spegne solo quando si chiude l'ultima zona.
