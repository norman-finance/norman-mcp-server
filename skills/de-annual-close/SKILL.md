---
name: de-annual-close
description: Germany only. Prepare a GmbH's or UG's annual close (Jahresabschluss) in Norman - the close workspace, the workbook (SuSa, Bilanz, GuV, blocking checks), closing entries such as provisions and accruals (Rückstellungen, Rechnungsabgrenzung), depreciation from the asset register, and E-Bilanz positions. Use for "Jahresabschluss vorbereiten", "Rückstellung buchen", "E-Bilanz Zuordnung", "close the year". Locking the year and sending the E-Bilanz stay in Norman.
version: 1.0.0
disable-model-invocation: true
argument-hint: "[fiscal year]"
metadata:
  openclaw:
    emoji: "📘"
    homepage: https://norman.finance
    requires:
      mcp:
        - norman-finance
---

Help a German GmbH or UG prepare its year in Norman. Facts only: Norman gives no tax advice, and the user decides every closing entry.

## 1. Check first
- `get_company_details`: Germany, a GmbH or UG on SKR03 or SKR04 with the ledger, and its fiscal year.
- Go through the `year-end-accounting-check` steps first: open items, missing receipts, the year's returns. Gaps there change everything below.
- `list_annual_closes`: is there a workspace for the year, and is it Draft, locked or submitted? A locked or submitted year is not changed here.

## 2. The workspace
- None yet: `create_annual_close` with the fiscal year's first and last day. It makes a Draft and locks or submits nothing.
- `get_annual_close_workbook`: SuSa, Bilanz, GuV, BVV and the blocking validations. Start with the validations; each names what is missing.
- `get_ledger_balance_sheet` and `get_ledger_profit_and_loss` for the year, with the previous year, show the change line by line.

## 3. Closing entries
- The entries the user names: provisions (Rückstellungen for the annual accounts, trade tax, corporate tax, invoices still to come), accruals and deferrals (Rechnungsabgrenzung), reclassifications. Ask for each amount and both accounts; never estimate a provision for the user.
- `create_annual_close_entry` with `debit_code`, `credit_code`, the amount, a memo and the last day of the year as booking date. A provision, accrual or reclassification has no VAT effect: pass `tax_treatment` DOMESTIC_NO_VAT, or a posting on a revenue or expense account counts in the VAT returns.
- A correction with VAT is no closing entry: book it in the journal with its tax data (`create_manual_ledger_entry`).
- An entry posted without the right treatment: `update_annual_close_entry`.
- Accounts: `list_chart_of_accounts`; `search_skr_by_code` for one not in the chart yet.

## 4. Depreciation
- The AfA comes from the asset register (`list_assets`, the `fixed-assets` skill). An asset missing there has no AfA in the close. Depreciation written from the register is changed on the asset, not with a closing entry.

## 5. E-Bilanz positions
- Each account with a balance needs an E-Bilanz position. A code outside the SKR standard has none by itself and blocks the E-Bilanz.
- `get_ebilanz_positions` with the fiscal year, the account type and the code: the positions it may take, its automatic and its current assignment.
- After the user picked the position: `update_chart_of_accounts_account` with `ebilanz_assignment`.

## 6. Tax balance
- `taxBalance` of the workbook is there when the tax balance sheet differs from the books: `taxNetIncome` is the result the corporate and trade tax returns start from, `rows` the differences.
- A row with `automatic` was added by Norman. Self-created intangible assets (own software, SKR03 0043-0048, SKR04 0143-0148) stay in the books but not in the tax balance (§ 5 Abs. 2 EStG). Nothing to enter for them; software bought from someone else belongs on its own account (SKR03 0027, SKR04 0135).
- Other differences are entered by the user under **Tax balance differences** in Norman's annual close.

## 7. Hand over
- Report the blocking validations left, the closing entries (accounts, amounts, VAT treatment), the year's profit or loss, and the accounts without a position.
- Locking the year and sending the E-Bilanz happen in Norman's annual close. The corporate and trade tax returns: the `tax-report` skill.

Rules:
- Never lock, submit or file from the chat, and never post an entry the user did not confirm.
