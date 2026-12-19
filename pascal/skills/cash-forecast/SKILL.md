---
name: cash-forecast
description: Review the company's cash position and short-term cash forecast in Pascal - bank balances, expected inflows and outflows, the weekly forecast and the weeks where cash gets tight. Use for questions such as "how much cash do we have", "will money last until the end of next month", "which week gets tight", "Liquiditätsvorschau", "wie viel Geld haben wir", "prognoza płynności", "ile mamy na kontach".
---

# Cash position and forecast

Answer from the user's Pascal organisation through the Pascal connector. The connector is read-only.

## Steps

1. Call `describe_data()` for the index of data domains, then `describe_data(domain='panel,bank,cashflow')`.
   The domain sections list the views, their columns and the interpretation rules. Read them before writing SQL.
2. **Start from what Pascal shows.** The `panel` domain holds snapshots of Pascal's own screens, including the
   Cashflow forecast. If it is there, use those figures as the answer and do not compute a different forecast
   yourself. Say which date the snapshot is from.
3. **Current position.** From the `bank` domain take the latest balance of each bank account. Group by currency and
   give the date of each balance. A balance that is several days old is still the latest known one: say so.
4. **What comes next.** From the `cashflow` domain take the forecast weeks and the open items behind them
   (customer invoices to collect, bills to pay, loan instalments, entries the user added in Pascal).
5. Find the lowest point of the forecast: the week, the expected balance and the two or three items that drive it.
6. If the user asks "what if" (a customer pays late, a large purchase), describe the effect on the forecast weeks,
   but label it as your own calculation, not Pascal's forecast.

## Answer

- Today's balance per account and currency, the as-of date, the lowest forecast week and what drives it.
- The largest expected inflows and outflows in the next four weeks, each with its counterparty and due date.
- A short line on what the forecast assumes, for example how it treats overdue invoices.
- Sources: name the files or the Pascal screen behind every figure. Select `drive_item_id` in `query_data` and
  the tool adds links to the source documents. When a view is an aggregate without documents, say so.

## Rules

- Never add amounts in different currencies together.
- Do not use the general documents register for totals; use the views the domain description names for amounts.
- If the bank or cashflow domain is missing or empty, the company has not connected that source yet. Check the
  data gaps the `dokumenty` domain describes and say which source is missing instead of guessing a balance.
- If figures you expect are missing, call `access_diagnostics` to see which access level the connection uses.
- The data catalogue is written in Polish. Answer in the user's language.
