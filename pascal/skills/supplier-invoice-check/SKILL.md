---
name: supplier-invoice-check
description: Check supplier invoices and payments in Pascal for things worth a second look - the same invoice billed twice, a changed bank account, a double payment, a price increase, a new surcharge - and check one specific invoice against the supplier's history. Use for questions such as "did anyone bill us twice", "has a supplier changed its bank account", "is this invoice correct", "Doppelrechnung", "Kontowechsel Lieferant", "podwójna faktura", "czy dostawca zmienił konto".
---

# Supplier invoice check

Answer from the user's Pascal organisation through the Pascal connector. The connector is read-only.

## Steps

1. Call `describe_data()`, then `describe_data(domain='anomaly,dokumenty')`.
2. **Findings Pascal already made.** The `anomaly` domain holds the findings of Pascal's rules, which compare each
   purchase invoice and payment with the supplier's history: new bank account, possible duplicate under another
   number, double payment, price increase, new surcharge, missing order. Take the open findings (no decision yet),
   newest first, with supplier, amount, date and the rule that raised them.
3. **One specific invoice.** Find it with `find_documents` (invoice number, supplier name or a phrase) or by
   number in the invoices view of the `dokumenty` domain. Then compare it with the same supplier's earlier
   invoices: amounts, unit prices, bank account, payment terms, invoice numbering.
4. Check the invoice's validation status as the domain describes it: for example `invalid` means the line items or
   VAT do not add up, `needs_review` means the reader flagged a doubt.

## Answer

- Open findings grouped by type, each with supplier, invoice number, amount and a link to the document.
- For a single invoice: what matches the supplier's history, what differs, and what the user should verify
  (for example call the supplier on a known phone number before paying to a new bank account).
- A finding is a reason to check, not proof of fraud or error. Say so, and say when the user already decided on it
  in Pascal.

## Rules

- Never invent an invoice number, bank account or amount that is not in the data. Quote them from the query result.
- Never add amounts in different currencies together. Credit notes are negative; do not use ABS().
- For totals use the invoices and monthly expense views, not the general documents register.
- The data catalogue is written in Polish. Answer in the user's language.
