# 🌡️ Temperature di casa · card per Home Assistant

<p align="center"><img src="temperature.gif" width="420" alt="Card temperature di casa animata"></p>

**Tutte le temperature di casa in una sola card.** Sulla dashboard vedi un pulsante che brilla con la temperatura esterna: lo tocchi e si apre un pannello con **tutte le stanze**, con umidità, batteria dei sensori e i grafici delle ultime ore.

Quattro stili da scegliere, gratis e in italiano. 🇮🇹

> ⭐ **Ti piace? Lascia una stella in alto a destra!** Mi aiuta a pubblicarne altre, sempre gratis.

---

## 🎨 I 4 stili

| 1 · Lista | 2 · Anelli | 3 · Classifica | 4 · Riepilogo |
|:---:|:---:|:---:|:---:|
| <img src="01-lista.png" width="200"> | <img src="02-anelli.png" width="200"> | <img src="03-classifica.png" width="200"> | <img src="04-riepilogo.png" width="200"> |
| tutte le stanze in riquadri con anello colorato, umidità e batteria + grafico 24 ore di tutti | un riquadro per stanza con il suo grafico di 48 ore + grafico di tutti | classifica dal più caldo al più freddo + grafici a barre | media della casa, il più caldo e il più freddo + grafico per stanza |

> Le immagini usano dati di esempio.

**In tutti e 4:**
- 🟠 **Pulsante sulla dashboard** che brilla e mostra la temperatura esterna.
- 🎨 **Colori automatici:** blu sotto 12°, azzurro fino a 18°, giallo fino a 22°, arancione fino a 26°, rosso sopra.
- 🔋 **Batteria dei sensori**, rossa sotto il 20%: vedi subito quale cambiare.
- 👆 **Tocchi una stanza** e si apre il suo storico.

---

## 🧰 Cosa serve

Da **HACS** (Frontend):
- [Mushroom](https://github.com/piitaya/lovelace-mushroom)
- [button-card](https://github.com/custom-cards/button-card)
- [card-mod](https://github.com/thomasloven/lovelace-card-mod)
- [mini-graph-card](https://github.com/kalkih/mini-graph-card)

Da **HACS** (Integrazioni):
- [browser_mod](https://github.com/thomasloven/hass-browser_mod) → dopo l'installazione **riavvia** e aggiungilo da *Impostazioni → Dispositivi e servizi*.

E naturalmente i tuoi **sensori di temperatura** (Zigbee, Wi-Fi, meteo…). Umidità e batteria sono facoltative.

---

## 🚀 Installazione passo passo

1. Dashboard → ✏️ **Modifica** → **+ Aggiungi card** → **Manuale**.
2. Cancella il testo di esempio e incolla **tutto** il file dello stile che ti piace:

| File | Stile |
|---|---|
| [`card_temperature_01-lista.yaml`](./card_temperature_01-lista.yaml) | 1 · Lista |
| [`card_temperature_02-anelli.yaml`](./card_temperature_02-anelli.yaml) | 2 · Anelli |
| [`card_temperature_03-classifica.yaml`](./card_temperature_03-classifica.yaml) | 3 · Classifica |
| [`card_temperature_04-riepilogo.yaml`](./card_temperature_04-riepilogo.yaml) | 4 · Riepilogo |

3. **Metti i tuoi sensori.** Nell'editor premi **Cmd/Ctrl + F**, poi **Sostituisci tutto**:

| Cerca | Sostituisci con |
|---|---|
| `sensor.esterno_temperatura` | la tua temperatura esterna |
| `sensor.portico_` | l'inizio dei sensori della tua prima stanza, es. `sensor.salotto_` |
| `sensor.veranda_`, `sensor.ingresso_`, `sensor.caldaia_`, `sensor.quadro_elettrico_`, `sensor.giardino_`, `sensor.taverna_`, `sensor.corridoio_` | le altre stanze, una alla volta |

   Ogni stanza usa tre sensori: `_temperatura`, `_umidita`, `_batteria`. Se i tuoi hanno nomi diversi (es. `sensor.salotto_temperature`), sostituisci anche quelli.

4. **Solo dopo il punto 3**, cambia i nomi delle stanze (Portico, Veranda, Ingresso…) con i tuoi, sempre con Sostituisci tutto. L'ordine è importante: la ricerca non distingue maiuscole e minuscole, e altrimenti cambieresti anche i nomi dei sensori.
5. **Salva.**

> 💡 Hai meno di 9 sensori? Cancella le righe delle stanze che non ti servono nell'elenco `const S = [...]` e i loro riquadri/grafici. Ne hai di più? Copia una riga e cambiala.

---

## ❓ Problemi frequenti

**Toccando il pulsante non si apre niente.** Manca browser_mod, oppure non hai riavviato dopo averlo installato.

**`Custom element doesn't exist: mini-graph-card`** (o mushroom, button-card). Installalo da HACS e ricarica la pagina con Cmd/Ctrl + Shift + R.

**Una stanza mostra `n.d.`** Il sensore non esiste o è "non disponibile": controlla il nome in *Strumenti per sviluppatori → Stati*.

**Il grafico è vuoto.** I grafici usano lo storico di Home Assistant: si riempiono nelle prime ore dopo l'installazione.

---

## 🔗 Altri progetti
- 📬 [Cassetta della posta smart](https://github.com/ladysman183/ha-card-posta): sai subito quando arriva la posta
- 🔥 [Card animate](https://github.com/ladysman183/ha-card-animate): pompa di calore, caldaia, piano cottura, aspiratore
- 📆 [Calendario e promemoria](https://github.com/ladysman183/ha-calendario-promemoria)
- 🗑️ [Card raccolta differenziata](https://github.com/ladysman183/ha-card-spazzatura)
- ⏰ [Ulanzi TC001 / AWTRIX NG + Home Assistant](https://github.com/ladysman183/ulanzi-awtrix-ng-home-assistant)
- 💧 [Contatore acqua smart](https://github.com/ladysman183/contatore-acqua-smart)

---

💬 **Domande?** Apri una [Issue](https://github.com/ladysman183/ha-card-temperature/issues) oppure scrivimi su TikTok e YouTube: **Ladysman183** · [Tutti i link](https://linktr.ee/ladysman183)

📄 Licenza MIT: puoi usarla, modificarla e condividerla liberamente.
