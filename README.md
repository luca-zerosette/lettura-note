# Leggi le note

Gioco per imparare a leggere le note in chiave di violino. Si risponde toccando una tastiera
oppure suonando la nota con la chitarra (il microfono riconosce l'altezza; conta solo il nome
della nota, non l'ottava).

Livelli: da una nota alla volta (Sol La Si Do) a tutto il pentagramma, i tagli addizionali,
gruppi di note, diesis e bemolle, frammenti delle melodie della scaletta dell'orchestrina,
fino al **flusso**: il brano scorre e ti aspetta (livello 7) o va a tempo (livello 8).

- `index.html` – il gioco (nessuna dipendenza)
- `melodie.js` – melodie copiate da `scaletta-orchestrina/index.html` (oggetti `MEL`, `METER`, titoli)
- `sw.js`, `manifest.webmanifest`, `icon.svg` – installabile come app e usabile offline

Per provarlo in locale: `py -m http.server 8766` e apri http://localhost:8766
(il microfono funziona solo da `localhost` o da `https://`).
