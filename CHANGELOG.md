# Changelog

Changes to the hosted Norman MCP server at `https://mcp.norman.finance/mcp`.
The full list of tools is in [docs/tools.md](docs/tools.md).

## Unreleased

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
- The plugin for Claude and Cursor is 1.1.3: its texts name no other server than `https://mcp.norman.finance/mcp`. The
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
- `set_dpfo_answers`, `set_dppo_answers`, `set_insurance_statement_answers`, `set_vpb_answers`,
  `set_inventory_count_lines`, `finalize_inventory_count` and `record_booking_payment` are marked as destructive: they
  overwrite saved answers or lines, remove a count's adjustments, or take a booking over. An AI app may ask before it
  calls them.
- German payroll: `create_payroll_person` no longer takes `tax_id_nr`. The employer enters the Steuer-ID in the Norman
  app, and the answer links to the person's page there. An employee is saved without it, but no month can be calculated
  until it is recorded; `list_payroll_people` and `get_payroll_person` say so in `taxIdRecorded`. Needs the API's
  employees without a Steuer-ID.
- Czech s.r.o.: `set_dppo_answers` takes income taxed abroad and foreign profit shares (`foreign_income`), the research
  and training deductions with what earlier years left of them (`research_costs`, `research_costs_before`,
  `research_group`, `training_claim`, `claims`) and the tax credits (`disabled_staff`, `severely_disabled_staff`,
  `stopped_executions`). The lines of `get_tax_report` and the EPO file follow them. Needs the API's DPPO reliefs.
- Dutch bv: `set_vpb_answers` takes more of the corporate income tax return: whether the participation exemption applies
  (`participations_exempt`), last year's taxable amount for a loss that goes back a year (`last_year_taxable`), dividend
  tax carried forward (`dividend_tax_before`), the assets the investment deduction does not count
  (`assets_without_deduction`), what comes back of it for assets sold (`disinvestment_addition`), the innovation box
  (`innovation_benefits` or `innovation_flat_rate`), and whether the company is in a fiscal unity (`fiscal_unity`) or has
  a financial year other than the calendar year (`other_financial_year`). Needs the API's wider Dutch corporate income tax return.

Older changes are in the [history of this file](https://github.com/norman-finance/norman-mcp-server/commits/main/CHANGELOG.md).
