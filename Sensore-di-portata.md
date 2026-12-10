# Sensore di portata e dose a litri

## 8 ter. Sensore di portata: litri misurati e avvisi sull'acqua

Senza sensore l'integrazione **stima** i litri: minuti di apertura × portata della zona. Funziona bene finché la portata che hai scritto è giusta e la pressione non cambia. Un sensore sulla linea della zona invece li **misura**.

**Quali sensori vanno bene.** Due tipi, riconosciuti da soli dall'unità di misura:

| Tipo | Unità di esempio | Come si calcolano i litri | Dispositivi tipici |
| --- | --- | --- | --- |
| **Portata** (quanta ne passa adesso) | L/min, L/h, m³/h, gal/min, gal/h, ft³/min | Portata × tempo | Flussimetri a turbina letti da ESPHome o da uno Shelly |
| **Contatore** (quanta ne è passata in tutto, sale sempre) | L, m³, gal, ft³ | Differenza fra due letture | Contatori d'acqua smart Zigbee o Wi-Fi |

Dentro l'integrazione tutto viene convertito in litri, qualunque sia l'unità. Il form rifiuta un sensore che non misura acqua (per esempio una temperatura). Un sensore **per zona**, sulla linea di quella zona: un unico contatore sull'ingresso principale conterebbe insieme l'acqua di tutte le zone.

**Come si aggiunge.** *Riconfigura* la zona e scegli il sensore in *Sensore di portata*. L'integrazione si ricarica.

**Cosa cambia.**
- **Litri misurati** nel registro, nei contatori *Acqua* e nella dashboard Energia. Se il sensore smette di rispondere per un tratto, quel tratto si conta con la stima, così i totali non restano mai vuoti. Un contatore che si aggiorna in ritardo viene aspettato per 2 minuti dopo la chiusura della valvola.
- **Portata tarata da sola.** Dopo ogni apertura di almeno 2 minuti la portata misurata aggiorna una media, che poi si usa al posto di quella scritta nel form: per trasformare in minuti i litri dell'AI, nella formula (`flow_rate`) e per le stime. Le trovi tutte e due negli attributi del sensore *Acqua totale* della zona (`configured_flow_rate`, `measured_flow_rate`, `flow_rate_used`). `irrigazione_ai.reset_learning` riparte da zero.
- **Avvisi**, con una notifica sui servizi di *Altre notifiche* e sul sensore binario *Problema acqua* della zona (l'attributo `problem` dice quale); nella card la zona diventa rossa:

| Avviso | Quando | Cosa succede |
| --- | --- | --- |
| **Perdita** | Passa almeno 1 L con la valvola chiusa | Notifica; si spegne dopo un'ora senz'acqua o alla prossima apertura |
| **Poca o niente acqua** | Meno del 20% dell'acqua attesa (dopo 3 minuti con un sensore di portata, a fine apertura con un contatore) | Notifica: controlla rubinetto, filtro, gocciolatori |
| **Troppa acqua** | Più di 2,5 volte l'acqua attesa dopo il primo minuto (5 volte finché la portata non è tarata, nel caso quella del form sia molto lontana dal vero) | **La valvola si chiude** e arriva una notifica: controlla che un tubo non sia rotto o staccato |

Un'apertura con un avviso non cambia la portata tarata: un guasto non è la portata vera della zona.

**Irrigare a litri.** Accendi *Dose a litri* nel form della zona (serve il sensore di portata) e la valvola non si chiude più dopo un certo numero di minuti, ma quando sono passati i litri giusti. Utile se la pressione cambia durante il giorno o fra le stagioni.
- **Quanti litri.** L'AI decide già in litri: si usano quelli, moltiplicati per il fattore dell'autoapprendimento se è acceso. Con la formula, che dà minuti, i litri sono minuti × portata tarata (20 min × 0,7 L/min = 14 L). In ogni caso mai meno di quanto darebbe la durata minima né più della massima.
- **Il tempo resta.** L'ora di fine diventa una stima (litri mancanti ÷ portata), e la **durata massima** resta come limite di sicurezza: a quel punto la valvola si chiude anche se i litri non sono arrivati.
- **Se qualcosa non va** la zona finisce **a tempo**, con i minuti previsti, come se non avesse il sensore: quando il sensore smette di rispondere durante l'irrigazione, o quando vede poca o niente acqua (così un sensore guasto non tiene aperta la valvola fino al massimo).
- **Quando non si usa:** con il timer manuale o con una durata data a `irrigazione_ai.start` valgono i minuti scelti.
- **Nella card** la zona mostra la dose (`🎯 14 L · ~20 min`) e, durante l'irrigazione, l'avanzamento (`💧 9 / 14 L`) con l'ora di fine preceduta da `~`. Anche la Live Activity mostra i litri e l'ora di fine stimata.
