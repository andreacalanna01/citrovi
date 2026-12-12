🇮🇹 [Versione italiana](README.it.md)

# CiTrovi

**A single place to find health and social-care services in Catania and its province, with verifiable sources. And for the municipality, a workspace to keep them up to date together with the organisations that run them.**

A demonstration project built for **GAIA Appathon 2026** (Catania) by Andrea Calanna and Stefano Fortezza, Web Developer AI students at ITS Steve Jobs Academy.

> **Language note:** the demo and the project documents are in Italian, because the service is designed for the citizens of Catania. This README is in English for readers who do not speak Italian.

## The problem

Information about health services is scattered across the websites of the local health authority (ASP), the municipality, hospitals and the university. It is dated differently from one source to the next and often does not say whether a service is still active. In 2024, 9.9% of people in Italy gave up a medical service they needed (source: ISTAT). The municipality, meanwhile, has no aggregated view of people's needs, nor of which information should be updated first.

## What the demo does

The demo is a single HTML page with no server: open `demo/index.html` in a browser.

- **For citizens**: search for services, cards showing source, date and status, links to the official booking channels, and a way to report problems.
- **For the municipality ("Area Comune")**:
  - *Today*: what needs doing now, with invitations and automatic rules for reminders and renewals.
  - *Checks*: the list of cards, ordered by priority.
  - *Organisations*: a ready-made confirmation request for each organisation, a preview of the page the organisation would see from its personal link, and bulk confirmation from a CSV file.
  - *Reports*: citizens' reports to take charge of.
  - *Log and data*: data-quality indicators, CSV exports and an activity log.
  - *Report*: a printable summary for the administration.

**Important:** all data and confirmations in the demo are test data. Nothing is saved or sent. A real product would add persistent storage, role-based access and sending requests by certified e-mail (PEC).

## The starting catalogue

102 service cards in 33 categories, drawn from 41 public sources and 10 organisations (survey of 27 November 2026). No card has yet been confirmed by its organisation, which is why the planned pilot starts with the priority cards.

## The role of GAIA

A quality-control workflow was built and tested on GAIA Windmill for proposed edits to a card. The check is purely formal (required fields filled in, contact details well formed, value actually changed) and returns one of three decisions: `BLOCCA` (block), `NESSUNA_AZIONE` (no action) or `RICHIEDI_REVISIONE` (request human review). The "publishable" flag always stays false: no change goes online without a person reviewing it. The workflow was tried with synthetic data, three tests out of three, and is not yet connected to the demo.

## Repository contents

| Folder | Contents |
|---|---|
| `demo/` | The demo (`index.html`) |
| `docs/` | Abstract, feature guide, project document, Business Model Canvas, work breakdown structure (PDF and Excel) |
| `pitch/` | Pitch script and a document with likely follow-up questions |
| `esempi/` | The confirmation form for organisations, empty and filled in with sample data |

The slide deck and the demo video are not in the repository because of their size.

## Trying the bulk confirmation

Open the demo, go to *Area Comune → Enti → Conferma in blocco* and upload `esempi/CiTrovi_esempio_modulo_ente_compilato.csv`. You will see a preview of the changes before applying them. Alternatively, use the button "Prova con un file di esempio".

## Limits and notes

- This is a demonstration: it is not a live service and does not replace the official channels (SovraCUP, ASP).
- The financial-sustainability assumptions have not yet been validated.
- No agreement with any organisation or administration has been signed.
- The name "CiTrovi" has not yet been checked as a trademark, domain or social-media handle.
- Service information comes from public pages and should always be checked against the source indicated on each card.

## Authors

Andrea Calanna · Stefano Fortezza
