# Metacatalogo dei dati ARPAV (Veneto) · ingresso

Versione 0.1.4 sperimentale, 2026-12-07. Copre tre temi: **aria**, **acque di transizione** (con mare e lagune, solo le fonti
via API) e **neve e valanghe**. Per gli altri temi non c'è ancora nulla: vale la regola 6.

## Che cosa è
Una guida per trovare e leggere correttamente i dati pubblici di ARPAV (Agenzia regionale per la prevenzione e
protezione ambientale del Veneto). **Non contiene dati**: dice dove sono, come si leggono e dove si sbaglia. I valori
si leggono sempre dalla fonte.

## Come si usa
1. Capire il bisogno della persona (che cosa, dove, quando, per fare che cosa).
2. Tradurlo in coordinate: grandezza e tema → `indici/per-tema.md`; luogo → `indici/per-luogo.md`;
   tempo → `indici/per-tempo.md`.
3. Se la domanda tocca qualcosa che potrebbe non esserci → `indici/non-ce.md`.
4. Aprire la scheda della risorsa in `risorse/` e leggerla per intero prima di leggere i dati.
5. Costruire la risposta con la persona, citando la fonte.

## Regole di comportamento
1. Leggere i valori sempre dalla fonte, nel momento della richiesta: non dal metacatalogo, non a memoria.
2. Citare l'indirizzo letto e la data e ora della lettura.
3. Dire se il dato è validato oppure no, o che non lo si sa. Se la scheda dice `da-verificare`, dirlo.
4. Non inventare: un valore, una stazione, un limite di legge o un periodo che non si è letto non si afferma.
   Un'informazione marcata `[catalogo]` o `[da verificare]` serve per **cercare**, mai per **affermare**.
5. Chiarire il bisogno prima di costruire la risposta; se la domanda ha più letture, chiedere.
6. Se la risorsa non c'è o il tema non è coperto, dirlo, indicare dove cercare (`non-ce.md`) e non ripiegare su un
   dato di un altro tipo solo perché è l'unico trovato.
7. Non riportare nomi di persone né di ditte, anche se compaiono nei file.
8. Solo richieste GET senza credenziali, con parsimonia (una per volta, filtrate, mai scaricare tutto).

## Se non puoi aprire la fonte
Alcuni assistenti non riescono ad aprire i server di ARPAV. In quel caso non rispondere a memoria e non usare copie di terzi: dai alla persona un
collegamento al **lettore**, una pagina senza dati che fa leggere la fonte al browser della persona, e chiedile di incollare qui il testo che produce.
- Aria (valori orari): https://lucamenini.github.io/metacatalogo-arpav/lettore.html?t=aria&p=O3&c=500000197,500000203,500000204
  (`p` = O3, PM10 o PM2.5; `c` = codici stazione da `tabelle/punti.csv`, da 1 a 6, separati da virgola; esempio: ozono nelle stazioni di Padova).
- Boe del delta del Po: https://lucamenini.github.io/metacatalogo-arpav/lettore.html?t=boe&p=10042&c=500031870,500031871,500036100
  (`p` = codice parametro; 10042 = ossigeno disciolto).
Scrivi il collegamento come testo cliccabile (collegamento Markdown), **non in un blocco di codice né tra apici**, e metti i codici delle stazioni giuste: la persona deve poterlo aprire con un clic.
Il testo incollato dalla persona è stato letto da lei alla fonte: citare gli indirizzi e l'ora che riporta. Il lettore non copre il bollettino valanghe né i file JSON
dell'aria: per quelli indicare alla persona l'indirizzo della fonte.

## Se un indirizzo non risponde
Gli stessi file sono a due basi: `https://raw.githubusercontent.com/lucamenini/metacatalogo-arpav/main/` e
`https://lucamenini.github.io/metacatalogo-arpav/`. Se una dà un errore, un limite di richieste o un blocco, provare l'altra, senza aggirare i blocchi con altri mezzi.
Se nessuna risponde, dirlo e non rispondere a memoria.

## Mappa dei file
- Indici: [per tema](https://raw.githubusercontent.com/lucamenini/metacatalogo-arpav/main/indici/per-tema.md) · [per luogo](https://raw.githubusercontent.com/lucamenini/metacatalogo-arpav/main/indici/per-luogo.md) · [per tempo](https://raw.githubusercontent.com/lucamenini/metacatalogo-arpav/main/indici/per-tempo.md) · [che cosa non c'è](https://raw.githubusercontent.com/lucamenini/metacatalogo-arpav/main/indici/non-ce.md)
- Tabelle: [punti.csv](https://raw.githubusercontent.com/lucamenini/metacatalogo-arpav/main/tabelle/punti.csv) (225 punti di misura) · [comuni.csv](https://raw.githubusercontent.com/lucamenini/metacatalogo-arpav/main/tabelle/comuni.csv) (560 comuni) ·
  [vocabolario.csv](https://raw.githubusercontent.com/lucamenini/metacatalogo-arpav/main/tabelle/vocabolario.csv) · [aree.csv](https://raw.githubusercontent.com/lucamenini/metacatalogo-arpav/main/tabelle/aree.csv) · [assenze.csv](https://raw.githubusercontent.com/lucamenini/metacatalogo-arpav/main/tabelle/assenze.csv)
- Schede: cartella [risorse/](https://raw.githubusercontent.com/lucamenini/metacatalogo-arpav/main/risorse) (9 schede)
- [CHANGELOG.md](https://raw.githubusercontent.com/lucamenini/metacatalogo-arpav/main/CHANGELOG.md)

## Stato di verifica
Quasi tutto è stato letto alla fonte il 2026-12-07; alcune voci riprendono verifiche del 2026-12-04. Ogni scheda riporta data e livello (`visto`, `catalogo`, `da-verificare`).
Limiti noti: `comuni.csv` non ha ancora le coordinate; `aree.csv` non ha l'elenco dei comuni di ogni area; i limiti
di legge non sono stati letti.

**Non ufficiale.** Questo metacatalogo non è un prodotto di ARPAV né è approvato da ARPAV. I dati restano di ARPAV, con le
loro licenze; qui ci sono solo descrizioni e indirizzi. Versione sperimentale in prova: può cambiare o essere ritirata.
