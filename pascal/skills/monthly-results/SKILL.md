---
name: monthly-results
description: Summarise the company's monthly and yearly results from Pascal - revenue, gross profit, costs, operating result and the change against the previous month or year - from accounting reports or, where there are none, from invoices. Use for questions such as "how was last month", "revenue this year versus last year", "where did costs go up", "BWA Vorjahresvergleich", "Umsatz", "wynik miesiąca", "przychody rok do roku".
---

# Monthly results

Answer from the user's Pascal organisation through the Pascal connector. The connector is read-only.

## Steps

1. Call `describe_data()`, then `describe_data(domain='panel,bwa,dokumenty')`. Add `susa` for account balances and
   `cost` for spending by category when the question needs them.
2. **Start from what Pascal shows.** The `panel` domain holds Pascal's Summary screen: the tiles for sales,
   finance, costs, liquidity, taxes and marketing, with the period compared. Use those figures when they answer
   the question.
3. **Accounting basis.** When the company has accounting reports (for example the German BWA), take revenue, gross
   profit, personnel costs, total costs and operating result per company and month from the `bwa` domain. A report
   replaced by a later version counts only in its latest version; the domain rules say how to pick it.
4. **Invoice basis.** Without accounting reports, use the monthly revenue and expense views of the `dokumenty`
   domain (revenue by customer, costs by supplier). Say that this is an invoice basis, not the books.
5. Compare like with like: the same months in both periods, and only months that have data in both.

## Answer

- A short table: the measure, this period, the comparison period, the change in amount and in percent, per
  company and currency.
- Two or three sentences on what drove the change (largest customers, cost categories or suppliers).
- The basis (accounting report or invoices), the last month with complete data, and the sources: select
  `drive_item_id` where the view has it; for aggregates name the report.

## Rules

- Never add amounts in different currencies together. Credit notes are negative; do not use ABS().
- Do not mix bases in one figure (an accounting report for one month and invoices for another).
- Internal transactions between the group's own companies are excluded by default; include them only when asked.
- The data catalogue is written in Polish. Answer in the user's language.
