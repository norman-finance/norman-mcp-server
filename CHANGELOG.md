# Changelog

Changes to the hosted Norman MCP server at `https://mcp.norman.finance/mcp`.
The full list of tools is in [docs/tools.md](docs/tools.md).

## Unreleased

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
- A credit note or a cancellation says what it changes on the invoice it corrects, in `changeOfTheInvoice`: the total and
  each VAT rate with a plus or a minus, and whether it takes off the whole invoice. Its own amounts keep the opposite
  sign, because Norman stores what a correction takes off.
- German companies can keep a driving logbook (Fahrtenbuch) for their cars: `get_driving_logbook`, `save_logbook_car`,
  `add_logbook_trip`, `correct_logbook_trip`, `remove_logbook_trip` and `get_driving_logbook_file`. Saved trips are
  locked; a correction or removal stays visible with its date. The page is in no menu of the web app:
  `get_driving_logbook` returns its link. Needs the API's driving logbook.
- When the month's AI allowance is used up and a plan has more changes, the refusal links to the plans: `plansUrl`, and
  the same address in the text. It is the company's plan page in Norman; ChatGPT and Codex get the public pricing page.
- **Changed, may need an update on your side:** `start_workflow` and `schedule_workflow` are gone. Each workflow has its
  own two tools now: `start_month_end_close`, `start_monthly_reconciliation`, `start_vat_readiness`,
  `start_invoice_to_payment` and `start_client_document_requests`, and the same five with `schedule_`. Each takes only
  what its workflow needs. An automation that calls one of the old names, for example in n8n, gets "unknown tool" until
  it calls the new one. Schedules made before keep running. Workflows a company wrote itself (`list_workflows` still
  shows them) and Norman's guided setups are started in the Norman app.
- Polish payroll: `create_polish_payroll_person` and `update_polish_payroll_person` no longer take `pesel`. It is
  entered in the Norman app; `peselRecorded` says whether it is there.
- Czech sole traders: `set_insurance_statement_answers` no longer takes `months`, `side_reasons` and `sickness_insured`,
  which ask about sick pay, maternity and disability. The owner answers them on the statement's page in Norman. A report
  read by a tool withholds them: of a month only its kind remains.
- The resource `taxes://list` withholds rodná čísla and birth dates of a Czech DPFO, as `list_tax_reports` does.
- **Changed:** `connect_client_ksef` no longer takes a KSeF token. It returns the link to the page of the Norman app
  where a Polish office enters its clients' tokens, so a token never passes through the chat.
- The plugin for Claude and Cursor is 1.1.4: no skill asks for a token in the chat, and the README says so.
- The plugin for Claude and Cursor 1.1.3: its texts name no other server than `https://mcp.norman.finance/mcp`. The
  calculators are tools of that server; the five n8n examples for the separate calculator server left this repository.
  The README says that you confirm every payment at your bank.
- The plugin for Claude and Cursor 1.1.2: the README says that answers are not tax advice and that some of them
  promote Norman's own plans and services. The skills `tax-report` and `tax-deduction-finder` say the first one too.
- The plugin for Claude and Cursor 1.1.1 names Norman's privacy policy, and the README's film moved out of it to
  the public repository's `media` branch. The Claude plugin directory took bytes of the film for a shell command.
- The plugin for Claude and Cursor 1.1.0 names the six countries: Germany, Poland, Austria, Czechia, the
  Netherlands and Switzerland. It is for entrepreneurs and their accountants. Its files follow the rules of the Claude
  plugin directory: skill descriptions hold plain characters instead of escapes, five skills no longer hold a placeholder
  for arguments, and the month-end demo tables are `.txt` files (the content is the same CSV).
- `record_booking_payment` works for companies of every country. It was refused outside Germany, although the API records
  these payments for Polish, Austrian, Czech and Dutch companies too. Its description says first what it does, then what
  happens to the booking in each country.

Older changes are in the [history of this file](https://github.com/norman-finance/norman-mcp-server/commits/main/CHANGELOG.md).
