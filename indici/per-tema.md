# Indice per tema e grandezza

Dalla parola con cui si chiede alla grandezza e alla scheda. Le parole comuni complete sono in
[`../tabelle/vocabolario.csv`](https://raw.githubusercontent.com/lucamenini/metacatalogo-arpav/main/tabelle/vocabolario.csv).

## Aria
| Si chiede | Grandezza | Schede |
|---|---|---|
| smog, polveri, aria cattiva | `pm10`, `pm2_5` | [stazioni](https://raw.githubusercontent.com/lucamenini/metacatalogo-arpav/main/risorse/aria-api-stazioni.md), [valori](https://raw.githubusercontent.com/lucamenini/metacatalogo-arpav/main/risorse/aria-api-valori.md), [ultimi giorni](https://raw.githubusercontent.com/lucamenini/metacatalogo-arpav/main/risorse/aria-file-json-ultimi-giorni.md), [dispenser](https://raw.githubusercontent.com/lucamenini/metacatalogo-arpav/main/risorse/aria-api-dispenser.md) |
| ozono | `o3` | stesse schede (valori: `aria-api-valori`) |
| biossido di azoto, CO, SO2 | `no2`, `co`, `so2` | [dispenser](https://raw.githubusercontent.com/lucamenini/metacatalogo-arpav/main/risorse/aria-api-dispenser.md) |
| benzene | `c6h6` | quali stazioni: [stazioni](https://raw.githubusercontent.com/lucamenini/metacatalogo-arpav/main/risorse/aria-api-stazioni.md) |
| dove sono le stazioni | | [stazioni](https://raw.githubusercontent.com/lucamenini/metacatalogo-arpav/main/risorse/aria-api-stazioni.md) e `punti.csv` (rete `aria`) |

## Acque di transizione, mare e lagune
| Si chiede | Grandezza | Schede |
|---|---|---|
| ossigeno nell'acqua, moria di pesci (delta del Po) | `ossigeno-disciolto` | [boe](https://raw.githubusercontent.com/lucamenini/metacatalogo-arpav/main/risorse/acque-transizione-boe-api.md) |
| ossigeno, clorofilla, salinità, temperatura nei campionamenti | `ossigeno-disciolto`, `clorofilla-a`, `salinita`, `temperatura-acqua` | [mare e lagune](https://raw.githubusercontent.com/lucamenini/metacatalogo-arpav/main/risorse/acque-mare-lagune-api.md) |

## Neve e valanghe
| Si chiede | Grandezza | Schede |
|---|---|---|
| pericolo valanghe | `pericolo-valanghe` | [bollettino](https://raw.githubusercontent.com/lucamenini/metacatalogo-arpav/main/risorse/neve-bollettino-xml.md) |
| quanta neve c'è | `altezza-neve` | [altezza all'ultima ora](https://raw.githubusercontent.com/lucamenini/metacatalogo-arpav/main/risorse/neve-altezza-stazioni-json.md), [anagrafe stazioni](https://raw.githubusercontent.com/lucamenini/metacatalogo-arpav/main/risorse/neve-stazioni-anagrafe-xml.md) |

Campi elettromagnetici, suolo, rumore, radioattività, pollini, meteo, idrologia e altri temi: non ancora coperti.
