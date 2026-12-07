# Indice per tema e grandezza

Dalla parola con cui si chiede alla grandezza e alla scheda. Le parole comuni complete sono in
[`../tabelle/vocabolario.csv`](../tabelle/vocabolario.csv).

## Aria
| Si chiede | Grandezza | Schede |
|---|---|---|
| smog, polveri, aria cattiva | `pm10`, `pm2_5` | [stazioni](../risorse/aria-api-stazioni.md), [valori](../risorse/aria-api-valori.md), [ultimi giorni](../risorse/aria-file-json-ultimi-giorni.md), [dispenser](../risorse/aria-api-dispenser.md) |
| ozono | `o3` | stesse schede (valori: `aria-api-valori`) |
| biossido di azoto, CO, SO2 | `no2`, `co`, `so2` | [dispenser](../risorse/aria-api-dispenser.md) |
| benzene | `c6h6` | quali stazioni: [stazioni](../risorse/aria-api-stazioni.md) |
| dove sono le stazioni | | [stazioni](../risorse/aria-api-stazioni.md) e `punti.csv` (rete `aria`) |

## Acque di transizione, mare e lagune
| Si chiede | Grandezza | Schede |
|---|---|---|
| ossigeno nell'acqua, moria di pesci (delta del Po) | `ossigeno-disciolto` | [boe](../risorse/acque-transizione-boe-api.md) |
| ossigeno, clorofilla, salinità, temperatura nei campionamenti | `ossigeno-disciolto`, `clorofilla-a`, `salinita`, `temperatura-acqua` | [mare e lagune](../risorse/acque-mare-lagune-api.md) |

## Neve e valanghe
| Si chiede | Grandezza | Schede |
|---|---|---|
| pericolo valanghe | `pericolo-valanghe` | [bollettino](../risorse/neve-bollettino-xml.md) |
| quanta neve c'è | `altezza-neve` | [altezza all'ultima ora](../risorse/neve-altezza-stazioni-json.md), [anagrafe stazioni](../risorse/neve-stazioni-anagrafe-xml.md) |

Campi elettromagnetici, suolo, rumore, radioattività, pollini, meteo, idrologia e altri temi: non ancora coperti.
