# Changelog

Changes to the hosted Norman MCP server at `https://mcp.norman.finance/mcp`.
The full list of tools is in [docs/tools.md](docs/tools.md).

## Unreleased

- `update_document_vat_statement` takes `half_proportion`: a car used also privately that serves both taxed and VAT-exempt
  sales deducts the year's proportion of half the VAT. Needs the API's new share.
- A change that takes longer than the server waits no longer answers "try again later". It says that Norman goes on with
  it, that a look right after may still show the old state, and not to repeat it.
- Austrian companies: `get_rzl_file` links to a period's bookings for the tax adviser's RZL. Needs the API's RZL export.
- `list_invoice_email_templates`, `save_invoice_email_template` and `reset_invoice_email_template` take Czech, French,
  Dutch and Swedish.
- `record_invoice_payment` takes a part `amount` in every country, and `link_transaction` leaves an invoice open for the
  rest of a part payment; a cancellation or credit note takes its refund. Needs the API's part payments in every country.
- The new `get_receipts_inbox` returns the company's receipts address and, for its owner, the confirmation links Gmail
  mailed there when a mailbox asked to forward to it. Needs the API's Gmail forwarding requests.
- `create_invoice`, `update_invoice` and `create_offer` take `order_reference`: the order number the client issued. It is
  printed on the PDF and sent in the e-invoice (EN 16931 BT-13), over Peppol and in KSeF. The invoice made from an offer
  keeps it; a copied or recurring invoice starts without one. Needs the API's order number on invoices.
- British companies: eight `calculate_uk_*` tools, in pounds and by tax year. The company context names the British chart,
  VAT rates and numbers; the `tax-report` skill has the rules and deadlines at HMRC and Companies House.
- The overview PDF of a Dutch return no longer names the Pro plan: the plan depends on the legal form. A refusal names
  the plan and says when it comes with yearly billing only.
- British limited companies: the Ledger tools that read (journal, account balances, account, open items, profit and loss,
  balance sheet, cash book) open for a company on the chart GB_LTD, with the statements in the small companies' formats
  of the Companies Act 2006. The new `get_british_financial_years` lists the company's own financial years, and
  `set_british_financial_year` sets the month they end with and the day of the incorporation. Norman files nothing in the
  United Kingdom. Needs the API's British company ledger.
- Founding an Austrian GmbH or FlexCo: `get_austrian_founding_papers` gives a one-hour link to a filled-in PDF: the data
  for the notary, the form NeuFö 2 that waives the court fees, or the questionnaire Verf 15 for the Finanzamt. Norman
  founds nothing and sends nothing. It asks for no social insurance number. Needs the API's Austrian company founding.

Older changes are in the [history of this file](https://github.com/norman-finance/norman-mcp-server/commits/main/CHANGELOG.md).
