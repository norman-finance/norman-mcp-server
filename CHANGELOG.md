# Changelog

Changes to the hosted Norman MCP server at `https://mcp.norman.finance/mcp`.
The full list of tools is in [docs/tools.md](docs/tools.md).

## Unreleased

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
- A changed booking says that the ledger follows by itself. Norman posts a booking from its category in the background,
  so the ledger read right after `update_transaction` can still show the old posting for a few minutes. The result now
  carries a `ledger` note, and `create_manual_ledger_entry`, `list_ledger_journal` and `get_ledger_account` say the same:
  change the booking, never correct its posting by hand, or it counts twice.
- British companies: supplier bills by sort code and account number. `create_bill`, `update_bill`, `create_recurring_bill`,
  `update_recurring_bill`, `create_vendor` and `update_vendor` take both numbers, and `scan_bill_document` reads them.
  `get_payment_run_bank_file` makes the upload file for Bankline (NatWest, RBS, Ulster Bank), Metro Bank or Santander
  Connect, or a payment list for every other bank. The bills stay open until the payments appear in the company's bank
  transactions. Needs the API's British bill files, which stay off until the United Kingdom's row has them.

Older changes are in the [history of this file](https://github.com/norman-finance/norman-mcp-server/commits/main/CHANGELOG.md).
