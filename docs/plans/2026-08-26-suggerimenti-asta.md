# Piano — Suggerimenti giocatori in asta

Issue: [mg-i-ant-mor/fishertiger#4](https://github.com/mg-i-ant-mor/fishertiger/issues/4)
Data: 2026-08-26

## Obiettivo

Mostrare, durante l'asta live, i migliori giocatori ancora disponibili per ruolo,
escludendo automaticamente quelli già assegnati.

## Premessa: il grosso esiste già

`evaluateOverview` (`web/src/simulation.worker.js:369-390`) calcola già, per ogni ruolo,
i migliori giocatori disponibili ordinati per valore e tagliati su `needs[role]`, con
costo stimato — poi scarta l'elenco e ne tiene solo la somma (`estimatedSpend`).

La feature è essenzialmente *smettere di scartarlo*.

Il pool `remaining` che il componente `Auction` passa al worker è già filtrato su
`state.assigned` (`web/src/main.jsx:1260`), quindi l'esclusione degli acquistati non
richiede codice nuovo.

## Decisioni prese

- **Collocazione**: pannello dentro la pagina "Asta live", non una voce di nav separata.
  `state.assigned` vive nel componente `Auction` (`main.jsx:1155`, useState + localStorage);
  una pagina autonoma richiederebbe di sollevare lo stato o rileggere il localStorage,
  con rischio di stato duplicato.
- **Quantità**: pari agli slot ancora aperti per ruolo (`needs[role]`), che è già
  esattamente ciò che il worker calcola. La lista si accorcia man mano che il reparto
  si riempie; a reparto completo è vuota.

## Modifiche

### 1. `web/src/simulation.worker.js`

In `evaluateOverview`, aggiungere `suggestions` a `plans[role]`: per ciascun giocatore di
`planned`, esporre id, nome, ruolo, squadra e `estimatedCost`. `planned` diventa un `.map`
su valori già calcolati, non un nuovo calcolo. Con `needs[role] === 0` la lista è vuota.

### 2. `web/src/main.jsx`

In `AuctionOverview` (riga 1105), sotto la `priority-grid`, rendere `plan.suggestions`
raggruppati per ruolo. Ogni riga:
- cliccabile per selezionare il giocatore → riuso di `selectPlayer`, da passare come prop;
- link alla scheda tramite `openPlayer`.

Nessun nuovo `useEffect`: il messaggio overview è già ripostato al worker a ogni cambio di
`state` (`main.jsx:1254-1264`), quindi dopo un'assegnazione la lista si aggiorna da sola.

### 3. `web/src/strategy.css`

Poche righe per la lista, riusando le classi ruolo esistenti.

## Test

Un caso in `web/tests/simulation.worker.test.js`: dato un pool in cui un giocatore è già
assegnato, `evaluateOverview(...).rolePlan[R].suggestions`
- non contiene il giocatore assegnato,
- ha lunghezza pari a `needs[R]`,
- è ordinato per valore decrescente.

Verifica: `cd web && npm test`

## Fuori scope

Nuova voce di nav, nuovo stato, nuovo endpoint API, nuovo modello di ranking.

## Dimensione stimata

~15 righe worker, ~30 JSX, ~15 CSS, ~20 test.
