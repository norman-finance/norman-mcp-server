<p align="center">
   <a href="https://norman.finance/?utm_source=mcp_server">
      <picture>
         <source media="(prefers-reduced-motion: reduce)" srcset="assets/readme/banner-still.png" />
         <img src="https://raw.githubusercontent.com/norman-finance/norman-mcp-server/media/banner.webp" width="100%" alt="Norman MCP server. Your AI, your bookkeeping. A person holds up a long receipt, drawn in white dots on black; the dots turn into a receipt, then into a map of Central Europe." />
      </picture>
   </a>
</p>

# Norman MCP server

Accounting, invoicing, payroll and taxes for entrepreneurs in Europe and the United States and
their accountants, in the AI app you already use. Norman keeps the books, you ask and approve.

**[Connect in ChatGPT](https://chatgpt.com/plugins/plugin_asdk_app_6981ec32565481919b1c5a1627b1e330)** ·
**[Connect in Claude](https://claude.ai/directory/connectors/norman-finance)** ·
**[Every other app](docs/connecting.md)**

```text
https://mcp.norman.finance/mcp
```

[Countries](#countries) · [What you can do](#what-you-can-do) · [Get started](#get-started) · [Tools](#tools) · [Skills](#skills) · [Documentation](#documentation)

<a id="market-specific-capabilities"></a>

## Countries

<picture>
   <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/readme/countries-dark.png" />
   <source media="(prefers-reduced-motion: reduce)" srcset="assets/readme/countries-light.png" />
   <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/norman-finance/norman-mcp-server/media/globe-dark.webp" />
   <img src="https://raw.githubusercontent.com/norman-finance/norman-mcp-server/media/globe-light.webp" width="100%" alt="A turning globe in dots with the United States, Germany, Poland, Austria, Czechia, the Netherlands, Switzerland and Sweden filled in." />
</picture>

One connection serves all eight. Norman takes the chart of accounts, the VAT rates and the tax
returns from the country of the company you work with, not from the language you write in.

| | Books | Returns | Who files |
| :-- | :-- | :-- | :-- |
| **[Germany](#germany-accounting-vat-and-year-end)** | SKR03 and SKR04, full ledger for a GmbH or UG, DATEV | UStVA, ZM, annual returns, payroll | Norman, through ELSTER, after you confirm |
| **[Poland](#poland-kpir-full-books-and-jpk)** | KPiR for a JDG, full books for a sp. z o.o., KSeF | JPK_V7, PIT and ZUS, CIT, payroll | Norman sends a JDG's JPK_V7 after you confirm; PIT and CIT-8 go out from the Norman app |
| **[Austria](#austria-uva-and-finanzonline)** | EAR for sole traders, EKR for a GmbH or FlexCo | UVA, ZM, U 1, E 1, K 1 | You, with Norman's file for FinanzOnline |
| **[Czechia](#czechia-dph-and-epo)** | Tax records for an OSVČ, full books for an s.r.o. | DPH, kontrolní and souhrnné hlášení, DPFO, DPPO | You, with Norman's file for the EPO portal |
| **[Netherlands](#netherlands-btw-and-annual-accounts)** | Eenmanszaak, partnership and bv | Btw, ICP, income tax (business part), VPB | You, with Norman's figures in Mijn Belastingdienst |
| **[Switzerland](#switzerland-mwst-and-qr-bill)** | KMU chart for a GmbH or AG, a shorter one for an Einzelfirma, QR-bill | MWST, a sole trader's year-end package | You, with Norman's file for the ePortal and its PDF for the canton |
| **[Sweden](#sweden-bas-accounts-and-moms)** | BAS accounts for an enskild firma, AB, HB or KB | None yet: the moms on your bookings | You or your accountant, with Skatteverket |
| **[United States](#united-states-books-for-your-accountant)** | Double-entry books for a sole proprietor, LLC or corporation | Worksheets for the federal income tax return, the states' returns and Forms 1099, an estimate of the federal tax | You or your accountant, from Norman's worksheets |

## What you can do

| | Ask Norman to |
| :-- | :-- |
| **Invoicing** | Create and send invoices, quotes and recurring invoices with your branding, products and VAT codes |
| **Bookkeeping** | Sort receipts, categorize transactions, match documents to payments and reconcile the month |
| **Accounting** | Open accounts, journal entries, balances and reports, and follow a figure back to its document |
| **VAT and taxes** | Work out VAT, check a return before it goes out and see what is due next |
| **Year-end** | Go through the balances, post closing entries and prepare the annual accounts |
| **Clients and reminders** | Keep clients in order, see who has not paid and send reminders when you say so |
| **Automation** | Turn repeated bookings into rules and run the month-end close on a schedule |

Try asking:

- "Create a draft invoice for consulting and use my saved company branding."
- "Which transactions are missing a receipt?"
- "What did we spend on software this quarter?"
- "Prepare my VAT return and show me the preview. Do not submit it yet."
- "Review my books and tell me what still needs attention before year-end."

https://github.com/user-attachments/assets/e6a51e83-0186-4bbf-b2c0-e56d12a14713

The figures in the film are examples.

[More examples](docs/gallery.md)

<a id="-get-started"></a>

## Get started

**[Free tax calculators via MCP](docs/calculators-and-forms.md)** work without a Norman login or API key.
Try Polish ZUS or German and Polish VAT with fictional amounts. The guide includes prompts,
sample results and a Docker import.

**To work with your company's books, connect Norman Finance with OAuth.**

1. [Create a Norman account](https://app.norman.finance/sign-up?utm_source=mcp_server), or use the one you have.
2. Add Norman from your AI app's directory, or as a remote HTTP MCP server at `https://mcp.norman.finance/mcp`.
3. Sign in to Norman when the app asks, then confirm the company you want to work with.

Norman works with Claude, ChatGPT, Gemini CLI, Grok, Perplexity, Mistral Vibe, Microsoft
Copilot Studio, Cursor, Replit, OpenClaw, n8n and other MCP clients.
[Setup for each of them](docs/connecting.md) · [Anleitung auf Deutsch](https://norman.finance/de/mcp?utm_source=github&utm_medium=referral&utm_campaign=mcp_setup#connect) · [Instrukcja po polsku](https://norman.finance/pl/mcp?utm_source=github&utm_medium=referral&utm_campaign=mcp_setup#connect)

**Claude Code**

```bash
/plugin marketplace add norman-finance/norman-mcp-server
/plugin install norman-finance@norman-finance
```

**Any client with a JSON configuration** ([.mcp.json](.mcp.json))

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

You can also use Norman's web calculators for
[Germany](https://norman.finance/de/en/tools), [Poland](https://norman.finance/pl/narzedzia),
[Austria](https://norman.finance/at/rechner), [Czechia](https://norman.finance/cz/kalkulacky), the
[Netherlands](https://norman.finance/nl/tools) and [Sweden](https://norman.finance/se/en/tools), or a
[month-end review with made-up data](docs/month-end-demo/README.md).

**[Five n8n workflows](docs/n8n/README.md)** compare German trade tax, split German and Polish
VAT, and estimate Polish take-home income and employer costs. Import a JSON file and run
the two fictional examples. No account is needed.

Your company sets the accounting context. Use `list_companies` and `switch_company` to change it;
`company://current` names its country, currency, legal form and chart of accounts.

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
  shop or ERP tool (pathway, JTL-Wawi and similar), **OSS** sales included.

Try: "Check the full GmbH Ledger export before I give it to my accountant."

[DATEV details and API requirements](docs/tool-workflows.md#datev-files-and-complete-ledger-exports).
Validation is a handoff check, not certification of tax correctness or DATEV import acceptance.

## Poland: KPiR, full books and JPK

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
[Start with a Polish company](https://app.norman.finance/sign-up?country=PL&lang=pl&utm_source=mcp_server) ·
Norman for Poland [po polsku](https://norman.finance/pl/mcp?utm_source=github&utm_medium=referral&utm_campaign=mcp_setup)
and [in English](https://norman.finance/pl/en/mcp?utm_source=github&utm_medium=referral&utm_campaign=mcp_setup)

## Austria: UVA and FinanzOnline

- **Books:** an Einnahmen-Ausgaben-Rechnung for sole traders, a ledger on the EKR chart for a GmbH or FlexCo.
- **VAT:** the UVA (U 30), the ZM (U 13) and the annual U 1.
- **Year-end:** the E 1 with E 1a for sole traders; the annual close, the K 1 and the file for the Firmenbuch for a GmbH or FlexCo.
- **Through the year:** a sole trader's income tax and SVS on the profit so far, and where a Kleinunternehmer stands against the limit.

Norman builds each return as an XML file. You upload it in FinanzOnline and tell Norman it is filed.
[Norman for Austria](https://norman.finance/at/en/mcp?utm_source=github&utm_medium=referral&utm_campaign=mcp_setup)

## Czechia: DPH and EPO

- **Books:** tax records for an OSVČ, a double-entry ledger for an s.r.o., both in CZK.
- **VAT:** přiznání k DPH, kontrolní hlášení and souhrnné hlášení.
- **Year-end:** the DPFO and the yearly statements for the ČSSZ and the health insurer for an OSVČ; the annual close and the DPPO with the účetní závěrka for an s.r.o.
- **Through the year:** an OSVČ's income tax and insurance on the profit so far, and the turnover against the VAT registration limits.
- **Starting out:** the uniform registration form (JRF) for an OSVČ, and the papers for the notary and the trade office for an s.r.o.

Norman builds the files. You send the returns through the EPO portal and the insurance statements to the
ČSSZ and your insurer, then tell Norman they are filed. No tool asks for a rodné číslo.
[Norman for Czechia](https://norman.finance/cz/en/mcp?utm_source=github&utm_medium=referral&utm_campaign=mcp_setup)

## Netherlands: btw and annual accounts

- **Books:** eenmanszaak, partnership and bv, with an Auditfile Financieel (XAF 4.0) for your bookkeeper.
- **VAT:** the btw-aangifte box by box and the opgaaf ICP.
- **Year-end:** the business figures of the income tax return; for a bv the annual close, the VPB and the lines to publish at KVK.
- **Through the year:** an eenmanszaak's income tax and Zvw on the profit so far, and the turnover against the KOR limit.
- **Starting out:** the answers KVK asks for from an eenmanszaak, the data for the notary of a bv, and the registration as an employer.

The Belastingdienst takes no file for these returns, so Norman gives you the figures and an overview PDF.
You enter them in Mijn Belastingdienst and tell Norman they are filed. No tool asks for a BSN.
[Norman for the Netherlands](https://norman.finance/nl/en/mcp?utm_source=github&utm_medium=referral&utm_campaign=mcp_setup)

## Switzerland: MWST and QR-bill

- **Books:** the KMU chart of accounts for a GmbH or AG, a shorter chart for an Einzelfirma or a partnership, both in CHF.
- **VAT:** the MWST return, box by box, by the effective method at 8.1, 2.6 and 3.8% or by your net tax rate (Saldosteuersatz), its
  correction, and the annual reconciliation (Jahresabstimmung).
- **Year-end of an Einzelfirma:** the profit by what was paid, the assets and the debts for your income tax return, on the form
  of the canton for Zurich and Zug and on form 15a of the federal tax elsewhere, with the statements to sign as a PDF.
- **Invoices:** in German, French, Italian or English, with the Swiss QR-bill when the invoice is in francs and paid into a Swiss account.

Norman creates the XML file of the MWST. You upload it and send the return in the ePortal of the Federal Tax Administration,
then tell Norman it is filed. The year-end figures you copy into the tax return of your canton and hand the signed package in
there. Norman does not work out your income tax or AHV contributions, and prepares no profit tax return for a GmbH or AG yet.
[Norman for Switzerland](https://norman.finance/ch/en/mcp?utm_source=github&utm_medium=referral&utm_campaign=mcp_setup)

## Sweden: BAS accounts and moms

- **Books:** income and expenses on BAS accounts, one chart for an AB, one for an enskild firma, HB or KB, in SEK.
- **Invoices:** in Swedish or English, with Org.nr, Momsreg.nr and 25, 12 or 6% VAT, reverse charge or the note of an exempt business.
- **VAT:** the moms on what you sold and bought, by period.

Norman prepares and files no Swedish return yet. You or your accountant file the momsdeklaration, the income tax
return and an AB's årsredovisning.
[Norman for Sweden](https://norman.finance/se/en/mcp?utm_source=github&utm_medium=referral&utm_campaign=mcp_setup)

## United States: books for your accountant

- **Books:** a double-entry ledger in US dollars with the journal, income statement and balance sheet. Bank statements
  come in as OFX, QFX, CSV or PDF.
- **Invoices and estimates:** in dollars, with the sales tax rate you give and your account and routing number.
- **Tax time:** the year on the lines of Schedule C, Form 1065, 1120-S or 1120, and the figures for the states' sales tax
  and yearly returns, each as a PDF worksheet.
- **Assets and year-end:** depreciation by the federal tax rules, and for an LLC or a corporation the close of its
  calendar year with a balance sheet and an income statement.
- **Contractors and landlords:** whom you paid for work or rent in a year, who gets a Form 1099-NEC or 1099-MISC, and
  whose Form W-9 is still missing.
- **What to set aside:** an estimate of the federal tax on the profit so far, for a sole owner or a C corporation, with
  the days of the four payments to the IRS. State taxes are not in it.
- **Hand-over:** the books as Excel and PDF, the trial balance, the journal, and files for QuickBooks Online and Desktop.
  Paid bookings can go to Xero by themselves.

Norman files nothing in the United States and runs no American payroll. The tax figure is an estimate from your books, not
tax advice. Norman does not know which sales tax rate applies. No tool asks for a Social Security number.
[Norman for the United States](https://norman.finance/us/mcp?utm_source=github&utm_medium=referral&utm_campaign=mcp_setup)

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

Step-by-step instructions for one accounting job each, for **Claude Code**, **OpenClaw**, Codex and
other apps that follow the [Agent Skills](https://agentskills.io) standard. Add one on its own:

```sh
npx skills add norman-finance/norman-mcp-server --skill find-missing-invoices --agent codex --project
```

Connect Norman separately to read company data. [A test run](docs/month-end-demo/README.md#checking-the-archive)
shows this skill finding three invoices that were already on file.

<details>
<summary><strong>For your own company</strong> (35 skills)</summary>
<br/>

| Skill | What it does |
|:--|:--|
| [`find-missing-invoices`](skills/find-missing-invoices/SKILL.md) | Separate missing receipts from documents already in Norman |
| [`german-vat-readiness`](skills/german-vat-readiness/SKILL.md) | Review German VAT evidence before ELSTER |
| [`datev-export-check`](skills/datev-export-check/SKILL.md) | Validate a DATEV handoff without creating a file |
| [`polish-jpk-readiness`](skills/polish-jpk-readiness/SKILL.md) | Review JPK exclusions and existing UPO evidence |
| [`ksef-invoice-review`](skills/ksef-invoice-review/SKILL.md) | Check the last KSeF pull and incoming invoices |
| [`year-end-accounting-check`](skills/year-end-accounting-check/SKILL.md) | Identify gaps before the German year-end close |
| `financial-overview` | Full dashboard: balance, transactions, invoices, and tax status |
| `create-invoice` | Step-by-step invoice creation and sending |
| `manage-clients` | List, create and update clients, find duplicates and merge them |
| `manage-vendors` | List and update vendors, find duplicates and merge them |
| `manage-products` | List, create, update, and archive catalog products; fill invoice lines from them |
| `driving-logbook` | The driving logbook (Fahrtenbuch) of a German company car: trips, corrections and the PDF for the tax office |
| `inventory` | Stock of goods from purchases and sales, its value, and the year-end stock count (Inventur, spis z natury) |
| `tax-report` | German reports: review, preview, and file with the Finanzamt |
| `run-payroll-month` | German payroll: changes, calculation, approval, social insurance, payment, and Lohnsteuer-Anmeldung |
| `pl-payroll-month` | Polish payroll (sp. z o.o. and JDG): contracts, the payout list, approval, payslips, the ZUS KEDU file, ZUS registrations, RUD and PIT-11/PIT-4R/PIT-8AR files |
| `categorize-transactions` | Categorize and verify bank transactions |
| `find-receipts` | Find missing receipts from Gmail or email and attach them |
| `overdue-reminders` | Identify overdue invoices and send payment reminders |
| `write-off-invoice` | Resolve an invoice the client will not pay: paid another way, keep chasing or write off |
| `expense-report` | Expense breakdown by category, top vendors, and trends |
| `tax-deduction-finder` | Scan transactions for missed deductions and suggest fixes |
| `monthly-reconciliation` | Full monthly close: transactions, invoices, receipts, and taxes |
| `run-workflow` | Start a Norman workflow, answer its questions, and schedule it to run by itself |
| `company-incorporation` | Found a German GmbH/UG: data, documents, name check, and notary hand-off |
| `pay-bills` | Record supplier invoices as bills, see what is due, pay once approved: one bill or a payment run (bank page in Germany, Austria and the Netherlands, bank file in Poland, the UK and Switzerland) |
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

</details>

<details>
<summary><strong>For accounting offices</strong> (14 skills), a Polish biuro rachunkowe or a German Steuerberatung</summary>
<br/>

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

</details>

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

## Good to know

- **Not tax advice.** Norman and your AI app work out figures, deadlines and possible deductions from your
  books. This is not tax, legal or other professional advice, and an answer can be wrong. Check it before
  you file or pay.
- **No passwords or tokens in the chat.** You sign in to Norman on Norman's own page. The plugin reads no keys from
  your computer, and tokens for other systems, such as Poland's KSeF, are entered in the Norman app.
- **You confirm every payment at your bank.** Norman moves no money by itself. You approve a transfer or a
  payment run on your bank's page, or import the payment file in your bank and approve it there.
- **Norman promotes its own plans and services in some answers.** Norman has a free plan and paid plans.
  An answer can name the paid plan that a feature needs and link to it, and point a pure holding to the
  Holding plan. When you found a company, the assistant can offer a free call with Norman's formation
  advisor and mention the Founder Edition, a paid plan for new companies.

## Documentation

| Guide | Contents |
| :-- | :-- |
| [Connect your AI client](docs/connecting.md) | Hosted OAuth and client installs |
| [Free tax calculators](docs/calculators-and-forms.md) | ZUS and VAT examples without login |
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

<a id="invoice-appearance-and-updates"></a><a id="client-emails-and-payment-reminders"></a>
<a id="mixed-vat-and-documented-input-tax"></a><a id="datev-files-and-complete-ledger-exports"></a>

Invoice appearance, client emails, mixed VAT and DATEV files: [tool workflows](docs/tool-workflows.md)

<a id="norman-inbox-and-mcp-events-development"></a>

[Norman Inbox and MCP Events](#interactive-ui-inside-your-ai-assistant)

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
