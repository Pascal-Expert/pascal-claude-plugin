# Pascal for Claude

Pascal reads the invoices, bank statements, contracts and accounting reports your company already has. This plugin
connects Claude to your company's data in Pascal and adds skills for the questions finance teams ask most often:

| Skill | Ask, for example |
|---|---|
| `cash-forecast` | "How much cash do we have, and which week of the forecast gets tight?" |
| `overdue-invoices` | "Which customers are more than 30 days overdue? Which bills fall due this month?" |
| `supplier-invoice-check` | "Did a supplier bill us twice or change its bank account?" |
| `monthly-results` | "How did revenue, costs and the operating result change compared with last year?" |
| `contract-terms` | "Which contracts expire this year, and what notice periods apply?" |
| `company-profile` | "Who are the shareholders and managing directors of our companies?" |

Answers come from your company's own data. Figures name the documents and reports they come from, with links to the
original files.

## What you need

- A Pascal account with access to the Claude connector. Your company's Pascal administrator grants it in Pascal
  (Users). Without an account Claude can connect, but sign-in ends without access to any data.
- Your company's data sources connected in Pascal, for example DATEV, KSeF, inFakt, wFirma, Fakturownia, bank
  accounts, Google Drive or SharePoint. A skill only answers from the sources your company uses; when a source is
  missing, Claude says which one.

## Install

In Claude, install Pascal from the plugin directory. In Claude Code you can also run:

```
/plugin install pascal --marketplace grzegorzpalmer/pascal-claude-plugin
```

## How it works

The plugin adds one remote connector, `https://mcp.pascal.expert/mcp` (the same server as the Pascal connector in
the Claude connector directory), and six skills written in plain text. It runs no local code and installs no
packages.

When you first use it, Claude opens Pascal's sign-in page. You sign in with your Pascal account and choose the
organization. Claude then sees only that organization, and only the data your Pascal role allows.

The connector is read-only. Its tools describe the available data, run read-only queries and search and read
documents. They cannot change anything in Pascal or in the systems connected to it, and they make no payments.

## Data and privacy

- Claude sends tool calls only to `mcp.pascal.expert`, run by Ondra sp. z o.o. (Pascal). The plugin sends nothing
  anywhere else.
- So that your company can see who accessed its data and when, Pascal records each tool call with its inputs (for
  example the database query or the search phrase), the result in shortened form, the time and the connecting
  application. Your company's administrators can view this record in Pascal; it is deleted after 180 days. Pascal
  does not receive your questions to Claude or Claude's answers.
- Personnel data is visible only to accounts that have the management role in Pascal.
- You can disconnect at any time in Pascal under Settings → Connected apps, or in Claude's settings.
- Privacy policy: <https://pascal.expert/app-privacy> · Terms: <https://pascal.expert/terms>

## Support

Write to <hello@pascal.expert> or use <https://pascal.expert/contact>. More about Pascal and Claude:
<https://pascal.expert/claude>.

## License

MIT. See [LICENSE](LICENSE).
