---
id: aria-api-stazioni
titolo: Aria: elenco delle stazioni (anagrafe) dalle API
tema: aria
grandezze: pm10;pm2_5;o3;so2;co;nox;c6h6
fonte: api
indirizzo: https://api.arpa.veneto.it/REST/v1/aria_elenco_stazioni/aria_elenco_stazioni_point (tutte, 44) e https://api.arpa.veneto.it/REST/v1/aria_elenco_stazioni?cod_parametro=<codice> (per parametro)
formato: JSON
copertura_spaziale: stazioni di qualità dell'aria del Veneto, sette province
chiave_territorio: comune
coordinate: WGS84 (latitudine, longitudine) e Gauss-Boaga (x_gbo, y_gbo) nello stesso record
copertura_temporale: anagrafica corrente; INIZIOVALIDITA e FINEVALIDITA nell'elenco per parametro
frequenza: da-verificare
ritardo: non applicabile
validazione: non applicabile (anagrafe)
licenza: nessuna dichiarazione specifica trovata nelle pagine lette (2026-12-04); note legali del sito: salvo diversa indicazione CC BY 4.0
citare_come: da-verificare
inventario: aria_elenco_stazioni/aria_elenco_stazioni_point; aria_elenco_stazioni
pubblicabile: si (voci documentate dell'inventario)
verifica: visto
verificato_il: 2026-12-07
---
## A che cosa serve
«Dove sono le stazioni dell'aria», «quali stazioni misurano le polveri/l'ozono» in un comune o in una provincia. È l'anagrafe da cui parte ogni lettura dei valori: la chiave `codseqst` collega la stazione a tutte le altre risorse dell'aria.

## Come si legge
- Senza parametri `aria_elenco_stazioni_point` restituisce 44 stazioni, tutte con `attiva` = `s`, con 36 campi: `codseqst`, `id_sirav`, `eoi`, `name`, `class` (Fondo, Traffico, Industriale), `subclass`, `prov`, `comune`, `address`, `altitude`, `rete` (regionale o in convenzione), `n_zona` e `c_zona` (zona dell'aria) e un campo per ogni inquinante. [visto 2026-12-07]
- I campi per inquinante (`so2`, `co`, `nox`, `o3`, `pm10`, `pm2_5`, `c6h6`, `ipa`) hanno valori come `s`, `ad`, `ah`, `snpdv`, `adnpdv` o nulli: se un campo è nullo la stazione non lo misura; il significato dei codici non è documentato. [visto 2026-12-07; significato da verificare]
- `aria_elenco_stazioni?cod_parametro=` dà `INIZIOVALIDITA` e `FINEVALIDITA` e `COMUNECD` (codice a cinque cifre: aggiungere uno zero davanti per il codice ISTAT di sei cifre). Con 25 (PM10) 43 stazioni, con 7 (ozono) 37, con 39 (PM2.5) 23. [visto 2026-12-07]
- Parametri: i codici sono quelli di `sirav_parametri` (25 = PM10, 7 = O3, 39 = PM2.5).

## Trappole
- Con i codici 1 (SO2), 4 (NO2) e 6 (CO) `aria_elenco_stazioni?cod_parametro=` risponde con zero record, senza errore: non significa che non ci siano stazioni. Per gli stessi inquinanti usare l'elenco georiferito o il dispenser. [visto 2026-12-07]
- Il numero di stazioni cambia con la risorsa: 44 (georiferito e dispenser), 43 (per PM10), 40 (con `?pm10=a`, `coords.json`), 35 (`stats.json`, `data.json`). Solo 30 codici stanno in tutte. Non confrontare conteggi tra risorse diverse. [visto 2026-12-04]
- Nel georiferito `latitudine` e `longitudine` sono gradi decimali; `x_gbo` e `y_gbo` sono Gauss-Boaga. Nel file `stats.json` invece i campi `lat` e `lon` NON sono gradi (vedi `aria-file-json-ultimi-giorni`). [visto 2026-12-07]
- Il nome del comune può non coincidere con l'elenco dei comuni del geoportale: «Pieve d'Alpago» compare nell'elenco stazioni, mentre l'elenco comuni ha «Alpago». Per i collegamenti usare `comuni.csv` (colonna `nome_norm`) e verificare. [visto 2026-12-07]

## Che cosa non dice
L'anagrafe non dice se la stazione sta misurando oggi, né se i dati sono validati; dice solo che è registrata come attiva. Non contiene valori.

## Collegata a
`aria-api-valori`, `aria-api-dispenser`, `aria-file-json-ultimi-giorni`; `punti.csv` (rete `aria`); `aree.csv` (zone dell'aria).
