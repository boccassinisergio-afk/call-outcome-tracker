# Call Outcome Tracker - CS50P Week 4

**🇮🇹 Italiano | [🇬🇧 English](#english)**

Un programma Python per registrare e riportare l'esito delle chiamate al servizio clienti, tracciando vendite effettuate e problemi segnalati, con storage persistente tra le sessioni.

Costruito come progetto personale per rafforzare gli argomenti trattati nella Week 4 del CS50P di Harvard (Librerie, API, JSON).

---

## Funzionalità

- Registra le vendite effettuate durante ogni chiamata
- Registra uno o più problemi per chiamata
- I dati persistono in un file JSON locale, accessibile a fine giornata o nei giorni successivi
- Report giornaliero con un riepilogo di tutte le chiamate registrate

---

## Come eseguirlo

```bash
python call_outcome_tracker.py
```

## Menu

| Opzione | Azione |
|--------|--------|
| `1` | Registra una vendita |
| `2` | Inserisci uno o più problemi (digita `Exit` per tornare al menu principale) |
| `3` | Visualizza il report giornaliero |
| `4` | Esci |

---

## Tecnologie

- Python
- JSON (per lo storage locale persistente)

---

## Cosa ho imparato

- Leggere e scrivere file JSON con il modulo `json`
- Progettare un menu CLI interattivo
- Strutturare i dati per il reporting giornaliero su più sessioni

---

*Parte del mio percorso di apprendimento CS50P – [@boccassini_ai](https://x.com/boccassini_ai)*

<br><br>

---
---

<a name="english"></a>

# Call Outcome Tracker - CS50P Week 4

**[🇮🇹 Italiano](#call-outcome-tracker--cs50p-week-4) | 🇬🇧 English**

A Python program to record and report the outcome of customer service calls, tracking sales made and issues reported, with persistent storage across sessions.

Built as a personal project to reinforce the topics covered in Week 4 of Harvard's CS50P (Libraries, APIs, JSON).

---

## Features

- Log sales made during each call
- Log one or more issues per call
- Data persists in a local JSON file that is accessible at end of day or on subsequent days
- Daily report with a summary of all recorded calls

---

## How to run

```bash
python call_outcome_tracker.py
```

## Menu

| Option | Action |
|--------|--------|
| `1` | Record a sale |
| `2` | Enter one or more issues (type `Exit` to return to main menu) |
| `3` | View the daily report |
| `4` | Exit |

---

## Technologies

- Python
- JSON (for persistent local storage)

---

## What I learned

- Reading and writing JSON files with the `json` module
- Designing an interactive CLI menu
- Structuring data for daily reporting across multiple sessions

---

*Part of my CS50P learning journey – [@boccassini_ai](https://x.com/boccassini_ai)*