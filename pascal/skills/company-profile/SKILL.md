---
name: company-profile
description: Describe the user's companies and their business partners from Pascal - legal form, register number and court, founding date, shareholders, managing directors, tax numbers, name history - and check a Polish counterparty in the public registers (KRS, VAT whitelist). Use for questions such as "who are our shareholders", "when was the company founded", "is this supplier on the VAT whitelist", "Gesellschafter", "Geschäftsführer", "Handelsregister", "wspólnicy", "zarząd", "odpis KRS", "biała lista VAT".
---

# Company profile

Answer from the user's Pascal organisation through the Pascal connector. The connector is read-only.

## Steps

1. Call `describe_data()`, then `describe_data(domain='org')` for the user's own companies and
   `describe_data(domain='registry')` for public register data (KRS extracts and the Polish VAT whitelist) of the
   companies and their Polish counterparties.
2. **Own companies.** Query the entities, roles and identifiers views of the `org` domain: legal form, country,
   founding and registration dates, age, register number and court, shareholders with their shares, managing
   directors and authorised signatories, tax and VAT numbers, former names. Each fact carries its source.
3. **Counterparties.** For a Polish counterparty, query the `registry` domain: company data, share capital, board,
   filings, liquidation or insolvency entries, VAT status and the bank accounts on the VAT whitelist. Compare a
   supplier's bank account with the whitelist when the user asks about a payment.
4. If a fact is not there, check the gaps view of the domain before saying it is unknown.

## Answer

- A short profile per company: the facts asked for, each with its source (register extract, articles of
  association, annual accounts) and a link where there is one.
- For counterparties: register status, anything unusual (liquidation, insolvency, removal from the whitelist) and
  the date the register data was read.

## Rules

- Never give a register number, tax number, court or date that is not in the data. "It is not in the data" is a
  complete answer.
- Personal data of individuals in public registers can be masked by the register itself; do not try to fill it in.
- The data catalogue is written in Polish. Answer in the user's language.
