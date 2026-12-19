---
name: overdue-invoices
description: List overdue and upcoming receivables and payables from Pascal - which customers owe money and for how long, which supplier bills fall due soon, aging buckets and the largest debtors and creditors. Use for questions such as "who owes us money", "which invoices are more than 30 days overdue", "what do we have to pay this month", "offene Posten", "überfällige Rechnungen", "należności przeterminowane", "komu musimy zapłacić".
---

# Overdue invoices: receivables and payables

Answer from the user's Pascal organisation through the Pascal connector. The connector is read-only and cannot send
reminders or make payments; it can prepare a list the user acts on.

## Steps

1. Call `describe_data()`, then `describe_data(domain='opos')`. Open items come from the best source the company
   has: the accounting system's open-items report, the ledger, or an estimate from invoices and bank transfers.
   Every row says which source it is based on. Read the domain rules before writing SQL.
2. Decide the side: receivables (customers owe us) or payables (we owe suppliers). If the user does not say, show
   both, receivables first.
3. Take the open invoices on the latest report date. Overdue means past the due date on that date; count days from
   the due date, not from the report's own day counter.
4. Group into aging buckets (not yet due, 1-30, 31-60, 61-90, over 90 days) per company and currency.
5. List the largest open items: counterparty, invoice number, invoice date, due date, days overdue, open amount.

## Answer

- Totals per bucket, company and currency, with the report date.
- The top counterparties by overdue amount. For receivables over 90 days, say that they may need a decision
  (reminder, collection or write-off) rather than counting on them in the cash plan.
- If the user wants reminders: a table per customer with the invoices to mention. Do not claim anything was sent.
- Sources: select `drive_item_id` where the view has it so the tool links the invoices; otherwise name the report.

## Rules

- Each open-items report is a snapshot of one day. Never add amounts from different report dates together.
- Never add amounts in different currencies together. Credit notes are negative; do not use ABS().
- Payables are shown as negative amounts in some views; state amounts as "we owe" or "owed to us" in words.
- If the domain is empty, say that no open-items source is connected yet and which ones Pascal supports
  (accounting reports such as DATEV OPOS, accounting programs, bank statements).
- The data catalogue is written in Polish. Answer in the user's language.
