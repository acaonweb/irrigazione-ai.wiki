# La formula della durata

## 6. Scrivere una formula tua

La formula è un **template Jinja**, lo stesso linguaggio dei modelli di Home Assistant. Deve restituire **un numero: i minuti di irrigazione** della zona. Il risultato viene comunque tenuto tra durata minima e massima.

**Passo 1, prova sul sicuro.** Apri *Strumenti → Modello* (prima della 2026.8: *Strumenti per sviluppatori → Modello*) e incolla, per esempio:

```jinja
{% set moisture = states('sensor.umidita_terriccio') | float(50) %}
{{ 40 - moisture / 2 }}
```

A destra vedi il risultato con i valori di adesso. Le variabili dell'integrazione (`moisture`, `temperature`…) lì non esistono, per questo le definisci tu con `{% set %}` per provare.

**Passo 2, mettila nell'integrazione.** *Configura → Formula*: incolla la formula **senza** le righe `{% set %}` delle variabili che l'integrazione ti fornisce già (vedi la tabella in *La formula nel dettaglio*). Prima di salvare compare l'**anteprima** con i minuti che darebbe a ogni zona: se un numero non ti convince, torna indietro e correggi.

**Passo 3, se serve, una formula per zona.** Nel form della zona, il campo *Formula della zona* sostituisce quella dell'impianto solo per quella zona.

Esempi, dal più semplice:

```jinja
{# Sempre 20 minuti #}
{{ 20 }}

{# Più secco = più minuti: 15 min al 70% di umidità, 35 min al 30% #}
{{ 50 - moisture / 2 }}

{# Come sopra, ma più acqua col caldo (oltre 25 °C) e meno se il meteo è nuvoloso o piovoso #}
{{ (50 - moisture / 2) * (1.3 if temperature > 25 else 1) * weather_factor }}

{# Metà dei minuti se piove adesso (per non irrigare affatto usa il blocco pioggia) #}
{{ (50 - moisture / 2) * (0.5 if raining else 1) }}

{# Litri necessari a riportare il terriccio al 60%, trasformati in minuti #}
{{ soil_volume * (60 - moisture) / 100 / flow_rate }}

{# Metà acqua se nella zona ci sono piante mediterranee #}
{{ (50 - moisture / 2) * (0.5 if 'rosmarino' in plants | lower or 'lavanda' in plants | lower else 1) }}

{# Minuti decisi da un tuo helper (input_number) #}
{{ states('input_number.minuti_irrigazione') | float(20) }}
```

Se una formula personale smette di funzionare (per esempio un sensore diventa *non disponibile*), l'integrazione usa quella predefinita e scrive l'errore nell'attributo `formula_error` del sensore *Durata prevista* della zona. Così non resti mai senza irrigazione.

## 🧪 La formula nel dettaglio

Formula predefinita:

```jinja
{{ (20 + 20 * (100 - moisture) / moisture + 20 * temperature / 25) * 0.9 * weather_factor * coefficient }}
```

| Variabile | Significato |
| --- | --- |
| `moisture` | Umidità del terriccio della zona in % (minimo 10; 50 senza sensore) |
| `moisture_raw` | Umidità del terriccio così com'è (`none` se manca) |
| `temperature` | Temperatura esterna in °C (20 se manca) |
| `humidity` | Umidità esterna in % (`none` se manca) |
| `weather` | Stato dell'entità meteo (`sunny`, `cloudy`, `rainy`…) |
| `raining` | Vero se piove adesso (sensore pioggia o, se manca, meteo) |
| `weather_factor` | Sereno 1,1 · poco nuvoloso 0,8 · nuvoloso 0,5 · nebbia 0,6 · pioggia 0,2 · altro 1 |
| `coefficient`, `flow_rate`, `soil_volume`, `exposure` | Dati della zona (portata in L/min, volume in L, `north`/`south`/`east`/`west`) |
| `min_duration`, `max_duration` | Limiti della zona in minuti |
| `plants` | Piante della zona, come le hai scritte (testo vuoto se non indicate) |

Il risultato resta sempre tra durata minima e massima. Se una formula personalizzata smette di funzionare, per esempio perché un sensore diventa non disponibile, si usa quella predefinita e l'errore compare nell'attributo `formula_error`.

```jinja
{# Litri in base al volume del terriccio, convertiti in minuti #}
{{ soil_volume * (60 - moisture) / 100 / flow_rate }}

{# Più acqua con l'esposizione a sud #}
{{ (40 - moisture / 2) * (1.3 if exposure == 'south' else 1) * weather_factor }}

{# Meno acqua alle piante mediterranee #}
{{ (40 - moisture / 2) * (0.6 if 'rosmarino' in plants | lower else 1) * weather_factor }}

{# Tempo fisso deciso da un helper #}
{{ states('input_number.minuti_irrigazione') | float(20) }}
```
