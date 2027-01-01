---
name: categorize-transactions
description: Review and categorize uncategorized bank transactions, match them with invoices, and verify bookkeeping entries. Use when the user wants to review transactions, categorize expenses, do bookkeeping, or reconcile their bank account.
version: 1.4.0
metadata:
  openclaw:
    emoji: "🏷"
    homepage: https://norman.finance
    requires:
      mcp:
        - norman-finance
---

Help the user categorize and organize their bank transactions.

## First: determine account type and country

Call `get_company_details` and check `isSme`, `country` and `usesCompanyChart`:
- **Freelance** (`isSme: false`, `usesCompanyChart: false`): Use `categorize_transaction` — AI detects the freelance category automatically.
- **JDG** (`isSme: false`, `country: PL`, `usesCompanyChart: true`): a Polish sole trader books on its own PL_KPIR chart, never on the freelance categories. Its tax book is the KPiR, or on the ryczałt the revenue register; the account decides the KPiR column. Use `list_company_categories` and assign the account with `update_transaction` (`company_category_id`). A car's leasing or hire goes on 423 (Leasing i najem pojazdu), fuel on 420, service on 421: these accounts deduct half the VAT by themselves, as the company's vehicle setting says, so do not state the share on each document.
- **GmbH / UG** (`isSme: true`, `country: DE`): Use `list_company_categories` to find DATEV categories: `search` takes a code, a name or an everyday word such as "Porto". If the right category isn't provisioned, use `search_skr_by_code` or `suggest_skr_category` to search the full SKR catalog, then `create_company_category` to add it.
- **Sp. z o.o.** (`isSme: true`, `country: PL`): full books on the PL_FULL chart of accounts (Zakładowy Plan Kont), not a KPiR. Use `list_company_categories` with `chart_template: "PL_FULL"` and assign the account with `update_transaction`. The SKR tools are German and not available for it; if no PL_FULL account fits, ask the user which account to use. A car's leasing or hire goes on 423 (Leasing i najem pojazdu), its fuel, service and other running costs on 420: both accounts deduct half the VAT by themselves, as the company's vehicle setting says.

## Transfers between own accounts

With automatic categorization on, a bank import books a German company's payment to or from another of its connected accounts by IBAN: on `Internal transfer` for a freelancer or trader, on `Transfers between own accounts` for a GmbH or UG. These rows carry no VAT and do not change profit. Leave them there unless the user says the payment is something else.

In Poland the account is 141 (sp. z o.o.: Środki pieniężne w drodze). Norman cannot see a transfer to or from an own account that is not connected, often the VAT account (rachunek VAT, split payment), and may book it as a sale. When the user says the money only moved between the company's own accounts, save `company_category_id` "141"; cash an sp. z o.o. paid in or took out is "100" (Kasa). An sp. z o.o.'s 100 and 141 show `isBookable` false and are missing in `list_company_categories`, but `update_transaction` takes them. The booking then has no VAT and no longer blocks the JPK_V7.

## Money that passes through a Polish sp. z o.o.

Money received or paid for someone else, such as a court fee paid in the client's name and paid back, or a returnable deposit, is no revenue and no cost. It goes on a settlement account such as 249 (Pozostałe rozrachunki). These accounts take no bookings until one is opened for them: after the user's yes, call `create_polish_ledger_account` (code "249-1", `available_in_operations` true), then book the payment out and the money back on it. A cost the company paid in its own name and charges on is a sale with VAT.

## Foreign expenses without VAT due

For a supplier in the EU or outside the EU, `input_vat_type` says what VAT the invoice shows. Use `NOT_TAXABLE` when no VAT is due on the expense and the invoice shows none: a fee of a foreign authority or embassy (for example a visa) or a purchase from a private person. For a German company, an exempt service such as insurance is `NOT_TAXABLE` too. For a Polish company, an exempt service from abroad stays `NO_VAT` with `vat_rate` 0: the JPK_V7 shows its value with zero VAT. `NOT_TAXABLE` books the gross amount at 0 % with no reverse charge and no input VAT. For a German company, a taxable reverse-charge service needs the German rate of 7 % or 19 %, and the API refuses 0 %. Use `FOREIGN_VAT` only when the invoice shows the supplier's own country's VAT.

## Shareholder loans and other liability accounts

A GmbH or UG can switch a liability account on for transactions in its chart of accounts (Kontenrahmen). Book a transaction on a liability account only when the user names it; never pick one yourself, even for a recurring transfer from a shareholder. A rule the user creates may book to it. A shareholder loan goes on `Payables to shareholders` (Verbindlichkeiten gegenüber GmbH-Gesellschaftern), SKR04 3640 or SKR03 1665. For the remaining term, the user can add and switch on SKR04 3641, 3642 or 3643 (SKR03 1666, 1667 or 1668): up to 1 year, 1 to 5 years, over 5 years. If the user books their loans on `Shareholder loans` (Gesellschafterdarlehen, SKR04 2020 or SKR03 890), follow that choice. A liability booking carries no VAT and does not change profit or the VAT return; the loan shows on the balance sheet under liabilities to shareholders. Repayments go on the same account.

## Workflow

1. **Fetch uncategorized transactions**: Call `search_transactions` to find transactions that need attention. Look for bookings still to review (`status=UNVERIFIED`) or without a category.

2. **Smart categorization**: For each transaction, suggest a category based on:
   - The transaction description / reference text
   - The counterparty name
   - The amount and pattern (recurring = likely subscription)
   - Similar past transactions

3. **Assign the category**:
   - **Freelance**: Use `categorize_transaction` with the transaction details — it returns the AI-suggested freelance category.
   - **SME, or a JDG on its PL_KPIR chart**: Use `update_transaction` with `company_category_id` to assign the account. For a GmbH/UG, if the needed category isn't in `list_company_categories`, search the full SKR03/SKR04 catalog with `search_skr_by_code` (by number) or `suggest_skr_category` (by description, uses AI). Then `create_company_category` to add it.

   - **A split booking**: when the user wants one category for the whole document, call `update_transaction` once with the category and `category_for_all_items` true. Amounts and VAT rates stay, but a VAT-free category takes the lines' VAT away, and lines that pay another booking keep their category. A finalized booking, or one in a locked year, is refused. To change one line only, send the complete `items`.

4. **Same counterparty**: When the user corrects the category of one booking, call `find_same_counterparty_transactions` with that booking before you save its new category. Offer to change the `suggested` bookings too, and say how many reviewed ones stay as they are. Change the ones the user agrees to with `update_transaction`. If the new category asks for details (trip dates, VAT period, business share, asset lifetime), change only the one booking.

5. **Invoice matching**: When a transaction looks like an incoming payment:
   - Call `list_invoices` to find matching unpaid invoices (by amount or client)
   - Use `link_transaction` to connect the payment to the invoice

6. **Document attachment**: Remind the user to attach receipts for expenses:
   - An uploaded receipt or invoice books itself as an unpaid booking. Never create a second transaction for it. Use `find_booking_payments` to find its payment, and `record_booking_payment` if it was paid another way.
   - Use `upload_bulk_attachments` for multiple receipts
   - Use `link_attachment_transaction` to connect receipts to transactions

7. **Review**: When the user asks, use `change_transaction_verification` to mark the categorized bookings reviewed (Geprüft).

Present transactions in batches of 10-15 for manageable review. Show: Date, Amount, Description, Suggested Category.
