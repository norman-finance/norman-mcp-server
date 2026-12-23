<div align="center">
   <a href="https://norman.finance/?utm_source=mcp_server">
      <img width="112" height="112" src="assets/norman.png" alt="Norman" />
   </a>
   <h1>Norman MCP Server</h1>
   <p>Invoicing, full accounting, year-end preparation and taxes for freelancers<br/>and small businesses in the EU, including Germany and Poland.</p>
   <p>
      <img src="https://img.shields.io/badge/Protocol-MCP-black?style=flat-square" alt="MCP" />
      <img src="https://img.shields.io/badge/Transport-Streamable_HTTP-black?style=flat-square" alt="Streamable HTTP" />
      <img src="https://img.shields.io/badge/Auth-OAuth_2.1-black?style=flat-square" alt="OAuth 2.1" />
      <img src="https://img.shields.io/badge/License-MIT-black?style=flat-square" alt="MIT" />
   </p>
   <code>https://mcp.norman.finance/mcp</code>
</div>

<p align="center">
   <a href="#what-you-can-do">Capabilities</a> ·
   <a href="#get-started">Connect</a> ·
   <a href="#tools">Tools</a> ·
   <a href="#germany-accounting-vat-and-year-end">Germany</a> ·
   <a href="#poland-kpir-full-books-and-jpk">Poland</a> ·
   <a href="#documentation">Documentation</a>
</p>

Connect Norman Finance to your AI assistant to create invoices, organize receipts,
reconcile transactions, keep your books up to date and prepare tax returns.
Work from the same company records you use in the Norman app.

Use the remote MCP connection with Claude, ChatGPT, Gemini CLI, Grok, Perplexity,
Mistral Vibe, Microsoft Copilot Studio, Cursor and other compatible clients.
[Client setup instructions](docs/connecting.md) distinguish directory installs,
extensions and custom connections.

## See Norman in action

https://github.com/user-attachments/assets/10718781-34f2-4640-9253-be4c82de6159

[Watch the full Norman demo](https://github.com/user-attachments/assets/10718781-34f2-4640-9253-be4c82de6159) ·
[Explore workflow examples](docs/gallery.md) ·
[Watch the Poland introduction](#poland-kpir-full-books-and-jpk)

## What you can do

[Calculator and form workflows](docs/calculators-and-forms.md) cover public estimates and Polish PDF/DOCX preparation, with deployment prerequisites.

| Workflow | Ask Norman to help you |
| :-- | :-- |
| **Invoicing** | Create and send invoices, quotes and recurring invoices. Use your branding, product catalog, VAT codes, discounts and service dates. |
| **Bookkeeping** | Organize receipts, categorize and verify transactions, match documents and reconcile your books. |
| **Full accounting** | Inspect accounts, journal entries, balances and reports. Follow a figure back to its source documents. |
| **VAT and taxes** | Calculate and review VAT, prepare returns and submit supported German returns after explicit confirmation. Review Polish registers, estimates and existing filing status. |
| **Year-end preparation** | Review balances, prepare a German annual-close workspace and closing adjustments, or inspect existing Polish financial statements. |
| **Clients and reminders** | Manage clients, track invoice delivery and prepare or send payment reminders when requested. |
| **Automation** | Preview bookkeeping rules, start month-end or reconciliation workflows, answer their questions and schedule recurring work. |

### Try asking

- "Create a draft invoice for consulting and use my saved company branding."
- "Which transactions are missing a receipt?"
- "What did we spend on software this quarter?"
- "Review my books and tell me what still needs attention before year-end."
- "Prepare my German VAT return preview. Do not submit it yet."
- "Show my Polish company's JPK register and explain excluded operations."

<a id="-get-started"></a>

## Get started

[Connect in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6981ec32565481919b1c5a1627b1e330) · [Connect in Claude](https://claude.ai/directory/connectors/norman-finance) · [Anleitung auf Deutsch](https://norman.finance/de/mcp?utm_source=github&utm_medium=referral&utm_campaign=mcp_setup#ask) · [Instrukcja po polsku](https://norman.finance/pl/mcp?utm_source=github&utm_medium=referral&utm_campaign=mcp_setup#ask)

**Try an estimate without an account.** [Norman Tax Calculators](docs/calculators-and-forms.md) is a separate public MCP endpoint for hypothetical examples. [Import five n8n workflows](docs/n8n/README.md) or [try a month-end review with synthetic data](docs/month-end-demo/README.md).

1. [Create a Norman account](https://app.norman.finance/sign-up?utm_source=mcp_server), or use your existing one.
2. Add Norman in your AI client's directory or as a remote HTTP MCP server:
   `https://mcp.norman.finance/mcp`.
3. Complete Norman OAuth, then confirm the company you want to work with.

For clients that use the [Claude Code configuration format](.mcp.json), add Norman as a remote HTTP server.

```json
{
  "mcpServers": {
    "norman-finance": {
      "type": "http",
      "url": "https://mcp.norman.finance/mcp"
    }
  }
}
```

**Using Claude Code?**

```bash
/plugin marketplace add norman-finance/norman-mcp-server
/plugin install norman-finance@norman-finance
```

[All setup guides](docs/connecting.md): Claude Connectors, Claude Code, ChatGPT,
Gemini CLI, Perplexity, Grok, Mistral Vibe, Microsoft Copilot Studio, Cursor, Replit,
OpenClaw, n8n and other MCP clients.

Your company is the accounting context, not the language of the conversation.
Use `list_companies` and `switch_company` to change it; `company://current`
identifies its country, currency, legal form and chart of accounts.

## Tools

Start with a read-only check after connecting your Norman account. For example, a payment
without a linked receipt may already have a matching invoice in the document archive.

- `get_company_details` — Confirm which company and country you are reviewing.
- `search_transactions` — Find payments without a linked receipt using `no_receipt=true`.
- `list_attachments` — Search saved purchase invoices and receipts for a match.
- `list_invoices` — Review sales invoices issued to customers.
- `validate_ledger_datev_export` — Check a German GmbH or UG ledger before a DATEV export.
- `get_ksef_status` — Check a Polish company’s KSeF connection and last invoice retrieval.
- `list_tax_reports` — Find an existing report for the period you want to review.
- `get_polish_jpk_register` — Inspect sales, purchases and exclusions in a Polish JPK register.

[Browse all tools and their access levels](docs/tools.md) ·
[Try the missing invoice example with fictional data](docs/month-end-demo/README.md)

## Market-specific capabilities

One connection supports both Germany and Poland. The workflows differ by jurisdiction:

| | Germany | Poland |
| :-- | :-- | :-- |
| **Bookkeeping** | SKR03/SKR04, transactions and Ledger | KPiR for JDG; full books for sp. z o.o. |
| **VAT and tax review** | Finanzamt previews, VAT and annual reports | JPK registers, PIT/ZUS or CIT estimates |
| **Year-end** | Draft annual close, closing adjustments and workbook review | Review already prepared statements, notes and XML issues |
| **Accountant handoff** | DATEV EXTF exports and preflight checks | General, Optima and EPP export compatibility previews |
| **Filing through MCP** | Supported returns after preview and explicit confirmation | A JDG's JPK_V7 after explicit confirmation, a client's JPK_V7 signed by its accountant; filing status and UPO checks |

## Germany: accounting, VAT and year-end

Keep day-to-day bookkeeping and full GmbH/UG accounting connected to the same AI
workflow. Review SKR03/SKR04 accounts, reconcile transactions, calculate VAT and
prepare supported VAT and annual tax returns.

For year-end, create a **Draft annual-close workspace**, review the workbook and
post closing adjustments. Preparing that workspace does not lock the year or
submit a return. Tax submission is a separate, explicitly confirmed action.

German invoice workflows also support **ZUGFeRD**, **XRechnung**, cancellations
(**Stornorechnung**), corrections (**Rechnungskorrektur**) and delivery notes
(**Lieferschein**).

Additional workflows include German GmbH/UG payroll and company-formation
preparation. Payroll tools cover adding people, bonuses, hourly pay, company cars and
benefits in kind, calculation, approval, payslips, the Brutto- and Nettoverprobung of
the ledger and supported Lohnsteuer-Anmeldung filing; sensitive employee identifiers
are never read back into the chat.
Formation tools prepare draft documents and a notary handoff, not a legal incorporation
by chat. [Detailed workflows](docs/tool-workflows.md).

### DATEV MCP support: EXTF, SKR03 and SKR04

Prepare a **DATEV EXTF Buchungsstapel** with **SKR03 or SKR04** for your tax advisor
(**Steuerberater**), with linked documents when requested. The complete GmbH/UG
Ledger export includes opening balances, manual entries, payroll, depreciation
and closing postings.

- `trigger_datev_export`: prepare the export and download package.
- `validate_ledger_datev_export`: check structure, source coverage and documents before handoff.
- `get_datev_changes_since_handoff`: list the bookings added, changed or left out since the advisor's last file of each period.
- `read_datev_file`: inspect an **EXTF/DTVF** file without importing postings into your books.
- `preview_datev_batch_import` / `apply_datev_batch_import`: import the booking batches of an online
  shop or ERP tool (pathway, JTL-Wawi and similar) into the GmbH/UG ledger, **OSS** sales included;
  `set_datev_batch_vat_rates`, `list_datev_batch_imports` and `delete_datev_batch_import` complete it.
- `request_datev_file_upload`: an in-chat panel for the batch files (CSV, TXT or ZIP). It books
  nothing and hands each file to the two tools above.

Try: "Check the full GmbH Ledger export before I give it to my accountant."

[DATEV details and API requirements](docs/tool-workflows.md#datev-files-and-complete-ledger-exports).
Validation is a handoff check, not certification of tax correctness or DATEV import acceptance.

## Poland: KPiR, full books and JPK

### Cześć, Polsko

https://github.com/user-attachments/assets/aea417ad-64aa-4623-896f-ff8dc4559d4a

**[Watch the Poland film](docs/assets/poland-en-pl-subtitles.mp4)** · 24 seconds ·
English on-screen text with Polish subtitles built into the video.

This is a product introduction, not a recording of MCP tool calls.
The [Polish landing page](https://norman.finance/pl/mcp) and
[English landing page](https://norman.finance/pl/en/mcp) introduce the connection
in each language.

### What the Polish tools cover

- **JDG / KPiR:** review monthly or annual tax books and explain why an operation
  is included or excluded.
- **Sp. z o.o. / full books:** inspect the journal, chart of accounts, account
  sheets and trial balance; add an analytic account (245-1 under 245) that the
  statements place under its template account; review prepared financial
  statements and their notes.
- **Payroll (sp. z o.o. and JDG):** people and contracts (umowa o pracę, zlecenie, dzieło,
  powołanie), the month's payout list with approval and correction, payslips and
  payments, and the ZUS KEDU file (DRA, RCA, RSA), ZUS registrations, the RUD import
  and PIT-11, PIT-4R and PIT-8AR as files the owner sends in Płatnik, PUE ZUS or
  e-Deklaracje.
- **VAT / JPK_V7:** compare sales, purchases, totals and exclusions with source operations.
- **Tax estimates and status:** review PIT/ZUS or CIT estimates, existing JPK/PIT
  filing status and UPO availability.
- **Invoices, receipts and assets:** use shared tools with Polish VAT codes,
  document currencies and depreciation inputs; create proforma quotes and record
  incoming bills in their original currency. Search receipts by supplier and date.
- **Ryczałt settings:** propose a revenue category's rate for the owner to review
  and apply in Norman. The assistant does not change tax settings directly.
- **Import review and routines:** inspect CSV import batches, preview an exact
  batch rollback, and confirm or dismiss detected routines. A rollback requires
  the user's approval and the preview token; confirming a routine does not send invoices.
- **Accountant handoff:** preview General, Optima or EPP compatibility and review blockers.

Try asking:

- "Pokaż KPiR mojej JDG za wrzesień i wyjaśnij pominięte koszty."
- "Pokaż zestawienie obrotów i sald mojej spółki za trzeci kwartał."
- "Sprawdź rejestr JPK_V7: sprzedaż, zakupy i pominięte operacje."
- "Sprawdź status wysyłki JPK i dostępność UPO. Niczego nie wysyłaj."
- "Otwórz listę płac za grudzień, pokaż netto i koszt pracodawcy, a po akceptacji przygotuj plik ZUS."

The Polish MCP tools send nothing to ZUS or e-Deklaracje (payroll files are downloaded
and sent by the owner), sign or submit nothing to KRS, and do not generate or close
annual statements. The JPK_V7 is the one return they can send, after explicit
confirmation: a JDG's own, or a client's that its accountant signed. A JDG's annual PIT
and a company's CIT-8 are sent in the Norman app. An XML download is not an acceptance
receipt or UPO.

[Polish tool guide, arguments and examples](docs/polish-accounting.md) ·
[Start with a Polish company](https://app.norman.finance/sign-up?country=PL&lang=pl&utm_source=mcp_server)

## Interactive UI inside your AI assistant

MCP Apps-compatible hosts can show focused accounting workspaces inside the conversation:

| Workspace | What you can review |
| :-- | :-- |
| **Norman Inbox** | Balances, bookkeeping tasks, blocked workflows and pending approvals |
| **Document Review** | Uploaded invoices, receipts and missing transaction matches |
| **Reconciliation Cockpit** | Missing documents, categories and bookkeeping issues |
| **German Ledger Explorer** | SKR accounts, balances and linked postings |
| **German Tax Preview & Submission** | Finanzamt test PDF, tax lines and readiness checks before a separate confirmed filing |

Clients without MCP Apps support receive structured or text results.
Polish accounting uses the [dedicated structured tools](docs/polish-accounting.md);
the German workspaces do not imply equivalent Polish filing functionality.

## Skills

To check a month of expenses, install just the [missing invoice skill](skills/find-missing-invoices/SKILL.md) in a Codex project.

```sh
npx skills add norman-finance/norman-mcp-server --skill find-missing-invoices --agent codex --project
```

Connect Norman separately to read company data. [See the local MCP test](docs/month-end-demo/README.md#checking-the-archive) where three invoices were already on file.


Ready-to-use skills compatible with **Claude Code**, **OpenClaw**, and the [Agent Skills](https://agentskills.io) standard.

| Skill | What it does |
|:--|:--|
| [`find-missing-invoices`](skills/find-missing-invoices/SKILL.md) | Separate missing receipts from documents already in Norman |
| [`german-vat-readiness`](skills/german-vat-readiness/SKILL.md) | Review German VAT evidence before ELSTER |
| [`datev-export-check`](skills/datev-export-check/SKILL.md) | Validate a DATEV handoff without creating a file |
| [`polish-jpk-readiness`](skills/polish-jpk-readiness/SKILL.md) | Review JPK exclusions and existing UPO evidence |
| [`ksef-invoice-review`](skills/ksef-invoice-review/SKILL.md) | Check the last KSeF pull and incoming invoices |
| [`year-end-accounting-check`](skills/year-end-accounting-check/SKILL.md) | Identify gaps before the German year-end close |
| `financial-overview` | Full dashboard : balance, transactions, invoices, and tax status |
| `create-invoice` | Step-by-step invoice creation and sending |
| `manage-clients` | List, create and update clients, find duplicates and merge them |
| `manage-vendors` | List and update vendors, find duplicates and merge them |
| `manage-products` | List, create, update, and archive catalog products; fill invoice lines from them |
| `inventory` | Stock of goods from purchases and sales, its value, and the year-end stock count (Inventur, spis z natury) |
| `tax-report` | German reports: review, preview, and file with the Finanzamt |
| `run-payroll-month` | German payroll : changes, calculation, approval, social insurance, payment, and Lohnsteuer-Anmeldung |
| `pl-payroll-month` | Polish payroll (sp. z o.o. and JDG): contracts, the payout list, approval, payslips, the ZUS KEDU file, ZUS registrations, RUD and PIT-11/PIT-4R/PIT-8AR files |
| `categorize-transactions` | Categorize and verify bank transactions |
| `find-receipts` | Find missing receipts from Gmail or email and attach them |
| `overdue-reminders` | Identify overdue invoices and send payment reminders |
| `expense-report` | Expense breakdown by category, top vendors, and trends |
| `tax-deduction-finder` | Scan transactions for missed deductions and suggest fixes |
| `monthly-reconciliation` | Full monthly close : transactions, invoices, receipts, and taxes |
| `run-workflow` | Start a Norman workflow, answer its questions, and schedule it to run by itself |
| `company-incorporation` | Found a German GmbH/UG : data, documents, name check, and notary hand-off |
| `pay-bills` | Record supplier invoices as bills, see what is due, pay once approved: one bill or a payment run (bank page in Germany, bank file in Poland) |
| `approve-bills` | Approve or reject the bills waiting for you after reading the document and the supplier's history; set who approves bills |
| `recurring-bills` | Rent, leasing and subscriptions paid by transfer: Norman makes each bill before it is due; pause or end a series |
| `submit-expenses` | Send your company an invoice or a receipt you paid yourself, set your payout IBAN, see where each stands |
| `manage-offers` | Write and send quotes, mark one accepted, turn it into an invoice and a delivery note |
| `bookkeeping-rules` | Turn repeated bookings into rules: preview, create, apply to the past, undo a run |
| `tax-office-letters` | Letters from the Finanzamt, urząd skarbowy or ZUS explained: amounts, deadline, next steps |
| `fixed-assets` | The asset register: add an asset from its purchase, AfA or amortyzacja, sale or loss |
| `cost-centers` | Kostenstellen (KOST1/KOST2) and Polish MPK: create, assign to bookings, archive |
| `de-annual-close` | A German GmbH/UG's year: workbook, closing entries, E-Bilanz positions |
| `pl-year-end` | A Polish sp. z o.o.'s year: trial balance, cash report, sprawozdanie finansowe, CIT-8 |
| `automation-setup` | What Norman does by itself: switch bots on or off, schedule workflows, confirm routines, plan an own bot |

For accounting offices (a Polish biuro rachunkowe or a German Steuerberatung), each call names its client:

| Skill | What it does |
|:--|:--|
| `office-week` | The week across all clients: what is due by day, who is not ready, who takes what |
| `office-inbox` | Clients' messages, document requests and tax office letters: read, answer in the client's language, chase |
| `office-client-care` | Invitations from clients, a client's contacts and plan, ending the work on a client |
| `office-client-onboarding` | Add or import clients, start a new company for one, invite its owner |
| `office-team` | The office's people, their access per part of the books, who handles which client |
| `pl-office-month` | A Polish office's month: JPK_V7 per client, documents, KSeF, filing as attorney |
| `de-office-month` | A German office's month: who is ready for the UStVA and DATEV, closing each VAT period |
| `ta-sign-declarations` | German clients' declarations signed with the advisor's ELSTER certificate |
| `ta-client-period` | Which clients need work in a month, quarter or year |
| `ta-month-close` | Close, reopen or check a German client's VAT period |
| `ta-datev-preparation` | Check and export a German client's DATEV hand-off |
| `ta-missing-receipts` | Find a client's missing receipts and ask for them |
| `ta-tax-compliance` | Every tax period of a German or Polish client: due, overdue, unfiled |
| `ta-company-review` | A full health report on one client |


Browse the [skills directory](skills). Each skill guides an accounting task
while the Norman API enforces access and action permissions.

## Control and privacy

- **You choose the company.** Company-scoped records stay in the selected accounting context.
- **Review before binding actions.** Tax filing, payments, external messages and automation approvals require their own decision.
- **Keep sensitive identifiers in Norman.** Complete restricted identity and payment setup in the app, not in chat.
- **Check the result.** A draft, preview, queued request or downloaded XML is not proof of filing or payment success.

Polish KPiR and estimate reads can synchronize derived records and therefore
declare `readOnlyHint=false`. Country and book-type guards prevent German
procedures from being applied to Polish books. Technical rollout and tool-specific
limits are documented in the linked guides.

## Documentation

| Guide | Contents |
| :-- | :-- |
| [Connect your AI client](docs/connecting.md) | Hosted OAuth and client installs |
| [All tools](docs/tools.md) | Every tool the hosted server offers, by area |
| [Polish accounting](docs/polish-accounting.md) | KPiR, full books, JPK, estimates, filing status and limits |
| [Tool workflows](docs/tool-workflows.md) | Invoice settings, emails, uploads, company formation and DATEV details |
| [German VAT item workflows](docs/vat-item-workflows.md) | Mixed VAT, input tax, refunds and corrections |
| [Workflow gallery](docs/gallery.md) | Invoices, transactions, documents and VAT examples |
| [Changelog](CHANGELOG.md) | What changed in each release |

This repository holds the documentation, skills and client manifests of the
hosted Norman MCP server. Issues and skill suggestions are welcome; see
[Contributing](CONTRIBUTING.md) and [Security](SECURITY.md).

<details>
<summary>Links retained from earlier README versions</summary>

<a id="invoice-appearance-and-updates"></a>

[Invoice appearance and updates](docs/tool-workflows.md#invoice-appearance-and-updates)

<a id="client-emails-and-payment-reminders"></a>

[Client emails and payment reminders](docs/tool-workflows.md#client-emails-and-payment-reminders)

<a id="mixed-vat-and-documented-input-tax"></a>

[Mixed VAT and documented input tax](docs/tool-workflows.md#mixed-vat-and-documented-input-tax)

<a id="norman-inbox-and-mcp-events-development"></a>

[Norman Inbox and MCP Events](#interactive-ui-inside-your-ai-assistant)

<a id="datev-files-and-complete-ledger-exports"></a>

[DATEV files and complete Ledger exports](docs/tool-workflows.md#datev-files-and-complete-ledger-exports)

</details>

---

[Website](https://norman.finance/?utm_source=mcp_server) ·
[Report an issue or suggest a feature](https://github.com/norman-finance/norman-mcp-server/issues) ·
[MIT license](LICENSE)

<p align="center">
   <a href="https://mcpbeat.com/mcp-servers/norman/mcp-server/"><img src="https://mcpbeat.com/badge/norman/mcp-server.svg" alt="mcpbeat"></a>
   <a href="https://glama.ai/mcp/servers/@norman-finance/norman-mcp-server"><img src="https://glama.ai/mcp/servers/@norman-finance/norman-mcp-server/badge" alt="Norman Finance MCP server" width="200" /></a>
</p>

<!-- mcp-name: finance.norman/mcp-server -->
