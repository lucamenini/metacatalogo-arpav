---
id: aria-api-dispenser
titolo: Aria: dispenser (stazioni, parametri e dati per intervallo di date)
tema: aria
grandezze: pm10;pm2_5;o3;no2;so2;co;c6h6
fonte: api
indirizzo: https://api.arpa.veneto.it/REST/v1/aria_dispenser_stazioni[?prov=<sigla>]; https://api.arpa.veneto.it/REST/v1/aria_dispenser_nomi_parametri; https://api.arpa.veneto.it/REST/v1/aria_dispenser_dati?data_da=gg/mm/aaaa&data_a=gg/mm/aaaa&codseqst=<codice>
formato: JSON
copertura_spaziale: 44 stazioni (senza filtro); 9 per la provincia di Padova (verificato)
chiave_territorio: provincia (parametro `prov`) e `codseqst`
coordinate: non presenti nell'elenco stazioni del dispenser
copertura_temporale: finestre di date a scelta; risposte ottenute per finestre del 2015, 2020, 2025 e novembre 2026 (stazione 500021785)
frequenza: orario (da verificare)
ritardo: da-verificare
validazione: da-verificare
licenza: nessuna dichiarazione specifica trovata nelle pagine lette (2026-12-04); note legali del sito: salvo diversa indicazione CC BY 4.0
citare_come: da-verificare
inventario: aria_dispenser_stazioni; aria_dispenser_nomi_parametri; aria_dispenser_dati
pubblicabile: si (voci documentate dell'inventario)
verifica: visto
verificato_il: 2026-12-07
---
## A che cosa serve
«Dati dell'aria di anni fa», «biossido di azoto/CO/SO2 a …», confronti su intervalli lunghi per una stazione.

## Come si legge
- `aria_dispenser_nomi_parametri` elenca C6H6, CO, NO2, O3, PM10, PM2_5, SO2. [visto 2026-12-07]
- `aria_dispenser_stazioni` ha `PROV`, `NAME`, `EOI`, `CODSEQST`; `?prov=PD` restituisce 9 stazioni. [visto 2026-12-07]
- `aria_dispenser_dati` accetta date nel formato `gg/mm/aaaa`; `DATAORA` come `gg/mm/aaaa hh:mm`. Unità osservate: CO in mg/m3 a 293 K, NO2 e SO2 in µg/m3 a 293 K, PM10 in µg/m3. [visto 2026-12-04]

## Trappole
- `data_a` è escluso: con `data_a=03/01` l'ultima ora restituita è la mezzanotte del 02/01 (24:00). [visto 2026-12-04]
- `DATAORA` usa l'ora 24:00. [visto 2026-12-04]
- `aria_dispenser_parametri` risponde 403 (richiede autenticazione): non usarlo. [visto 2026-12-04]
- Il PM10 non è presente in tutte le finestre (assente in una finestra di luglio 2025 per la stazione provata). [visto 2026-12-04]

## Che cosa non dice
Non dice da quando a quando esistano serie per ciascuna stazione, né lo stato di validazione. Per i valori non esiste nel dispenser un indice di qualità.

## Collegata a
`aria-api-stazioni`, `aria-api-valori`.
