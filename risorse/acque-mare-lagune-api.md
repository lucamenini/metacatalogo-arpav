---
id: acque-mare-lagune-api
titolo: Mare e lagune: punti di prelievo e risultati dei campionamenti dalle API
tema: acque-transizione
grandezze: ossigeno-disciolto;clorofilla-a;salinita;temperatura-acqua
fonte: api
indirizzo: https://api.arpa.veneto.it/REST/v1/acqua_mare_lagune_dati_prelievo/acqua_mare_lagune_punti_prelievo_point; https://api.arpa.veneto.it/REST/v1/acqua_mare_lagune_dati_prelievo?codseqst=<codice>
formato: JSON
copertura_spaziale: 133 punti (acque di transizione e marino-costiere insieme)
chiave_territorio: coordinate per i punti; `COMUNE` e `PROVINCIA` solo nei dati di prelievo
coordinate: WGS84 in `geometria`; campi `latitudine` e `longitudin`
copertura_temporale: per il punto provato: sei campionamenti trimestrali dal 2025-02-11 al 2026-04-29
frequenza: campionamenti, in genere circa ogni tre mesi (visto su un punto)
ritardo: da-verificare
validazione: da-verificare
licenza: nessuna dichiarazione specifica trovata nelle pagine lette (2026-12-04); note legali del sito: salvo diversa indicazione CC BY 4.0
citare_come: da-verificare
inventario: acqua_mare_lagune_dati_prelievo; acqua_mare_lagune_dati_prelievo/acqua_mare_lagune_punti_prelievo_point
pubblicabile: si (voci documentate dell'inventario)
verifica: visto
verificato_il: 2026-12-07
---
## A che cosa serve
«Cosa c'è nell'acqua della laguna in questo punto», clorofilla, salinità, temperatura e ossigeno nei campionamenti.

## Come si legge
- L'elenco dei punti ha solo `codseqst`, `cod_naz` (es. `EC_Ve8`, `1040`), `geometria`, `latitudine`, `longitudin`. Il nome del punto si legge nei dati (`STATNM`, `LOCALITA`). [visto 2026-12-07]
- Un record per parametro e data: `PARAMETRO`, `MISURA` (numero), `TESTO` (lo stesso valore come testo con la virgola), `UM`, `CODICE_SIRAV_PARAMETRO`, `COMUNE`, `COMUNECD`, `PROVINCIA`. Per il punto provato: Clorofilla «a» in µg/l, Temperatura acqua, Salinità, «Ossigeno disciolto %». [visto 2026-12-07]

## Trappole
- Il campo si chiama `longitudin` (troncato), non `longitudine`. [visto 2026-12-07]
- `latitudine`/`longitudin` possono differire da `geometria` alla quarta cifra decimale (circa 15-20 m in un punto confrontato): scegliere un campo e dichiararlo. [visto 2026-12-07]
- `TESTO` ha virgola decimale e spazi iniziali; usare `MISURA`. [visto 2026-12-07]
- L'ossigeno qui è in percentuale (parametro «Ossigeno disciolto %»), alle boe in mg/l: non confrontare i due numeri. [visto 2026-12-07]
- L'elenco mescola acque di transizione e marino-costiere e non indica quali; non è verificato come distinguerle. [visto 2026-12-07]

## Che cosa non dice
Non dice se i dati sono validati né quali punti hanno dati recenti. Solo un punto su 133 è stato letto nei dati: le grandezze degli altri sono da verificare.

## Collegata a
`acque-transizione-boe-api`; `punti.csv` (rete `mare-lagune`).
