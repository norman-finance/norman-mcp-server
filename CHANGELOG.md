# Changelog

Changes to the hosted Norman MCP server at `https://mcp.norman.finance/mcp`.
The full list of tools is in [docs/tools.md](docs/tools.md).

## Unreleased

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
- Polish white list: the texts of `get_payment_run_bank_file` follow the law of 2027 (Dz.U. 2026 poz. 1371). Only an invoice
  issued before 1 January 2027 loses the cost deduction when an account not on the list is paid more than 15,000 PLN; the
  liability for the supplier's VAT stays. The bookkeeping bot's question `white_list` is described, with its new answer
  `not_reported`. Needs the API's white list question for invoices of 2027.
- American companies: `list_tax_reports` takes `US_INCOME`, `US_SALES_TAX` and `US_STATE_INCOME`; the new
  `set_american_return_form` stores how an LLC is taxed and `get_american_return_worksheet` links to the PDF for the
  accountant. The Ledger tools that read work on the charts US_SP and US_CO. Needs the API's American returns.

Older changes are in the [history of this file](https://github.com/norman-finance/norman-mcp-server/commits/main/CHANGELOG.md).
