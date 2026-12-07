# Indice per luogo

## Come passare da un luogo ai punti di misura
1. **Normalizzare il nome**: minuscolo, senza accenti, spazi, apostrofi e trattini (`Chies d'Alpago` → `chiesdalpago`) e
   cercarlo nella colonna `nome_norm` di [`comuni.csv`](https://raw.githubusercontent.com/lucamenini/metacatalogo-arpav/main/tabelle/comuni.csv): dà codice ISTAT, nome corretto e
   provincia (560 comuni). Una località o una frazione (es. Arabba) non è nell'elenco: serve il comune; se non lo si
   conosce con certezza, chiederlo alla persona.
2. **Cercare i punti del comune** in [`punti.csv`](https://raw.githubusercontent.com/lucamenini/metacatalogo-arpav/main/tabelle/punti.csv) (colonna `istat`). Cercare anche per **nome**
   del punto (colonna `nome`): le boe e molte stazioni portano il nome della località.
3. **Se non ce ne sono**, cercare i più vicini per coordinate (`lat`, `lon` in gradi). Dichiarare sempre che la
   stazione è in un altro comune e a che distanza. In questa versione `comuni.csv` non ha coordinate: usare quelle del
   luogo date dalla persona o ricavate da una fonte citata.
4. Aprire la scheda indicata nella colonna `risorsa` e leggere i dati.
5. Un punto non descrive tutto il territorio: dirlo.

## Reti e chiave di territorio
| Rete (`punti.csv`) | Punti | Chiave del territorio nella fonte | Coordinate della fonte | Scheda |
|---|---|---|---|---|
| `aria` | 44 | comune e provincia nell'elenco georiferito | gradi e Gauss-Boaga insieme | [aria-api-stazioni](https://raw.githubusercontent.com/lucamenini/metacatalogo-arpav/main/risorse/aria-api-stazioni.md) |
| `nivo` | 39 | comune e provincia nell'anagrafe XML (38 su 39) | gradi (EPSG:4258) | [neve-stazioni-anagrafe-xml](https://raw.githubusercontent.com/lucamenini/metacatalogo-arpav/main/risorse/neve-stazioni-anagrafe-xml.md) |
| `boe-delta` | 9 | solo coordinate e nome | gradi | [acque-transizione-boe-api](https://raw.githubusercontent.com/lucamenini/metacatalogo-arpav/main/risorse/acque-transizione-boe-api.md) |
| `mare-lagune` | 133 | solo coordinate; il comune compare nei dati di prelievo | gradi | [acque-mare-lagune-api](https://raw.githubusercontent.com/lucamenini/metacatalogo-arpav/main/risorse/acque-mare-lagune-api.md) |

## Trappole sui luoghi
- Il nome del comune può non essere nell'elenco: «Pieve d'Alpago» (fonte aria) contro «Alpago» (elenco comuni).
- Coordinate: le fonti usano gradi e Gauss-Boaga; in `stats.json` dell'aria i campi `lat` e `lon` sono coordinate piane
  con i nomi scambiati.
- Il campo `provincia` può essere sigla (BL) o nome (Belluno).

## Aree non puntuali
Zone dell'aria e aree del bollettino valanghe: [`aree.csv`](https://raw.githubusercontent.com/lucamenini/metacatalogo-arpav/main/tabelle/aree.csv). L'elenco dei comuni di ogni area
non è ancora stato ottenuto.
