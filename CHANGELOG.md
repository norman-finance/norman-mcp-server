# Changelog

Changes to the hosted Norman MCP server at `https://mcp.norman.finance/mcp`.
The full list of tools is in [docs/tools.md](docs/tools.md).

## Unreleased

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
- German payroll: a new employee fills in their own details. `invite_new_hire` emails them, `list_new_hires` shows who has
  sent what, `add_new_hire_to_payroll` adds them; `reopen_new_hire_details` and `withdraw_new_hire_request` take it back.
  The Steuer-ID, birth data, address and bank account never come back through a tool, and nobody but the person sees their
  answers before they send them.
- The new employee does their part in their own Claude or ChatGPT: `get_my_payroll_details`, `update_my_payroll_details`
  and `submit_my_payroll_details`. They enter the Steuer-ID, insurance number and IBAN in Norman. Needs the API's payroll
  onboarding.
- Austrian companies: `get_firmenbuch_file` gives a Kleinstkapitalgesellschaft its annual accounts as a checked file for
  the Firmenbuch. The user uploads it. Needs the API's links to that file.

Older changes are in the [history of this file](https://github.com/norman-finance/norman-mcp-server/commits/main/CHANGELOG.md).
