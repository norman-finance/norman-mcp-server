# Changelog

Changes to the hosted Norman MCP server at `https://mcp.norman.finance/mcp`.
The full list of tools is in [docs/tools.md](docs/tools.md).

## Unreleased

- Czech s.r.o.: `set_dppo_answers` takes income taxed abroad and foreign profit shares (`foreign_income`), the research
  and training deductions with what earlier years left of them (`research_costs`, `research_costs_before`,
  `research_group`, `training_claim`, `claims`) and the tax credits (`disabled_staff`, `severely_disabled_staff`,
  `stopped_executions`). The lines of `get_tax_report` and the EPO file follow them. Needs the API's DPPO reliefs.
- Dutch bv: `set_vpb_answers` takes more of the corporate income tax return: whether the participation exemption applies
  (`participations_exempt`), last year's taxable amount for a loss that goes back a year (`last_year_taxable`), dividend
  tax carried forward (`dividend_tax_before`), the assets the investment deduction does not count
  (`assets_without_deduction`), what comes back of it for assets sold (`disinvestment_addition`), the innovation box
  (`innovation_benefits` or `innovation_flat_rate`), and the two cases Norman works out no return for (`fiscal_unity`,
  `other_financial_year`). Needs the API's wider Dutch corporate income tax return.
- Connecting an AI app now asks "View only" or "View and edit" on Norman's consent page. The choice reaches the token the
  app holds (`scope`) and stays with it on every refresh. On a view-only connection a tool that changes something answers
  that the user has to connect again and choose "View and edit" (code `oauth_write_scope_required`). Cancel on that page
  goes back to the app as `access_denied`. Connections made before keep what they have. Needs the API's consent page.
- `create_invoice`, `update_invoice` and their recurring versions describe a new value of `vat_exemption_basis` for a
  German company: `ustg_13b`, for a sale whose VAT the German customer owes (§ 13b UStG, for example construction work
  for another builder). A GmbH's or UG's sale then goes to Kz 60 of the UStVA. Needs the API's domestic reverse-charge
  sales.
- `update_tax_setting` takes `exempt_sales_clause`: the Ziffer of § 6 Abs 1 UStG that exempts an Austrian company's
  sales, e.g. `19` for medical treatment. The U 30 and U 1 files state it next to Kennzahl 020 and are refused without
  it; an empty string removes it. Needs the API's Kennzahl 020.
- `delete_invoice_draft` also deletes an issued credit note or cancellation invoice made by mistake. It asks first, and
  says what happens to the invoice: it counts in full or is in force again, and the deleted number is free. The new
  `version` ties the yes to the document that was shown: one changed or issued since is asked about again. A Polish
  company is told at once that its corrections stay. The API refuses, with the reason, when a payment is linked or the
  period is filed or closed. Issued invoices stay. Needs the API's deletion of corrections.
- Dutch bv: `list_tax_reports` takes the type `VPB` (aangifte vennootschapsbelasting, the corporate income tax return),
  `get_tax_report` has its lines by the places of the form, the new `set_vpb_answers` stores what the books cannot say
  (losses of earlier years, donations, dividend tax and others), and `get_dutch_return_overview` gives its overview PDF.
  The ledger statements and the annual close tools serve a bv on the NL_BV chart: the workbook has the balans and the
  winst-en-verliesrekening of the Besluit modellen jaarrekening and posts the depreciation, what customers owe at the
  year's end and the tax. The new `get_kvk_publication_lines` gives the lines the owner types into KVK's own form, Zelf
  Deponeren Jaarrekening. Norman files neither the return nor the accounts. Needs the API's Dutch annual close.
- Dutch companies: the new `get_dutch_audit_file` gives a one-hour link to the bookings of a period as an XML Auditfile
  Financieel (XAF) 4.0, for a bookkeeper or an audit. It needs a paid plan and the API's Dutch audit file.

- Dutch companies: `list_tax_reports` takes the types `BTW` (btw-aangifte), `ICP` (opgaaf ICP) and `IB` (the business
  figures of an eenmanszaak's or a partner's income tax return), and `get_tax_report` has their boxes and lines. Norman
  files none of them: the owner copies the figures into Mijn Belastingdienst, then `mark_tax_report_filed_elsewhere`
  records it. The new `set_ib_answers` stores the owner's answers for the IB (the hours test and others), and
  `get_dutch_return_overview` gives a one-hour link to an overview PDF, which is no filing. Needs the API's Dutch
  returns.
- `get_kleinunternehmer_limit` serves a Dutch company under the KOR (20,000 € a calendar year, no tolerance), and
  `get_income_estimate` a Dutch eenmanszaak (income tax and Zvw contribution). `get_income_estimate` refuses another
  company with the code `austrian_czech_or_dutch_company_required`; it was `austrian_or_czech_company_required`.
- The tax number of a Dutch sole trader contains the owner's BSN. No tool returns it, and `update_company_details` does
  not take it. The btw-id stays.

- `match_incorporation_notaries` and `record_notary_contact` no longer say that they tell Norman's incorporation team:
  the API stops sending those two internal mails. Only the texts change.

- Nine calculators for the Netherlands: `calculate_dutch_self_employed_net_income`,
  `calculate_dutch_legal_form_comparison`, `calculate_dutch_hourly_rate`, `calculate_dutch_hours_test`,
  `calculate_dutch_vat`, `calculate_dutch_director_pay`, `calculate_dutch_tax_calendar`, `calculate_dutch_depreciation`
  and `calculate_dutch_kor_check`. They serve 2026; the calendar and the KOR check also 2027. Estimates on the figures
  given, not a filing.

- Czech sole traders: the two yearly insurance statements (přehled o příjmech a výdajích) for 2026. `list_tax_reports`
  takes the types `PREHLED_CSSZ` (the social insurance) and `PREHLED_ZP` (the health insurer), and `get_tax_report`
  has their lines, the payments on account 491100 and what is still missing. The new
  `set_insurance_statement_answers` stores what the books cannot say, for both at once, and
  `get_insurance_statement_file` gives a one-hour link to the XML file the owner sends. Norman sends neither. No tool
  takes a rodné číslo or a number of the insured, and a report read here withholds both. Needs the API's Czech
  insurance statements.

- Polish payroll tools say that they serve a JDG as well as a sp. z o.o. They worked for a JDG before; only the texts
  named the sp. z o.o. alone. They now also say what differs for a JDG: the KPiR instead of the ledger, no board
  contract, the ZUS file by the 20th with the owner's own contributions. The skill `tax-report` says that a JDG's JPK_V7
  can be sent from the chat, and that a JDG's annual PIT and a company's CIT-8 are sent in the Norman app.
- `get_polish_payroll_payments` says that a JDG's ZUS transfer is the staff's part only. The owner's own contributions
  are on the month's `ZUS_DRA` report.

- The server tells Norman which AI app a connection belongs to (Claude, ChatGPT and others), with the sign-in and with
  each token refresh. It is the app's name only, and nothing depends on it: an API without the field ignores it.

- Czech sole traders: `get_income_estimate` serves Czechia as well as Austria. It gives this year's income tax and the
  social (ČSSZ) and health insurance on the profit booked so far, what is paid already and what is still to set aside.
  `set_dpfo_answers` takes `activity_kind` (main, main_new, side), which the insurance needs. The tool now opens with
  "Austria and Czechia." and refuses another company with the code `austrian_or_czech_company_required`.
- `get_kleinunternehmer_limit` serves a Czech neplátce DPH too: the turnover of the calendar year against the two limits
  of § 6 ZDPH, 2,000,000 Kč and 2,536,500 Kč. Needs the API's Czech estimate and limit.

- `record_booking_payment` takes `PRIVATE_CONTRIBUTION`: the owner or a shareholder of a German company paid a business
  cost with private money. Norman books it on the owner's Privateinlage, for a GmbH or UG on what it owes its
  shareholders. Before, such a receipt could only be recorded as paid in cash, by card or by bank. `create_transaction`
  and `update_transaction` name the same payment type.

- `list_assets` gives short rows, so a register of a few hundred assets comes in one answer: cost, account, useful life,
  takeover value, book value, and the depreciation of one `year`. The whole schedule stays in `get_asset`. A page after
  the last one says that the register ended. `create_asset` and `update_asset` round amounts to cents.

- Czech s.r.o.: the annual close tools (`list_annual_closes`, `create_annual_close`, `get_annual_close`,
  `get_annual_close_workbook`, `create_annual_close_entry`, `update_annual_close_entry`) serve a company on the CZ_UCET
  chart. The workbook has the rozvaha and the výkaz zisku a ztráty of vyhláška 500/2002 and posts the year's
  depreciation and income tax. The new `set_dppo_answers` stores what the books cannot say about the DPPO (přiznání k
  dani z příjmů právnických osob), `get_epo_file` gives its file with the účetní závěrka, and `list_tax_reports` takes
  the type `DPPO`. `create_asset` and `update_asset` take `czech_tax`, the asset's odpisová skupina and method. Needs
  the API's Czech annual close.

- Seven Czech calculators, one tool each: `calculate_czech_self_employed_tax`, `calculate_czech_flat_tax`,
  `calculate_czech_sro_or_trade_licence`, `calculate_czech_dividend_or_director_pay`, `calculate_czech_vat_registration`,
  `calculate_czech_depreciation` and `calculate_czech_tax_calendar`. Estimates in CZK for 2026 and 2027 with the figures
  of the calculators on norman.finance/cz. They read no account.

- `link_attachment_transaction` takes a `role`. `main` (the default) no longer replaces a booking's document: a booking
  that has another one answers `booking_has_document`. `supporting` puts a receipt or payment confirmation beside the
  invoice, `replace_main` replaces the document when you ask for it. The monthly reconciliation adds receipts as
  supporting documents.

- `update_tax_setting` takes `permanent_extension`: a German company whose Finanzamt granted a Dauerfristverlängerung
  has every UStVA deadline and reminder one month later. Norman does not apply for it.

- Confirmation forms for accounts payable: where the app can show a form, `approve_bill`, `reject_bill`,
  `send_payment_run`, `get_payment_run_bank_file` with `pay_anyway`, `set_my_payout_account` and
  `set_approval_policy` ask you yourself first, with the bill's amount and payee, the run's total or the whole IBAN.
  Elsewhere they work in one call as before. When the bill or the run cannot be read for the question, nothing is
  approved, rejected or sent.

- Bill approvals, for every market on a paid plan. `list_my_approvals` shows the bills waiting for your decision,
  `list_bill_approvals` the company's, `get_bill_approval` one request with who it waits for. `approve_bill` and
  `reject_bill` (a reason is required) record your own decision, by approval or by bill; `resubmit_bill_for_approval`
  sends a changed bill again. `get_approval_policy` and `set_approval_policy` read and replace who approves which
  bills, e.g. the owner from 500 EUR, with a person approver picked from the policy's `people`. `pay_bill` says
  why a bill waits (who was asked, what the bill still needs) instead of an error, says when a second person sends
  the company's payments or the person may not send them, and offers today when the bank takes no later execution
  date.

- Bills: `cancel_bill` and `reopen_bill`; `mark_bill_paid` uses the bill's own action and is refused while a transfer
  is under way. `create_bill` and `update_bill` take the supplier's `invoice_number` (`reference` is the payment
  reference), `update_bill` a description. Bill reads warn of a possible duplicate (same supplier, same invoice
  number) and of a payee IBAN new for the supplier; `delete_bill` explains that a paid bill is cancelled, not deleted.

- Payment runs: `list_bills_to_pay` shows what is due, with each bill's ageing, per currency what is past due and
  what falls due within 30 days, and whether each bill can go in a run;
  `prepare_payment_run` checks the chosen bills and lists every refused one with its reason; `send_payment_run` sends
  them through the bank's page in one go (nothing is paid until the user confirms at the bank);
  `get_payment_run_bank_file` gives a Polish company an Elixir-O file for its bank, held back when the white list
  cannot confirm a supplier's account from 15,000 PLN. `list_payment_runs`, `get_payment_run`, `cancel_payment_run`.
  A company can have its runs sent by a second person.

- Recurring bills for rent, leasing and subscriptions paid by transfer: `list_recurring_bills`,
  `create_recurring_bill`, `update_recurring_bill` (pause, resume, end) and `delete_recurring_bill`. Norman makes each
  bill before it is due.

- A company's own people, employees included, send in what the company should pay: `submit_my_expense` (a receipt
  they paid themselves, with its amount), `submit_my_invoice`, `list_my_submissions`, `get_my_company` and
  `set_my_payout_account`. These are not listed to accounting offices.

- New skills `recurring-bills` and `submit-expenses`; `pay-bills` covers payment runs and the Polish white list.

- New skill `approve-bills`: work through what waits for you, read the document and the supplier's history before
  deciding, and set up a simple policy. `pay-bills` covers approvals, cancelling and the new warnings. Both are also
  served as prompts.

- `get_tax_compliance_status` and `get_client_overview` read the API's own report states. They looked for
  "draft", "pending", "submitted" and "filed", which the API never has, so every client read "0 unfiled, 0 filed"
  and the compliance check raised no action item. Now: the returns to file (open, period over) with their deadline
  (a moved one counts) and whether they are overdue, the number overdue, and the ones filed or paid. The overview's
  outstanding invoices are the unpaid issued ones, overdue included (it counted only "sent" ones and summed a field
  the API does not send), with the open amount per currency.

- Fixes from a check on production (2026-12-20):
  - The invoice view asks for the buyer's NIP before a Polish company's invoice to a Polish business can be
    issued, the way the API refuses to issue it without one. It offered the button for issuing, which then failed.
  - The confirmation form for `delete_transaction` names the currency by its code and the day without a time
    (it showed `2026-12-20T00:00:00 … {'fullName': 'Polish złoty', 'isoCode': 'PLN'}`).
  - `tax_report.deadline_approaching` counts days on the companies' own calendar (Europe/Berlin, the same clock
    in Germany, Poland, Austria and Czechia), not by UTC, so a deadline of yesterday is no longer "today" for
    the first hour or two after midnight.

- Four more events can be subscribed to where MCP Events are switched on, besides a workflow run that needs
  attention: `tax_office.letter_received` (a new letter from the tax office, German and Polish companies),
  `invoice.overdue` (an invoice passed its due date unpaid), `invoice.paid` (an invoice was paid in full) and
  `tax_report.deadline_approaching` (a tax return not filed yet is due within `days_before` days). Each takes `company_id`, is delivered by webhook like the
  first, starts from the moment of subscribing and tells of each occurrence once. Payloads carry ids, a number
  and dates, never amounts. An unknown event name now answers `-32023` with `{"kind": "event"}`.

- Three new views (MCP Apps), each opened by its own read-only render tool and reloaded by its own read:
  - **Invoice** (`render_invoice`, `get_invoice_review_data`, `ui://norman/invoice-v1.html`): one invoice or quote
    on a line of states (draft, issued or in KSeF, sent, paid; a quote: sent, accepted, invoiced), with net, VAT
    and total added up from the lines, and one question at a time for what is still missing before it can go out
    (issue date, service period or delivery date, due date or validity, the client and its email), each with the
    values Norman would propose. A held press (or two taps) issues and sends it through `update_invoice` and
    `send_invoice`; a Polish invoice goes to KSeF first and its email follows once KSeF accepts it. A quote turns
    into a draft invoice with `convert_offer_to_invoice`. Reminders and payments are asked for in chat.
  - **Payroll month** (`render_payroll_month`, `get_payroll_month_review_data`, `ui://norman/payroll-month-v1.html`):
    one month of a German or a Polish company in one shape: where it stands, each person's gross, tax, own
    contributions and payout as a table, what blocks approval, and what is to pay and to file. A held press
    approves it (`approve_payroll_month` with the reviewed fingerprint, `approve_polish_payroll_month`) and files a
    German Lohnsteuer-Anmeldung after its ELSTER test (`preview_wage_tax_return`, then `submit_wage_tax_return`).
    Paying is a link into the Norman app; a Polish ZUS file is fetched in the view and marked sent by a held press.
    Names and amounts only: identifiers, addresses, bank accounts and the dates of sick leave are left out.
  - **Financial overview** (`render_financial_overview`, `get_financial_overview_view_data`,
    `ui://norman/financial-overview-v1.html`): income, expenses and tax due for this year, quarter or month as three
    figures, then the period line by line from the Insights BWA down to the profit before tax (and, for a Polish
    company, after the year's CIT or PIT estimate), the open returns due within 90 days or overdue, and the next VAT
    return. A part the API does not give is named, never shown as zero.
  Amounts and dates follow the company's country (8.673,91 € for a German company, 13 530,00 zł for a Polish one).
  Each view lists a read tool of its own for the model (`norman_invoice_read`, `norman_payroll_read`,
  `norman_overview_read`, `norman_overview_show`), and keeps what the person left open with the host. They share
  one kit (`apps/view_kit.css`, `apps/view_kit.js`) that is inlined with the fonts and the Orb when a page is served.

- The accounting workbench offers two tools of its own to the host (MCP Apps app-provided tools), so the model
  can work with the view the person has open instead of drawing its own copy: `norman_books_read` returns what
  the view shows (tab, filter, search, the rows on screen), and `norman_books_show` switches the tab, opens a
  ledger account's postings, filters or searches. They change what is on screen, never the books; the host asks
  the person before it runs one. The view also answers the host's teardown request now. Its resource is
  `ui://norman/accounting-workbench-v6.html`; earlier URIs keep serving the current page.

- A confirmation form that the app does not show no longer reads as a refusal. An app can declare forms and answer
  them by itself without a yes (the desktop app's Code tab does this with a connector). A refusal that comes back
  within three seconds is now taken as the app's own: the answer carries `formShown: false`, the tool's usual
  "ask the user first" warning, and a note not to tell the user that they declined, so the model asks in chat and
  calls again with `confirmed=true`. A person's own refusal still stops the call. `pay_bill` gets an optional
  `confirmed` for that case, and its `formShown: false` answer names the amount, the payee, the IBAN ending and
  the day to ask about; before this fix it could not be paid at all from such an app. Nothing is ever done without
  a yes: the timing only chooses which of the two answers the model gets.

- The accounting workbench (documents, transactions, Ledger) can take the host's full screen: a "Full screen"
  button shows where the host offers the mode (MCP Apps `ui/request-display-mode`; ChatGPT's own call as the
  alias) and the resource declares `availableDisplayModes`. The view also keeps what you left open (tab, filter,
  search, the Ledger account) with the host (`ui/set-view-state`, ChatGPT widget state as the alias) and puts it
  back after a reload; that state goes neither to the model nor to Norman. The view's resource is now
  `ui://norman/accounting-workbench-v5.html`; earlier URIs keep serving the current page.
  Norman Inbox and the Office view declare their entrypoints under the MCP Apps key `_meta.ui.entrypoints` as
  well as under `openai/ui`.

- `get_finanzonline_file` and `get_epo_file` are no longer marked read-only: the first file of an annual return takes the
  one tax year a yearly plan includes. A refusal now names a plan without the file instead of no paid plan.

- New skill `automation-setup` for a German or Polish company's owner: see what Norman does by itself, switch
  its built-in bots on or off, start or schedule a built-in workflow, answer a run that waits, confirm or dismiss the
  routines Norman found, and plan an own bot (paid plans, made on the Bots page in the app; no tool makes one).
  It links to `bookkeeping-rules` and `run-workflow` instead of repeating them. Also served as a prompt.

- Each of the 20 public calculators is now its own tool with that calculator's own input fields, such as
  `calculate_polish_vat`, `calculate_german_income_tax` or `calculate_austrian_svs_contributions`. They replace
  `list_public_calculators`, `get_public_calculator` and `calculate_public_estimate`, which ran every calculator
  behind one tool (the Claude directory scan holds tools like that). The tool knows its country; inputs are
  checked against its schema before anything is sent, and the answers are as before. The server ships a copy of
  the website catalog (`norman_mcp/tools/calculator_catalog.json`); `scripts/refresh_calculator_catalog.py`
  renews it when the website's calculators change, such as a new tax year.

- Eight new skills for a company's own people: `pay-bills` (supplier invoices as bills, the IBAN check, a German
  bill paid by SEPA with the bank's approval), `manage-offers` (quotes from draft to invoice and delivery note),
  `bookkeeping-rules` (rules previewed on the history, applied to the past, runs approved or undone),
  `tax-office-letters` (a letter from the Finanzamt, urząd skarbowy or ZUS explained, without tax advice),
  `fixed-assets` (the asset register, German AfA and Polish amortyzacja), `cost-centers` (Kostenstellen and MPK),
  `de-annual-close` (a GmbH or UG's closing entries and E-Bilanz positions) and `pl-year-end` (an sp. z o.o.'s
  trial balance, cash report and sprawozdanie finansowe). Each is also served as a prompt.

- Tool hints and texts for the Claude directory scan. Tools that replace or remove stored data now say so with
  `destructiveHint: true`: `link_attachment_transaction` and `pay_booking` (a payment can merge into its booking),
  `update_company_details` (`filing_start` removes open German returns), `update_employer_payroll_setup`,
  `record_month_wage` and `set_employment_start`, `update_polish_payout` and `remove_polish_payout`,
  `set_e1_answers` and `stop_bookkeeping_run`. `lookup_polish_company` reads the KRS and the White list and says so
  with `openWorldHint: true`. Every German payroll tool states `idempotentHint`. `record_booking_payment` opens with
  what it does. `request_incorporation_notary` is now `record_notary_contact`, with a title: it records that the
  founder contacted a notary and tells Norman's incorporation team; nothing goes to the notary. Arguments and
  answers are unchanged.

- Sign-in from n8n Cloud, self-hosted n8n and other apps whose HTTPS callback Norman does not list: after
  signing in, Norman names the app's address and asks whether to allow it. Only **Allow** sends the sign-in back;
  **Cancel** sends nothing. Before, these apps got `redirect_uri not allowed`. Claude, ChatGPT and the other listed
  connectors connect as before, without the question.
- Letters from the tax office, for German and Polish companies: `list_tax_office_letters` lists a company's
  letters (a German company's Finanzamt letters that arrive through ELSTER by themselves, and the letters it
  uploaded), with the sender, the kind of letter, the deadline, the amount due and a one-line summary, open or done.
  `get_tax_office_letter` reads one with Norman's explanation in plain words: the reference numbers, the amounts,
  each deadline and how it was counted, the payment details, the next steps and the options the letter itself
  names. Norman describes a letter and gives no tax advice; opening a letter in e-Doręczenia or ELSTER stays the
  person's step. `request_tax_office_letter_upload` opens the upload panel for letters (PDF or photo, one file per
  letter, with the day it was received if the person says so); Norman explains each within a minute or two. The
  panel moves to `ui://norman/document-upload-v3.html` (v1 and v2 still serve it).
- Accounting offices: `list_tax_office_letters` lists the letters of all clients in one list, or of one client with
  `company_id`, filtered by the office's own state, unread, deadline, source or words. The new
  `mark_tax_office_letter_handled` sets the office's state on a letter (new, in progress, done) without touching the
  client's marks. An office reads one letter and opens the letter upload with the client's `company_id`, and
  `get_file_upload_status` now reads a panel opened for a named client, as for a signed JPK file. The `office-inbox`
  and `office-week` skills and the office's start (`get_office_context`) cover the letters. Needs the API's
  `tax-office-letters` routes.
- Czech companies: the new `get_epo_file` gives a one-hour link to the XML file of a DPH (přiznání k DPH), KH
  (kontrolní hlášení), SH (souhrnné hlášení) or a sole trader's DPFO (přiznání k dani z příjmů fyzických osob, 2025
  and 2026) for the EPO of the Finanční správa, and `mark_tax_report_filed_elsewhere` records the filing. Norman does
  not send a Czech return. The new `set_dpfo_answers` stores what the books cannot say about the DPFO (how the
  expenses are counted, the CZ-NACE code, deductions and credits); the children, the spouse and a rodné číslo are
  entered in the app, and `list_tax_reports`, `get_tax_report` and `mark_tax_report_filed_elsewhere` withhold a
  DPFO's rodné čísla and birth dates. `list_tax_reports` takes the report types `DPH`, `KH`, `SH` and `DPFO`. The
  Ledger tools that read serve an s.r.o. on the CZ_UCET chart, with the rozvaha and the výkaz zisku a ztráty. The
  company context and the `tax-report` skill describe this. Needs the API's Czech returns and ledger.
- The Austrian `get_finanzonline_file`, `set_e1_answers` and `get_income_estimate` open with "Austria only." and
  refuse a company of another country before calling the API, as the German tools do, and the Czech tools with
  "Czechia only.". No German or Polish tool changes.
- Austrian sole traders: the new `get_income_estimate` reads this year's income tax and SVS contributions as the app's
  Home shows them, worked out by the API from the books so far: the tariff on the income the E1 states, with the SVS
  paid this year as an expense, and the SVS after the Nachbemessung for the months insured. It is an estimate, not a
  tax assessment; a part the rules cannot settle comes with its reason. Needs the API's `income-estimate` endpoint.
- Austrian sole traders: `list_tax_reports` takes the report type `E1`, the income tax return with the Beilage E 1a.
  The new `set_e1_answers` stores what the books cannot say about the year (kind of income, Branchenkennzahl, number
  of employers and pension offices, how the profit is worked out, a claimed investment-based Gewinnfreibetrag).
  `get_finanzonline_file` gives the E1's file for the upload in FinanzOnline and `mark_tax_report_filed_elsewhere`
  records the upload. Norman does not send it and does not choose between the ways to work out the profit.
  The Kleinunternehmerpauschalierung needs the owner's `small_business_confirmed`; the API refuses answers the
  year's books do not allow and any change to a return marked as filed.
- Austrian companies: the Ledger tools that read (journal, account balances, account, open items, profit and loss,
  balance sheet) and the Ledger Explorer serve an Austrian company on the EKR chart, with the statements in
  the UGB layout. `get_finanzonline_file` gives a one-hour link to the XML file of a U30, U13 or U1 for the upload in
  FinanzOnline, and `mark_tax_report_filed_elsewhere` records that upload. Norman does not send an Austrian return.
  The company context and the `tax-report` skill describe this, and a refusal names the company's own country
  instead of pointing to the Polish tools. `list_public_calculators` takes `AT` and serves the seven Austrian
  calculators of the website: self-employed net income, SVS contributions, profit allowance, flat-rate expenses,
  depreciation, per diem and Kilometergeld, and the tax calendar.
- `get_kleinunternehmer_limit` serves Austrian small businesses as well as German ones (§ 6 Abs 1 Z 27 UStG): turnover
  by the day of supply against 55,000 € (`nextYearLimit`) and 60,500 € (`limit`, with the 10 % tolerance). A Polish
  company is still refused. The `tax-report` skill reads the Austrian stages. `list_tax_reports` takes the Austrian
  report types `U30` (UVA), `U13` (ZM) and `U1` (annual VAT return).
- Polish sole traders and limited companies: the PL_KPIR and PL_FULL charts have account 423 for the leasing and hire of
  a vehicle, which deducts half the VAT like fuel (420). On PL_FULL an instalment counts in full for the CIT, not at the
  75 % of the running costs on 420; the limit by the car's value is not applied. `list_company_categories` and
  `create_company_category` say which share of VAT a Polish expense category deducts; a sub-account such as `423-1` takes
  the share of the account above it.
- German payroll: `discard_payroll_month` deletes an unapproved month's draft calculation, its postings and a draft Lohnsteuer-Anmeldung that includes it, after the user confirms. The latest month goes first. `get_payroll_person` returns `historyLock`, which says why a person's inputs are locked: draft months (listed latest first, to discard), dated records, or approved history. The `run-payroll-month` skill offers the discard instead of sending the user to support. `record_tax_profile_change` takes `HEALTH_FUND_NOTICE` with `health_insurance_extra_rate`: a voluntarily GKV-insured director's new Zusatzbeitrag from a month on, keeping the tax data in force.
- Polish cash report (raport kasowy) for a spółka's full books:
  `get_polish_cash_report` reads account 100, or one cash desk under it such as
  `100-1`, for a period: KP/KW rows numbered per year, the opening balance from
  the BO, a running and closing balance, and the days a cash desk ended below
  zero. Read only; PL_FULL companies only.
- `list_payment_accounts` (German companies) lists the accounts a bill can be
  paid from, with the `account_id` that `pay_bill` takes. When Qonto is
  connected only through its read-only integration, the answer also holds
  `qonto_payments` with a `connect_url` to the Qonto panel's "Connect for
  payments" (Open Banking, payments only). The assistant offers it when the
  user wants to pay from Qonto, instead of saying Qonto can't pay.
  `create_bill` says a transfer to bank details from a screenshot or text is
  paid as a bill.
- `pay_bill` takes an optional `payee_name`: the account holder's name when the
  bank knows the payee by another name than the vendor (German banks check the
  name against the account holder). The bill and the vendor keep their names.
- The `run-payroll-month` skill says the payroll add-on covers up to 50 people;
  for more, the user talks to sales.
- Sign-in from Mistral Vibe, Perplexity and Microsoft Copilot Studio: Norman's
  OAuth accepts their documented callbacks (Vibe's
  `callback.mistral.ai/v1/integrations_auth/oauth2_callback`, Perplexity's
  `www.` and `enterprise.perplexity.ai/rest/connections/oauth_callback`, and a
  Copilot Studio connector's own `global.consent.azure-apim.net/redirect/…`).
  Perplexity registers as a public client but needs a secret, so its
  registrations get a `client_secret_post` client. Copilot Studio connects with
  the Dynamic discovery OAuth type; its Manual type sends no PKCE.
- Polish bookings follow the document-first engine: `pay_booking` and
  `record_booking_payment` describe a Polish booking that stays (a payment of
  all of it merges in, part payments, a split payment and an overpayment settle
  it), amounts are in the company's currency, and `unlink_payment` on a merged
  Polish booking splits it again. The Reconciliation Cockpit no longer asks a
  payment that settles open bookings for a document or a category.
- Cost centers (Kostenstellen; MPK in a Polish journal): `list_cost_centers`,
  `create_cost_center` and `update_cost_center` (rename, archive). A booking
  takes one by its `cost_center_1_id` (and `cost_center_2_id`, KOST2) on
  `create_transaction`, `update_transaction`, a split line in `items` and
  `create_manual_ledger_entry`.
- Skills: the German Founder Edition costs 299 € plus VAT for its first 12
  months (`company-incorporation`).
- The bookkeeping bot in chat: `start_bookkeeping_run` checks a month, a
  quarter or a year against the documents, fixes what they prove, confirms what
  is right and asks about the rest; the person answers, undoes a row or the
  whole run. An office runs it for its clients. Skill `bookkeeping-bot-run`.
- An accounting office's chat knows where it is. `get_office_context` (offices
  only) says which office the person works for, whether a Polish biuro
  rachunkowe or a German Steuerberatung, their role and the client last worked
  on, and how to begin in that office's terms. The instructions tell the model
  to call it first.
- An office names its client on every call, reads included. A call without
  `company_id` returns `client_required` with the client last worked on and
  the office's clients to ask about, instead of reading whichever client
  another chat left active. For an office, `company_id` is required in the
  tool list too. `list_companies` says when the account is an office's.
  Owners are unchanged.
- Accounting offices get a view of their own: `open_office_portal` shows the
  clients the person handles with where each stands last month (the ones that
  need the office first), and "Work on this client" picks one for the chat
  (the active company, and the client's id in the view's context for every
  later call). `get_office_portal_data` returns the same as data.
- An office's own bots (on in production since 2026-12-01; `NORMAN_MCP_OFFICE_BOTS=0`
  takes them away): `list_office_bots` with one queue of what
  waits for the office, `decide_office_bot_step`, `run_office_bot`,
  `switch_office_bot`, `create_office_bot`, `update_office_bot`,
  `delete_office_bot`, `get_office_bot`, `get_office_bot_run` and
  `set_office_bot_client_note`, plus the skill `office-bots`. In the office
  view, the Bots part switches a bot, runs it now and decides waiting steps;
  an OK before a step that sends, pays or files takes a second click.
- Invoice to payment is told who to invoice and what to bill before it starts:
  `start_workflow` and `schedule_workflow` take `client_id` (from
  `list_clients`) and `lines`, the user's own words. Without them the run is
  refused with code `invoice_scope_required`, and the assistant asks the user.
  A monthly schedule keeps them, so changing only its timing needs neither.
- Skills: a GmbH or UG that Norman did not form names its Handelsregister date
  on Account → Plan for the Founder Edition (`company-incorporation`), and a
  pure holding can take the Holding plan there (`tax-report`).
- Accounting offices, second step:
  - A Polish office files a client's JPK_V7 as its attorney with a qualified
    signature: `prepare_client_jpk_signing` hands out the metadata to sign as a
    10-minute link (`get_client_jpk_filing_file`, also for the UPO);
    `request_signed_jpk_upload` takes the signed file back; and
    `submit_client_jpk_signed` sends it after the accountant's yes.
  - A client's own people and what they may open: `list_client_people`,
    `invite_client_person`, `update_client_person_access`,
    `remove_client_person` and `cancel_client_person_invitation`.
  - `ask_client_for_plan` asks a client to choose a plan, and
    `start_client_company` starts a new sp. z o.o. or JDG for a client.
- Accounting offices run their clients from the chat as from the office portal:
  the team (`get_firm_team`, `invite_firm_member`, `update_firm_member` with
  access none/read/write per part of the books, `remove_firm_member` with a
  hand-over, `set_member_clients`, `assign_clients_to_member`,
  `set_client_handlers`, `cancel_firm_invitation`); new clients (`add_client`
  with its tax setup, `look_up_polish_clients` on the White list,
  `import_clients`, `invite_client_owner` and its 7-day rule,
  `cancel_client_owner_invitation`); a Polish office's month
  (`list_polish_clients_jpk`, `prepare_client_jpk` for the owner's approval,
  `get_client_jpk_runs`, `approve_client_jpk_for_owner` as the client's
  attorney, `answer_client_power_of_attorney`, `list_client_ksef`,
  `connect_client_ksef`); and the inbox across clients
  (`list_client_conversations`, `start_client_conversation`,
  `archive_client_conversation`, `list_document_requests`,
  `request_documents_from_clients`, `update_document_request`,
  `cancel_document_request`). New skills `pl-office-month`, `office-team` and
  `office-client-onboarding`; the `ta-*` skills work per client of the office.
- The advisor inbox and client conversations read the API's answers correctly:
  conversation ids, unread counts and the clients needing attention were empty.
- Accounting offices (tax advisor accounts) never write into the wrong client:
  every tool on one company takes `company_id`, an office's write without it is
  refused (`client_required`), and every result about a client names it in
  `activeClient`. An office sees its own tools and no longer the tools only a
  company's own people use; a company's own people no longer see the office
  tools. The server instructions explain how an office works across clients.
- `submit_feedback`: an agent reports where a Norman tool fell short (a wrong
  result, a missing filter or tool, an error, a misleading description) with a
  proposed fix, after the user agrees. The Norman team gets the report and
  fixes the tools from it.
- Payroll: `create_payroll_person` adds a managing director or an employee,
  a minijob included; its answer withholds the identifiers like every payroll
  tool. `update_employer_payroll_setup` takes `single_establishment`, `note` and
  the U1 flat surcharge, and works for a first setup. `record_minijob_details`
  explains a person without the minijob insurance profile instead of passing on
  the API's request for health fund data.
- DATEV booking batches of online shops and ERP tools (pathway, JTL-Wawi and
  similar) into the GmbH/UG ledger, OSS sales included:
  `preview_datev_batch_import`, `apply_datev_batch_import` (after the user
  confirms), `set_datev_batch_vat_rates`, `list_datev_batch_imports` and
  `delete_datev_batch_import`. `request_datev_file_upload` opens an in-chat panel for
  the batch files (CSV, TXT or ZIP) that books nothing and hands each file to the import.
- German partnerships (GbR, eGbR, PartG): the company details describe
  `isPartnership`, `partnershipForm` and `partnershipIncome`; new read-only
  tools `list_partnership_partners` and `get_partnership_profit_key`; the tax
  report tools know the Feststellungserklärung (`PARTNERSHIP_ASSESSMENT`) and
  never offer a partnership an income tax return.
- The server source moved to a private repository. This repository keeps the
  documentation, skills and client manifests, and is updated with each release.
- The local `norman-mcp-server` package on PyPI is no longer updated. Connect
  to the hosted server with OAuth instead; see [Connect your AI client](docs/connecting.md).
- Several businesses of one person (German Freiberufler and Gewerbetreibende):
  the new read-only tool `get_vat_entrepreneur` says whether they file one
  UStVA, annual VAT return and ZM from a main business, and which one.
  `company://current` names the main business of a grouped company, and the
  `tax-report` skill (1.3.0) never files a member's VAT itself.
  `submit_tax_report` explains the 409 for a return already filed from another
  company and takes `replace_filed_return`, which files an income tax return in
  place of the first only after the user confirms it; a VAT return has no
  override.

## 0.5.0 (2026-10-20)

- Polish bookkeeping: KPiR for JDG, full books for sp. z o.o., JPK registers,
  estimates and filing status.
- Complete Ledger export, DATEV preflight and an EXTF reader.
- Client and tax advisor messaging, and an advisor signature inbox.
- Partial invoice payments with `link_transaction` and a new
  `record_invoice_payment` tool.
- Switch UStVA and ZM filing reminders on or off from the assistant.
- Resend the email confirmation, and tell an unconfirmed email apart from a
  missing plan.

## 0.4.0 (2026-10-06)

- Payroll: 31 tools for the monthly payroll run, private by default.
- Norman workflows: start them from any MCP client, answer their questions and
  schedule them.
- Norman Inbox with bookkeeping tasks and approvals, live refresh and opt-in
  workflow events.
- Recurring invoices as a template and a rule; open and overdue invoices can
  be edited.
- Client emails and payment reminder rules.
- Finanzamt finder from the BZSt directory.
- `list_companies` for owners of several companies.
- Flat-rate deductions.
- Moved to MCP SDK 2 with isolated request identity.

## 0.3.0 (2026-09-27)

- Interactive accounting apps inside the chat: Document Review, Reconciliation
  Cockpit, Ledger Explorer and tax preview.
- Company accounting workspace, opening balances and cutover workflow.
- Products and services catalog, invoice templates, cancellations, credit
  notes and delivery notes.
- Contract-to-invoice and ongoing recurring invoices.
- E-Bilanz account assignments.
- Structured document upload.
- Gemini, Grok and Perplexity distribution.
