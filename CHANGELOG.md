# Changelog

Changes to the hosted Norman MCP server at `https://mcp.norman.finance/mcp`.
The full list of tools is in [docs/tools.md](docs/tools.md).

## Unreleased

- `get_invoice` finds a document by a number with slashes again (`FV/0012/10/2026`, usual in Poland). The check of ids
  refused such a number before the search.
- `get_cash_forecast` counts the VAT of finished periods for Swiss, Austrian, Czech and Dutch businesses, and the direct
  federal tax of a Swiss GmbH or AG. Needs the API's forecast taxes of these countries.
- `update_transaction` takes `category_for_all_items`: one category for every line of a split booking in one call. The
  lines keep their amounts, VAT rates and cost centers; a VAT-free category takes their VAT away. Before, an assistant
  had to send all lines again. Needs the API's `category_for_all_items`.
- `pay_booking` and the reconciliation skill say how to book a sale that PayPal, Stripe or a card paid less its fee: the
  sale in full and the fee as an expense. Before, assistants called the sale's euro value wrong.
- `answer_likely_duplicate`: a document that looks like a duplicate of another one is kept and not booked twice. The user
  says whether it belongs to the same booking or is a purchase of its own. Needs the API's `duplicate` endpoint.
- `search_transactions`: `source` also names `orphaned_bank`, the rows on no connected account. With an `iban` the bank
  account was removed and its bookings stayed; without one a statement file or a service such as Stripe brought the row.
- `change_transaction_verification` takes one booking, and its text now says where the user marks many at once: the
  bookings page, filtered by period and status. Before, assistants told users that Norman cannot do that.
- American companies: `list_american_contractors` names whom the business paid for work or rent in a calendar year and who
  gets a Form 1099. `list_tax_reports`, `get_american_return_worksheet` and `mark_tax_report_filed_elsewhere` take the
  year's list, `US_1099`. The owner enters what a Form W-9 says in Norman; Norman files no form. Needs the API's Forms
  1099.
- American companies: `create_asset` and `update_asset` take `american_tax`, what the asset is and whether its cost counts
  in the first year; the API requires it there. `list_assets` shows it as `taxTerms`. An LLC or a corporation closes its
  calendar year with the annual close tools; a sole proprietor has no close. Needs the API's American depreciation and
  year-end close.
- American companies: `get_income_estimate` estimates the federal tax of a sole owner or a C corporation on the profit so
  far, with the four payments to the IRS and their days, and takes the `year`. A company of a country without an estimate
  is refused with `country_without_income_estimate` (before: `austrian_czech_or_dutch_company_required`). Needs the API's
  American tax estimate.

Older changes are in the [history of this file](https://github.com/norman-finance/norman-mcp-server/commits/main/CHANGELOG.md).
