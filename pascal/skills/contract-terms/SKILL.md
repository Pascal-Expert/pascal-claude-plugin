---
name: contract-terms
description: Find what the company's contracts say in Pascal - parties, term and expiry, notice periods, contractual penalties, price indexation and other clauses - and list contracts that expire or must be cancelled soon. Use for questions such as "which contracts expire this year", "what is the notice period with X", "where are the penalty clauses", "Kündigungsfrist", "Vertragsstrafe", "okres wypowiedzenia", "kiedy wygasa umowa".
---

# Contract terms

Answer from the user's Pascal organisation through the Pascal connector. The connector is read-only.

## Steps

1. Call `describe_data()`, then `describe_data(domain='contract')`. The `contract` domain holds the terms Pascal
   read from the contracts: parties, type, start and end, renewal, notice period, penalties, indexation.
2. For "what expires" or "what must be cancelled by when", query the expiry and terms views and compute the last
   day for notice from the end date and the notice period.
3. For a specific clause, call `find_passages` with the phrase. It returns the matching section of each contract
   with its heading, the file name and a link. Use `read_document` to read on from a passage when the context
   matters.
4. **Search in several languages.** Contracts may be in German, English, Polish or other languages. If a phrase
   finds nothing, repeat it in the other languages (notice period = Kündigungsfrist = okres wypowiedzenia;
   penalty = Vertragsstrafe = kara umowna; lease = Miete = najem). For Polish add an asterisk to search by word
   stem (`wypowiedz*`). No result in one language is not proof that the clause is missing.

## Answer

- For lists: contract, counterparty, end date, notice period, last day to give notice, with a link to each file.
- For clauses: quote the relevant sentence, with file name, section and link.
- Say when a term could not be read from the contract (for example an indefinite term or a missing end date).
- Explain what the contract says; do not give legal advice on how to act.

## Rules

- Never state a date, amount, party or clause that is not in the documents. Every statement carries its source.
- Read only the documents the question needs; a full contract is long.
- The data catalogue is written in Polish. Answer in the user's language.
