---
id: neve-altezza-stazioni-json
titolo: Neve: altezza della neve all'ultima ora, stazione per stazione (JSON)
tema: neve-valanghe
grandezze: altezza-neve
fonte: altro
indirizzo: https://dati.ambienteveneto.it/stazioni.php?sens=LIVNEVE&json
formato: JSON (CSV e XML indicati come disponibili, non riletti il 2026-12-07)
copertura_spaziale: 39 stazioni (osservato il 2026-12-07)
chiave_territorio: coordinate (nessun comune nel file)
coordinate: gradi decimali (`latitudine`, `longitudine`), sistema non dichiarato
copertura_temporale: ultima ora
frequenza: oraria (campo `inorario` = 1)
ritardo: `aggiornamento` osservato circa mezz'ora dopo `orario_riferimento` (11:27 contro 11:00)
validazione: da-verificare
licenza: CC BY 4.0 (da una verifica precedente, non ripetuta il 2026-12-07)
citare_come: da-verificare
verifica: visto
verificato_il: 2026-12-07
---
## A che cosa serve
«Quanta neve c'è adesso a …», confronto tra stazioni di quota.

## Come si legge
- Intestazione: `orario_riferimento`, `aggiornamento` (con fuso +01:00). Poi `stazioni`: `codice_stazione`, `nome_stazione`, `longitudine`, `latitudine`, `altitude`, `codseqst`, `misura` con `dataora`, `valore`, `inorario`, `codseq`, `nome_sensore` («Altezza neve»). [visto 2026-12-07]

## Trappole
- L'unità del `valore` non è nel file: non dichiarare «cm» senza verificarla altrove. [visto 2026-12-07]
- Il file ha una stazione in più dell'anagrafe (39 contro 38): «Cordevole di Visdende a Cima Canale» non compare in `neve-stazioni-anagrafe-xml`. [visto 2026-12-07]
- Il file dà solo l'ultima ora: non è una serie. [visto 2026-12-07]
- Un valore assente o fermo non indica da sé guasto o assenza di neve. [da verificare]

## Che cosa non dice
Non dice comune e provincia; non dice l'unità; non dà serie né validazione.

## Collegata a
`neve-stazioni-anagrafe-xml` (comune e tipo di stazione), `neve-bollettino-xml`; `punti.csv` (rete `nivo`).
