# Changelog

Changes to the hosted Norman MCP server at `https://mcp.norman.finance/mcp`.
The full list of tools is in [docs/tools.md](docs/tools.md).

## Unreleased

- `list_tax_reports` marks an open German annual return (EÜR, income, trade and corporate tax) with `storedFigures`: the
  list holds the figures of the last nightly run, `get_tax_report` works them out from today's books.
  `trigger_datev_export` says why the export panel can count more bookings than a search of the same dates.
- `list_ledger_open_items` lists everything still open on `date_to`, also invoices and bills of earlier years.
  `date_from` changes nothing. Needs the API's open items as of a day.
- German companies: a filed UStVA is marked as paid when the bank feed has a payment to the Finanzamt with exactly its
  amount. `get_vat_return_payment` shows the linked payment or the one Norman is unsure about, `set_vat_return_payment`
  links it or takes it away after the user's answer. Needs the API's VAT return payments.
- `get_polish_jpk_register`, `explain_tax_report` and the JPK readiness skill say where a correction counts: one that
  lowers a sale is in the JPK_V7 of the month it was issued, not of its invoice. Before, assistants called the invoice's
  month wrong.
- `list_tax_reports` and `get_tax_report` mark an open German ZM of a period without sales to businesses in other EU
  countries with `nothingToReport`. None is filed for it (§ 18a UStG) and the app does not show it. Before, assistants
  called it open and due. The financial overview and the event `tax_report.deadline_approaching` leave it out.
- `get_invoice` finds a document by a number with slashes again (`FV/0012/10/2026`, usual in Poland). The check of ids
  refused such a number before the search.
- `get_cash_forecast` counts the VAT of finished periods for Swiss, Austrian, Czech and Dutch businesses, and the direct
  federal tax of a Swiss GmbH or AG. Needs the API's forecast taxes of these countries.
- Austrian and Dutch companies pay suppliers' bills by SEPA transfer: `list_payment_accounts`, `pay_bill`,
  `cancel_bill_payment` and `send_payment_run` serve them like German ones. The first three refuse a company of another
  country with `country_without_bill_payment` (before: `german_company_required`). Needs the API's bill pay for Austria
  and the Netherlands.
- Swiss companies: `scan_bill_document` reads the QR code of a supplier's bill and says in `paymentCode` how;
  `get_payment_run_bank_file` makes a pain.001 file for e-banking and takes `payer_iban`, the account to debit. Norman
  sends no payment. `get_bill` warns of a reference that does not fit the account. Needs the API's Swiss bill files.
- `list_company_categories`: `search` also takes an everyday word in the owner's language, such as "Porto", and returns the
  account the company books it on. `categorize_transaction` answers such a word the same way. Needs the API's everyday
  words.

Older changes are in the [history of this file](https://github.com/norman-finance/norman-mcp-server/commits/main/CHANGELOG.md).
