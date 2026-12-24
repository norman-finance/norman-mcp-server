# Changelog

Changes to the hosted Norman MCP server at `https://mcp.norman.finance/mcp`.
The full list of tools is in [docs/tools.md](docs/tools.md).

## Unreleased

- The plugin for Claude and Cursor is 1.1.0 and names the six countries: Germany, Poland, Austria, Czechia, the
  Netherlands and Switzerland. Its files follow the rules of the Claude plugin directory: skill descriptions hold plain
  characters instead of escapes, five skills no longer hold a placeholder for arguments, and the month-end demo tables are
  `.txt` files (the content is the same CSV).
- `record_booking_payment` works for companies of every country. It was refused outside Germany, although the API records
  these payments for Polish, Austrian, Czech and Dutch companies too. Its description says first what it does, then what
  happens to the booking in each country.
- `set_dpfo_answers`, `set_dppo_answers`, `set_insurance_statement_answers`, `set_vpb_answers`,
  `set_inventory_count_lines`, `finalize_inventory_count` and `record_booking_payment` are marked as destructive: they
  overwrite saved answers or lines, remove a count's adjustments, or take a booking over. An AI app may ask before it
  calls them.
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

Older changes are in the [history of this file](https://github.com/norman-finance/norman-mcp-server/commits/main/CHANGELOG.md).
