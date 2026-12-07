---
id: neve-stazioni-anagrafe-xml
titolo: Neve: anagrafe delle stazioni nivometriche e meteo di quota (XML)
tema: neve-valanghe
grandezze: altezza-neve
fonte: altro
indirizzo: https://meteo.arpa.veneto.it/meteo/dati_meteo/xml/stazioni_neve.xml
formato: XML, codifica dichiarata ISO-8859-1
copertura_spaziale: 38 stazioni: Belluno 29, Vicenza 7, Verona 2
chiave_territorio: comune (testo maiuscolo) e provincia (sigla)
coordinate: EPSG:4258 (dichiarato nell'intestazione); `X` = longitudine, `Y` = latitudine
copertura_temporale: anagrafica corrente
frequenza: da-verificare
ritardo: non applicabile
validazione: non applicabile (anagrafe)
licenza: CC BY 4.0 (dichiarata nel file, campo `LICENZA`)
citare_come: da-verificare
inventario: D008
pubblicabile: si
verifica: visto
verificato_il: 2026-12-07
---
## A che cosa serve
Dove sono le stazioni di neve e di quota; punto di partenza per cercare «la stazione più vicina» a una località di montagna.

## Come si legge
- Ogni `STAZIONE` ha `IDSTAZ`, `NOME`, `X`, `Y`, `QUOTA` (m), `TIPOSTAZ` (NIVO o METEO), `PROVINCIA`, `COMUNE`, `LINKSTAZ` (nome di un file per stazione), `ZONA`. [visto 2026-12-07]
- L'intestazione ha `ISTANTERUN`, `PERIODO` e `PROJECTION`. [visto 2026-12-07]

## Trappole
- `TIPOSTAZ` vale NIVO per 29 stazioni e METEO per 9: non tutte le stazioni dell'elenco sono nivometriche. [visto 2026-12-07]
- Il file non dice quali sensori ha ciascuna stazione. [visto 2026-12-07]
- Il testo delle note e il periodo dichiarato («orario solare») sono copiati da un'altra rete (idrografica) e non riguardano l'anagrafe: non citarli come condizioni d'uso della neve. [visto 2026-12-07]
- Il comune è in maiuscolo e non ha codice ISTAT: per il collegamento usare `comuni.csv` (colonna `nome_norm`). [visto 2026-12-07]

## Che cosa non dice
Non dice quali stazioni misurano la neve oggi (per questo: `neve-altezza-stazioni-json`).

## Collegata a
`neve-altezza-stazioni-json`; `punti.csv` (rete `nivo`).
