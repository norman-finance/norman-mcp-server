# Changelog

Changes to the hosted Norman MCP server at `https://mcp.norman.finance/mcp`.
The full list of tools is in [docs/tools.md](docs/tools.md).

## Unreleased

- A changed booking says that the ledger follows by itself. Norman posts a booking from its category in the background,
  so the ledger read right after `update_transaction` can still show the old posting for a few minutes. The result now
  carries a `ledger` note, and `create_manual_ledger_entry`, `list_ledger_journal` and `get_ledger_account` say the same:
  change the booking, never correct its posting by hand, or it counts twice.
- British companies: supplier bills by sort code and account number. `create_bill`, `update_bill`, `create_recurring_bill`,
  `update_recurring_bill`, `create_vendor` and `update_vendor` take both numbers, and `scan_bill_document` reads them.
  `get_payment_run_bank_file` makes the upload file for Bankline (NatWest, RBS, Ulster Bank), Metro Bank or Santander
  Connect, or a payment list for every other bank. The bills stay open until the payments appear in the company's bank
  transactions. Needs the API's British bill files, which stay off until the United Kingdom's row has them.
- Starting a business in Czechia and the Netherlands: four tools fill in the papers as a PDF and give a one-hour link.
  `get_osvc_registration_form` has the uniform registration form (JRF) of an OSVČ and the consent of the seat's owner,
  `get_sro_founding_papers` what a notary and the trade office need for an s.r.o. `get_eenmanszaak_registration_papers`
  has the answers KVK asks for, `get_bv_founding_papers` the data for the notary of a bv, and both KVK's consent form
  for the address and the registration as an employer. Norman founds and registers nothing: the person signs the papers
  and hands them in. No tool asks for a rodné číslo or a BSN. Needs the API's Czech and Dutch founding papers.
- Austrian sole traders: `get_verf24_file` gives a one-hour link to the Verf 24, the form with which a new business
  registers with the Finanzamt, filled in as a PDF. The person signs and sends it. The social insurance number is
  written into the PDF or entered in Norman, never in the chat. Needs the API's Austrian founding form.
- Swiss companies: the net tax rate method, corrections and the annual reconciliation of the VAT return.
  `update_tax_setting` takes `net_tax_rate` and `net_tax_activity`, and the return and its file then follow that rate.
  The new `correct_swiss_vat_return` opens a filed MWST again, and `get_filed_report_changes` shows what changed since.
  `list_tax_reports` takes the type `MWST_YEAR` (Jahresabstimmung), whose file `get_swiss_vat_file` gives too.
  `get_kleinunternehmer_limit` reads the turnover of a Swiss business without VAT against 100,000 francs. Needs the
  API's Swiss net tax rate.
- An account whose set-up in Norman is not finished says so: the results of a company's own tools carry `accountSetup`
  with the link to finish it and what to tell the person, once in a conversation. For a Polish company the assistant asks
  for the NIP first and puts it at the end of the link. Only the owner of the company gets it, and it stops within half a
  minute of the set-up being finished. The answers themselves stay as they are.
- A refusal of the plan (`subscription_required`, `trial_ended`) carries `plansUrl`, like a used-up allowance: the plan page
  of the refused company, and in ChatGPT, Codex and apps Norman cannot name the public page about the plans.
  `get_financial_overview` passes such a refusal on when the plan opens none of its sections.
- Austrian GmbH and FlexCo: `record_austrian_dividend` books a profit distribution with the KESt withheld from each
  recipient, `list_austrian_dividends` reads them with the day the declaration is due, `get_ka1_file` gives a one-hour
  link to the Ka 1 for the upload in FinanzOnline and `mark_austrian_dividend_filed` records that upload. Norman sends
  nothing itself. The social insurance number of a managing director is entered in Norman, never in the chat. Needs the
  API's Austrian dividends.
- Swiss companies: the VAT return (MWST-Abrechnung, effective method). `list_tax_reports` takes the type `MWST`,
  `get_tax_report` shows it box by box, and the new `get_swiss_vat_file` gives the XML file (eCH-0217) the owner uploads in
  the ePortal of the Federal Tax Administration. `mark_tax_report_filed_elsewhere` records the filing. Needs the API's
  Swiss VAT return, and a paid plan for the file.
- Swiss GmbH and AG: the Ledger tools that read (journal, account balances, account, open items, profit and loss,
  balance sheet) serve a company on the CH_KMU chart, with the Bilanz and the Erfolgsrechnung of the Code of
  Obligations (Art. 959a and 959b OR). The company context says what a Swiss company has. Needs the API's Swiss ledger.
- Invoices print on the company's own letterhead. `get_invoice_settings` lists the uploaded `letterheads`, and a
  document design takes `letterhead` (one of them, or null) and `show`, a switch for each part that prints: logo and
  name, sender line, business address, bank details, tax numbers, fold marks, page numbers, and the number, description
  and VAT rate of a line. Uploading a letterhead and setting its space stays in the Norman app. Needs the API's
  letterheads, and a paid plan.
- `create_invoice`, `create_offer`, `create_recurring_invoice` and their updates take `subject` and `opening_text`. Both,
  like `payment_terms` and `notes`, may hold `{contact_person}`, `{client_name}`, `{invoice_number}`, `{service_date}`,
  `{invoice_due_date}` and `{full_name}`. `update_invoice_settings` saves all four as `default_texts`. `create_invoice`
  and `create_recurring_invoice` now leave out payment terms and notes that were not given, so that a new invoice takes
  the saved ones; before, they sent them empty.

Older changes are in the [history of this file](https://github.com/norman-finance/norman-mcp-server/commits/main/CHANGELOG.md).
