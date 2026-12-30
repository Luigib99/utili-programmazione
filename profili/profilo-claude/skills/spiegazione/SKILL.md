---
name: spiegazione
description: Spiega passo per passo il piano o il codice appena proposto, indicando per ogni elemento se è un metodo esistente (libreria/framework) o una funzione del progetto.
argument-hint: "[passo o parte da spiegare, opzionale]"
disable-model-invocation: true
---

# SPIEGAZIONE

Argomento opzionale dell'utente: $ARGUMENTS

## Obiettivo

Spiegare l'ultimo piano o codice della conversazione, passo per passo, così l'utente:

1. sa **riusare** ciò che si implementa

2. capisce **esattamente cosa fa** ciò che si implementa

Se c'è un argomento (es. "passo 3"), spiega solo quello. Se manca, spiega tutto l'ultimo piano.

## Percorso

Una sezione `##` per ogni passo del piano, nello stesso ordine. In ogni passo:

1. **COSA FA**: una riga, la conclusione.

2. **CONCETTI**: i concetti che servono a capire il codice (es. stream, Promise, `async`), ognuno in 1-2 righe, prima del codice. Se non ce ne sono, la sezione non c'è.

3. **PEZZI**: il codice del passo, con il nome del file in grassetto, diviso in pezzi di circa 5-15 righe nell'ordine in cui è scritto. Per ogni pezzo:

   - sottotitolo `### PEZZO N: NOME` (nome max 3 parole)
   - riquadro con il codice reale
   - **RIGA PER RIGA**: ogni riga o gruppo di righe, cosa fa e perché è scritta così; nessuna riga saltata

4. **ELEMENTI**: per ogni funzione, oggetto o metodo usato, formato `- elemento = cosa fa davvero · riceve (tipo) → restituisce (tipo) · origine`. L'origine è una di quelle della tabella sotto.

5. **PERCHÉ QUI**: perché serve in questo punto e cosa si rompe senza.

## Origine degli elementi

Per OGNI funzione o metodo richiamato indica una sola di queste origini:

| Origine | Significato |
|---|---|
| NOSTRA | scritta nel progetto |
| LIBRERIA | pacchetto esterno (indica quale) |
| FRAMEWORK | React, browser, Node, ecc. |
| NUOVA | la creiamo in questo passo |

- Per le NOSTRE scrivi **file e riga** dove è definita, verificandola con Grep/Read.

- Per le LIBRERIA scrivi il nome del pacchetto, controllando gli import e `package.json`.

- Non indovinare mai l'origine: se non la trovi nel codice, dillo.

## Regole

- Segui il FORMATO RISPOSTE del CLAUDE.md globale (titoli `##`, `---` tra le sezioni, un'idea per riga, grassetto, flussi con frecce).

- Una idea per riga, ma senza accorciare saltando elementi o righe: ogni cosa deve capirsi senza conoscere già l'API.

- Le metafore (tubo, armadio) solo come aiuto in più, mai al posto della spiegazione vera.

- Prova del junior: se una frase si capisce solo conoscendo già quell'API, riscrivila.

- Se una cosa non è nel codice, dillo invece di inventarla.

- Se il piano contiene un'idea sbagliata, segnalala chiaramente.

- Non fare quiz all'utente.

- Sola lettura: non modificare file e non proporti di farlo.
