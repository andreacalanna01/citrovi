🇬🇧 [English version](README.md)

# CiTrovi

**Un punto unico per cercare i servizi sanitari e sociosanitari di Catania e provincia, con fonti verificabili. E per il Comune, un'area di lavoro per tenerli aggiornati insieme agli enti.**

Progetto dimostrativo realizzato per il **GAIA Appathon 2026** (Catania) da Andrea Calanna e Stefano Fortezza, studenti di Web Developer AI presso ITS Steve Jobs Academy.

## Il problema

Le informazioni sui servizi sanitari sono sparse tra i siti di ASP, Comune, ospedali e università, hanno date diverse e spesso non dicono se il servizio è ancora attivo. Nel 2024 il 9,9% delle persone in Italia ha rinunciato a una prestazione sanitaria necessaria (fonte: ISTAT). Il Comune, intanto, non ha una vista aggregata dei bisogni né degli aggiornamenti da fare per primi.

## Cosa c'è nella demo

La demo è un'unica pagina HTML, senza server: si apre direttamente nel browser (`demo/index.html`).

- **Per il cittadino**: ricerca dei servizi, schede con fonte, data e stato, collegamento ai canali ufficiali, segnalazioni.
- **Per il Comune (Area Comune)**:
  - *Oggi*: le cose da fare adesso, con inviti e regole automatiche per solleciti e rinnovi.
  - *Verifiche*: elenco delle schede in ordine di priorità.
  - *Enti*: richiesta di conferma pronta per ogni ente, anteprima della pagina che l'ente vedrebbe dal suo link personale, conferma in blocco da file CSV.
  - *Segnalazioni*: le segnalazioni dei cittadini da prendere in carico.
  - *Registro e dati*: qualità dei dati, esportazioni in CSV e registro delle attività.
  - *Rapporto*: riepilogo stampabile per l'amministrazione.

**Importante:** nella demo i dati e le conferme sono di prova. Nulla viene salvato né inviato. Nel prodotto finito sarebbero previsti il salvataggio, gli accessi per ruolo e l'invio delle richieste via PEC.

## Il catalogo di partenza

102 schede in 33 categorie, da 41 fonti pubbliche e 10 enti (ricognizione del 27/11/2026). Oggi nessuna scheda è ancora confermata dall'ente: per questo il pilota previsto parte dalle schede prioritarie.

## Il ruolo di GAIA

Su GAIA Windmill è stato costruito e collaudato un workflow di controllo qualità per le proposte di modifica alle schede. Il controllo è solo formale (campi compilati, recapito scritto correttamente, dato effettivamente cambiato) e produce una di tre decisioni: `BLOCCA`, `NESSUNA_AZIONE`, `RICHIEDI_REVISIONE`. Il campo «pubblicabile» resta sempre falso: nessuna modifica va online senza che una persona la controlli. Il workflow è stato provato con dati sintetici, tre test su tre, e non è ancora collegato alla demo.

## Contenuto del repository

| Cartella | Contenuto |
|---|---|
| `demo/` | La demo (`index.html`) |
| `docs/` | Abstract, guida alle funzionalità, documento di progetto, Business Model Canvas, WBS (PDF ed Excel) |
| `pitch/` | Copione del pitch e documento con le domande di approfondimento |
| `esempi/` | Modulo di conferma per gli enti, vuoto e compilato con dati di esempio |

La presentazione e il video della demo non sono nel repository per il loro peso.

## Come provare la conferma in blocco

Apri la demo, vai in *Area Comune → Enti → Conferma in blocco* e carica `esempi/CiTrovi_esempio_modulo_ente_compilato.csv`. Vedrai l'anteprima delle modifiche prima di applicarle. In alternativa usa il pulsante «Prova con un file di esempio».

## Limiti e note

- Il progetto è una dimostrazione: non è un servizio attivo e non sostituisce i canali ufficiali (SovraCUP, ASP).
- Le ipotesi di sostenibilità economica non sono ancora validate.
- Nessun accordo con enti o amministrazioni è stato firmato.
- La verifica del nome «CiTrovi» come marchio, dominio e profili social non è stata ancora fatta.
- Le informazioni dei servizi provengono da pagine pubbliche e vanno sempre controllate sulla fonte indicata nella scheda.

## Autori

Andrea Calanna · Stefano Fortezza
