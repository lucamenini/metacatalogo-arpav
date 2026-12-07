---
id: aria-file-json-ultimi-giorni
titolo: Aria: tre file JSON a indirizzo fisso (stazioni, coordinate, ultimi valori di PM10 e ozono)
tema: aria
grandezze: pm10;o3
fonte: altro
indirizzo: https://www2.arpa.veneto.it/aria-json/exported/aria/stats.json; .../coords.json; .../data.json
formato: JSON
copertura_spaziale: 35 stazioni in `stats.json` e `data.json`, 40 in `coords.json` (osservato il 2026-12-07)
chiave_territorio: comune (solo in `stats.json`); la chiave per collegare i tre file è `codseqst`
coordinate: `stats.json`: coordinate piane Gauss-Boaga con i nomi `lat` e `lon`; `coords.json`: gradi (WGS84, da verificare)
copertura_temporale: PM10: 7-8 giorni; ozono: 48 valori orari
frequenza: il file è rigenerato (osservato il 2026-12-04); intervallo da verificare
ritardo: da-verificare
validazione: da-verificare
licenza: CC BY 4.0 dichiarata nell'inventario; la pagina di origine nomina nella frase di licenza solo i file XML: da verificare per questi JSON
citare_come: da-verificare
inventario: D026; D027; D028
pubblicabile: si
verifica: visto
verificato_il: 2026-12-07
---
## A che cosa serve
Un colpo d'occhio sugli ultimi giorni di PM10 e sulle ultime 48 ore di ozono per le stazioni, senza passare dalle API.

## Come si legge
- `stats.json`: `stazioni` con `nome`, `localita`, `comune`, `provincia`, `tipozona` (TU, BU, IU, BRU, IS, BS), `lat`, `lon`, `codseqst`. [visto 2026-12-07]
- `coords.json`: `coordinate` con `codseqst`, `lat`, `lon` in gradi, come stringhe. [visto 2026-12-07]
- `data.json`: per ogni `codseqst`, `misurazioni` con `pm10` (liste di `data` e `mis`) e/o `ozono`; i valori sono stringhe. [visto 2026-12-07]

## Trappole
- In `stats.json` `lat` e `lon` non sono gradi: `lat` è la coordinata Est (es. 1697786) e `lon` la Nord (es. 5046641), quindi i nomi sono scambiati rispetto all'uso comune. Per le coordinate in gradi usare `coords.json` o l'API. [visto 2026-12-07]
- Nel campo `data` di `data.json` l'orario con minuti e secondi (es. 11:10:01) coincide con l'ora di generazione del file e non con quella della misura. Tutti i valori giornalieri di PM10 del file letto portano lo stesso orario. [visto 2026-12-07]
- Il PM10 ha 7 o 8 valori a seconda della stazione. [visto 2026-12-07]
- I tre file non hanno lo stesso insieme di stazioni (35, 40, 35). [visto 2026-12-07]

## Che cosa non dice
Non dice lo stato di validazione né la cadenza di rigenerazione. Non contiene altri inquinanti.

## Collegata a
`aria-api-stazioni` (elenco completo), `aria-api-valori` (stessi valori, con intestazioni e unità).
