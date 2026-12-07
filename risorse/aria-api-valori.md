---
id: aria-api-valori
titolo: Aria: valori orari, giornalieri e indice di qualità dell'aria dalle API
tema: aria
grandezze: pm10;pm2_5;o3
fonte: api
indirizzo: https://api.arpa.veneto.it/REST/v1/aria_valori_orari?codseqst=<codice>&parametro=<PM10|PM2.5|O3>; https://api.arpa.veneto.it/REST/v1/aria_valori_giornalieri?codseqst=<codice>&parametro=<..>; https://api.arpa.veneto.it/REST/v1/aria_tabella_cop?codseqst=<codice>
formato: JSON
copertura_spaziale: stazioni di qualità dell'aria del Veneto
chiave_territorio: coordinate (la stazione si cerca per `codseqst` in `punti.csv`)
coordinate: non presenti nel record dei valori
copertura_temporale: circa undici giorni recenti (osservato dal 23/11 al 04/12/2026)
frequenza: orario e giornaliero
ritardo: PM10 e PM2.5 si fermano all'ultima mezzanotte; O3 arriva all'ora corrente (osservato il 2026-12-04)
validazione: da-verificare
licenza: nessuna dichiarazione specifica trovata nelle pagine lette (2026-12-04); note legali del sito: salvo diversa indicazione CC BY 4.0
citare_come: da-verificare
verifica: visto
verificato_il: 2026-12-04
---
## A che cosa serve
«Quanto PM10 c'è oggi/ieri a …», «ozono di queste ore», «com'è l'aria» (indice). Letture recenti per una stazione.

## Come si legge
- Si parte dalla stazione: `codseqst` da `punti.csv`. Il parametro si passa per nome (`PM10`, `PM2.5`, `O3`). [visto 2026-12-04]
- Unità osservate: PM10 in µg/m3; O3 in µg/m3 a 293 K. [visto 2026-12-04]
- `aria_tabella_cop` senza parametri dà un record per stazione (44 al 03/12) con `DATA_VALIDAZIONE` e `IQA`; il significato di `IQA` e dei campi `SUP_*` non è verificato. [visto 2026-12-04]

## Trappole
- `DATA_ORA` usa le ore da 1 a 24: l'ora 24:00 è la mezzanotte che chiude il giorno; `DATA` mostra la stessa mezzanotte come 00:00 del giorno dopo. [visto 2026-12-04]
- Nei record orari di PM2.5 il valore è uno solo per giorno, ripetuto in tutte le ore. [visto 2026-12-04]
- Senza parametri `aria_valori_orari` restituisce migliaia di record (24288, 6,4 MB il 04/12) e compaiono nomi come `PM102` e `PM2.52`: non lanciare la richiesta senza filtri. [visto 2026-12-04]
- `FLAG` vale 9 in tutti i record letti; il significato non è noto: non presentare i valori come «validati». [visto 2026-12-04]

- Nei valori il nome della stazione può differire dall'elenco: Aps1 compare come «Viale Internato Ignoto» e Aps2 come «Via G. Carli»; legare i valori alla stazione con `codseqst`, non con il nome. [visto 2026-12-07]

- `MINIMO` e `MASSIMO` stanno attorno alla `MEDIA` dello stesso record (esempio: 17,6; 28,4; 35,6 µg/m3): sembrano minimo e massimo dei valori dentro l'ora, ma la fonte non lo dichiara. Non chiamare «massimo orario» il `MASSIMO` e non confrontarlo con la media oraria di altre ore. [visto 2026-12-07]
Non dice se i valori sono validati, né da quando. Non contiene biossido di azoto, SO2, CO o benzene (per quelli: `aria-api-dispenser`). Non è una serie storica lunga.

## Collegata a
`aria-api-stazioni` (anagrafe), `aria-api-dispenser`.
