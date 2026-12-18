---
name: pl-year-end
description: Poland only, a spółka z o.o. with full books in Norman (PL_FULL). Get the year ready - the trial balance (ZOiS), the cash report (raport kasowy), closing postings, the financial statement (sprawozdanie finansowe) with its statutory lines, notes and XML issues, and the CIT-8. Use for "sprawozdanie finansowe", "zamknięcie roku", "raport kasowy", "bilans", "year-end Poland".
version: 1.0.0
disable-model-invocation: true
argument-hint: "[rok obrotowy]"
metadata:
  openclaw:
    emoji: "📗"
    homepage: https://norman.finance
    requires:
      mcp:
        - norman-finance
---

Help a Polish sp. z o.o. get its year ready. Facts only: Norman gives no tax advice, and the management board signs and files.

## 1. Check first
- `get_company_details`: Poland, an sp. z o.o. on PL_FULL. A JDG keeps a KPiR or a revenue register instead: read it with `get_polish_tax_book`, and its annual PIT as in the `tax-report` skill.
- The year's gaps first: documents still missing (`find-missing-invoices`) and every month's JPK_V7 (`polish-jpk-readiness`).

## 2. Trial balance and cash
- `get_polish_trial_balance` for the year: opening, turnover and closing balance per account. The opening must equal last year's closing; look at accounts that should be empty at year end, such as clearing accounts.
- `get_polish_cash_report` for the year: the KP and KW rows and the balance of account 100, or of one cash desk such as 100-1. A day below zero means a missing KP or a wrong date: find it before closing.
- A posting to add or correct (accruals, reclassifications): `create_polish_manual_posting` after the user confirms it; a wrong one is undone with `reverse_polish_manual_posting`. `list_polish_ledger_journal` shows what was posted.

## 3. The financial statement
- `list_polish_financial_statements`: the statements prepared in Norman. Draft or closed does not prove a KRS filing.
- `get_polish_financial_statement`: the workbook, the statutory lines (bilans, rachunek zysków i strat), the notes (informacja dodatkowa) and the XML issues. Go through the XML issues one by one; each must be clear before the XML can be filed.
- The category (mikro, mała, pozostała) is the owner's choice recorded on the statement; Norman does not decide eligibility from turnover.
- Preparing, closing and downloading the statement happen in Norman.

## 4. Deadlines (ustawa o rachunkowości)
- Prepared within 3 months of the balance-sheet day (art. 52), approved by the shareholders within 6 months (art. 53), filed with the KRS within 15 days of approval (art. 69). The board members sign it electronically.
- The CIT-8: `list_tax_reports` with report type CIT_8, then `get_tax_report`. The JPK_KR_PD likewise, where the company has one.

## 5. Report
Accounts with an unexpected balance, cash days below zero, XML issues left, the statement's state, and the next deadline with its date.

Rules:
- Never file, sign or approve from the chat: those are the board's and the shareholders' steps.
