---
id: acque-transizione-boe-api
titolo: Acque di transizione: boe del delta del Po (misure in continuo) dalle API
tema: acque-transizione
grandezze: ossigeno-disciolto
fonte: api
indirizzo: https://api.arpa.veneto.it/REST/v1/acqua_boe_stazioni_point?attiva=s; https://api.arpa.veneto.it/REST/v1/acqua_boe_dati?codseqst=<codice>&cod_parametro=<codice>
formato: JSON
copertura_spaziale: 9 boe (nomi di località del delta del Po), tutte `attiva` = `s`
chiave_territorio: coordinate (nessun comune nell'elenco)
coordinate: WGS84 nel campo `geometria`; `latitudine` e `longitudine` come testo in gradi, primi e secondi
copertura_temporale: ultimi 7 giorni circa, senza filtro di date (osservato dal 2026-11-30 12:00 al 2026-12-07 11:00)
frequenza: un record all'ora (il campo `FREQUENZA` vale 30)
ritardo: ultimo record circa un'ora prima della lettura (osservato)
validazione: da-verificare
licenza: nessuna dichiarazione specifica trovata nelle pagine lette (2026-12-04); note legali del sito: salvo diversa indicazione CC BY 4.0
citare_come: da-verificare
verifica: visto
verificato_il: 2026-12-07
---
## A che cosa serve
«Com'è l'ossigeno nelle lagune del delta», «posso uscire a pescare», «moria di pesci»: valori recenti di ossigeno disciolto alle boe.

## Come si legge
- `acqua_boe_stazioni_point` dà `codseqst`, `nome`, `geometria` (testo JSON con `[lon, lat]`), `statcd`, `attiva`, `note`, `latitudine`, `longitudine`. Nomi: Barbamarco, Scardovari S. Giulia, Canarin, Caleri, Marinetta, Vallona, Scardovari Interno, Basson, Scardovari Mare. [visto 2026-12-07]
- `acqua_boe_dati` con `cod_parametro=10042` (ossigeno disciolto) dà, per ognuna delle 9 boe, 167-168 record con `DATA`, `MEDIA`, `MINIMO`, `MASSIMO`, `SIGMA`, `NCONT`, `PARAMETRO`, `UDM` (mg/l), `VFLAGGCD` (9 in tutti i record). [visto 2026-12-07]
- Gli altri parametri delle boe non sono stati provati; il codice di un parametro si legge con `sirav_parametri?codice_parametro=<n>`.

## Trappole
- Il campo `FREQUENZA` vale 30 ma i record sono a distanza di un'ora: non usarlo per ricavare la cadenza. [visto 2026-12-07]
- `latitudine` e `longitudine` hanno virgolette diverse da una boa all'altra (`"` e `''`): per le coordinate usare `geometria`. [visto 2026-12-07]
- `geometria` è una stringa che contiene JSON, da decodificare una seconda volta; l'ordine è longitudine, latitudine. [visto 2026-12-07]
- `DATA` non ha indicazione del fuso: non è verificato se sia ora locale. [visto 2026-12-07]
- Una richiesta di `acqua_boe_dati` senza `cod_parametro` può restituire molti record: filtrare sempre per parametro. [da verificare]

- Alle 12:39 (ora italiana) del 2026-12-07 l'ultima `DATA` era 13:00 per due boe di Scardovari e 10:00 per Scardovari S. Giulia: etichette orarie e ritardi cambiano da boa a boa; riportare la `DATA` letta di ciascuna. [visto 2026-12-07]
- `MASSIMO` è risultato negativo (uguale a `MEDIA` cambiata di segno) nell'ultimo record letto di due boe: non usarlo senza controllo. [visto 2026-12-07]

- Per Scardovari Interno e Scardovari Mare le latitudini del testo (N 44°50'39'' e N 44°53'32'') sono scambiate rispetto alla `geometria` (44,892 e 44,844); per Scardovari S. Giulia coincidono. Non è verificato quale delle due sia giusta: dichiarare l'incoerenza prima di indicare la boa «più vicina». [visto 2026-12-07]
Non dice se i valori sono validati (significato di `VFLAGGCD` non noto) né quali soglie valgano per la pesca o per la vita dei pesci. Copre il delta del Po, non la laguna di Venezia.

## Collegata a
`acque-mare-lagune-api` (campionamenti); `punti.csv` (rete `boe-delta`).
