# Changelog

Changes to the hosted Norman MCP server at `https://mcp.norman.finance/mcp`.
The full list of tools is in [docs/tools.md](docs/tools.md).

## Unreleased

- Polish white list: the texts of `get_payment_run_bank_file` follow the law of 2027 (Dz.U. 2026 poz. 1371). Only an invoice
  issued before 1 January 2027 loses the cost deduction when an account not on the list is paid more than 15,000 PLN; the
  liability for the supplier's VAT stays. The bookkeeping bot's question `white_list` is described, with its new answer
  `not_reported`. Needs the API's white list question for invoices of 2027.
- American companies: `list_tax_reports` takes `US_INCOME`, `US_SALES_TAX` and `US_STATE_INCOME`; the new
  `set_american_return_form` stores how an LLC is taxed and `get_american_return_worksheet` links to the PDF for the
  accountant. The Ledger tools that read work on the charts US_SP and US_CO. Needs the API's American returns.
- The new `get_american_books_file` links to the books of a period for the accountant, QuickBooks Online, QuickBooks
  Desktop or another program, and `get_accounting_program_status` says what has not arrived in QuickBooks Online or Xero.
- Invoice lines and products take a sales tax with decimals (8.25). A client takes its `state`, a company its `region`.
- A country without VAT: `get_vat_next_report`, the VAT settings and the VAT workflow are refused with
  `country_without_vat`, and the overviews and the invoice view speak of sales tax. No other country changes.
- The reconciliation view shows each booking's own currency. It said euro for złoty, dollars and pounds.
- `get_tax_report` knows the founding year of a German partnership. Needs the API's founding-year return.
- Austrian companies: with the new `supplier_number` on an Austrian client, `get_einvoice_xml` returns the ebInterface 6.1
  file for e-Rechnung.gv.at. `buyer_reference` takes the body's purchasing group, and the lines of an invoice take
  `order_position`. The user uploads the file. Needs the API's Austrian government invoice.
- `update_transaction` and `pay_booking` say how one payment covers several invoices: an open booking per invoice, each
  paid by the payment with its amount. Lines of one booking share its date and its VAT return.
- `update_document_vat_statement` takes `half_proportion`: a car used also privately that serves both taxed and VAT-exempt
  sales deducts the year's proportion of half the VAT. Needs the API's new share.
- A change that takes longer than the server waits no longer answers "try again later". It says that Norman goes on with
  it, that a look right after may still show the old state, and not to repeat it.
- Austrian companies: `get_rzl_file` links to a period's bookings for the tax adviser's RZL. Needs the API's RZL export.
- `list_invoice_email_templates`, `save_invoice_email_template` and `reset_invoice_email_template` take Czech, French,
  Dutch and Swedish.

Older changes are in the [history of this file](https://github.com/norman-finance/norman-mcp-server/commits/main/CHANGELOG.md).
