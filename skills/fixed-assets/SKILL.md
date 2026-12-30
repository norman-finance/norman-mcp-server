---
name: fixed-assets
description: Keep the fixed-asset register (Anlagenverzeichnis, ewidencja środków trwałych) in Norman - add an asset from its purchase, set its depreciation (AfA, amortyzacja), record a sale or a loss, and check the register. German, Polish and American companies. Use for "add an asset", "AfA", "Abschreibung", "GWG", "środek trwały", "amortyzacja", "depreciation", "I sold the car".
version: 1.0.0
disable-model-invocation: true
argument-hint: "[asset or purchase]"
metadata:
  openclaw:
    emoji: "🏷"
    homepage: https://norman.finance
    requires:
      mcp:
        - norman-finance
---

Help the user keep the company's assets and their depreciation right. Facts only: the user confirms every figure, and Norman gives no tax advice.

## 1. Read
- `get_company_details`: the country and legal form.
- `list_assets`: the whole register in short rows, with the depreciation and book values of one `year`. `get_asset`: one asset with its purchase, useful life and every year's depreciation.

## 2. Add an asset
- From its purchase: find the booking (`search_transactions`) or the bill (`list_bills`), and pass `transaction_id` (with `transaction_item_id` for one line of a split purchase) or `bill_id`, so the asset and its payment stay linked.
- An asset bought before the company used Norman: `opening_date` and `opening_book_value`, its remaining book value on that day.
- `depreciation_basis` is the net cost, or the gross cost when the input VAT is not deductible. `gross_purchase_price` as on the invoice.

Germany:
- `amortization_method` straightLine with `useful_lifetime_months` from the AfA tables. Ask the user for the useful life; never pick it for them.
- instant for computer hardware and software (BMF letter of 22 Feb 2022; the useful life becomes 12 months). none for an asset that does not lose value, such as a domain or land.
- `business_use_percent` below 100 only for a sole trader; a GmbH or UG uses its assets fully in the business.
- `ledger_account_code` from `list_chart_of_accounts`.

Poland:
- `polish_tax` is required: the kind, `entryDate` (the day it was put to use, not the purchase day), the method (linear, low_value, new_assets, de_minimis), the annual rate, the VAT rate and how much of it is recovered, the KŚT group, and for a car its kind. The API works out the schedule and checks eligibility.
- `scopeConfirmed` and `classificationConfirmed` are true only after the user confirmed them; never set them for the user.

United States:
- `american_tax` is required: the `kind`, and whether the whole cost counts in the first year (`first_year`). Ask the user for both; which answer is better is for them or their accountant. The years, the method and the account follow from it, so leave `useful_lifetime_months`, `amortization_method` and `ledger_account_code` out.
- `list_assets` without `taxTerms` on a row: the asset does not say what it is and is not depreciated. Ask, then `update_asset`.

## 3. Change, sell, lose
- `update_asset`. A sale or a loss: `status` sold or lost with `disposal_date`; the depreciation ends in that month. `status` active without a date clears a disposal date stored by mistake.
- A change to the depreciation or the status deletes the unlocked depreciation postings; the next annual-close preview makes them again. Locked postings stay.
- `delete_asset` only for an asset recorded by mistake, such as a hosting invoice taken for an asset, after the user's yes.

## 4. Check the register
- Look for assets still active though the user sold them, assets without their purchase, and a useful life that does not fit the kind of asset. List what you find and let the user decide.

Rules:
- Never invent a useful life, a rate, a KŚT group or a confirmation.
