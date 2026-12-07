# Che cosa non c'è, e dove cercare

Il dettaglio di ogni voce, con livello di verifica e data, è in [`../tabelle/assenze.csv`](https://raw.githubusercontent.com/lucamenini/metacatalogo-arpav/main/tabelle/assenze.csv).
Una voce segnata `da-verificare` va letta come «non è stato trovato», non come «non esiste».

## Non pubblicato (come richiesto)
- A001 · Neve e valanghe come dataset del catalogo open data: ricerca «neve» senza risultati; i dati sono nei file XML
  e JSON (schede `neve-*`).
- A004 · Previsioni dell'aria (PM10, ozono) in KML: 404 il 2026-12-04.
- A005 · Elenco dei comuni di ciascuna zona dell'aria.
- A008 · Nome, comune e provincia dei punti di mare e lagune nell'elenco dei punti (compaiono solo nei dati).

## Non per quel luogo o periodo
- A002 · Bollettino valanghe per singola valle o pendio: solo Dolomiti e Prealpi.
- A003 · Serie storiche di altezza neve da questi file.
- A006 · Serie orarie multi-anno dalle API di lettura recente dell'aria.
- A007 · Boe in continuo per la laguna di Venezia: nell'elenco compaiono 9 boe, tutte del delta del Po.

## Altro ente
- A011 · PFAS nell'acqua del rubinetto: competenza del gestore del servizio idrico e dell'ULSS (da verificare).
- A012 · Dati fuori dal Veneto (altre regioni, province autonome: per esempio la Val Gardena è in Alto Adige): non sono dati ARPAV e il bollettino valanghe
  ARPAV non vale per quei luoghi; per l'Alto Adige l'ente competente è la Provincia autonoma di Bolzano (nome dell'ente, non verificato: serve solo per cercare).

Rimandi ammessi: Regione del Veneto, Province, ISPRA, dati.veneto.it. Per tutto ciò che non è qui, il tema non è
ancora coperto dal metacatalogo: dirlo alla persona.
