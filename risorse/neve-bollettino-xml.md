---
id: neve-bollettino-xml
titolo: Neve e valanghe: bollettino per Dolomiti e Prealpi (XML)
tema: neve-valanghe
grandezze: pericolo-valanghe
fonte: altro
indirizzo: https://meteo.arpa.veneto.it/meteo/bollettini_nv/it/xml/dolomiti_nevevalanghe.xml
formato: XML (testo con entità numeriche)
copertura_spaziale: due aree: DOLOMITI e PREALPI
chiave_territorio: area
coordinate: non applicabile
copertura_temporale: emissione e quattro giorni di scadenza (osservato: emesso il 04/12/2026 alle 16:00, scadenze 4-7 dicembre)
frequenza: non verificata (il 2026-12-07 l'ultima emissione risaliva al 2026-12-04)
ritardo: non applicabile
validazione: bollettino redatto da un previsore
licenza: inventario: D005 dà CC BY 3.0, D013 (altro percorso) dà CC BY 4.0; il file non ha un campo di licenza: da verificare
citare_come: da-verificare
inventario: D005; D013; D072 (vecchio percorso, non pubblicabile)
pubblicabile: si
verifica: visto
verificato_il: 2026-12-07
---
## A che cosa serve
«C'è pericolo di valanghe sulle Dolomiti/Prealpi», grado di pericolo, quote e versanti pericolosi, tipo di valanga.

## Come si legge
- `previsioni` contiene `data_emissione` (attributo `date`, testo «gg/mm/aaaa alle hh:mm»), un `bollettino` con `situazione` e `previsione` in prosa, e più `scadenza` (attributo `data`, es. « 4 dicembre»). Ogni `scadenza` ha due `area` (DOLOMITI, PREALPI) con `pericolo` (testo con il grado), `luoghi_pericolosi`, `quote`, `tipodivalanga`, `ambitidelpericolo` e `icone`. [visto 2026-12-07]
- Il grado è nel testo di `pericolo` (es. «moderato (grado 2)», «debole (grado 1)»): va estratto dal testo. [visto 2026-12-07]

## Trappole
- La data di `scadenza` non ha l'anno e ha uno spazio iniziale. [visto 2026-12-07]
- Le lettere accentate sono entità numeriche (`&#232;`): decodificarle. [visto 2026-12-07]
- `quote` contiene testi come «Oltre i > 2500 m» e può essere vuoto (Prealpi): non è un numero. [visto 2026-12-07]
- Le icone sono immagini a indirizzi `www.arpa.veneto.it/neve_valanghe/images/...`, senza protocollo: sono immagini, non dati. [visto 2026-12-07]
- Il file termina con il nome di una persona (il previsore): nel metacatalogo e nelle risposte non si riporta. [visto 2026-12-07]
- Il bollettino può non essere aggiornato ogni giorno: controllare sempre `data_emissione` prima di dire «oggi». [visto 2026-12-07]

## Che cosa non dice
Non dà il pericolo per valle o pendio, né dati di neve misurati. Non indica se l'emissione sia stagionale.

## Collegata a
`neve-altezza-stazioni-json`, `neve-stazioni-anagrafe-xml`; `aree.csv` (aree del bollettino).
