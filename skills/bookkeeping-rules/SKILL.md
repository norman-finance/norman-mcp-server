---
name: bookkeeping-rules
description: Let Norman book repeated transactions by itself with rules (Regeln, reguły księgowania). Find what repeats, preview a rule on the company's history, create it, apply it to past transactions, decide on runs a review-first rule parked, change or undo a run. Use for "always book Telekom as internet", "make a rule", "automatisch kategorisieren", "reguła".
version: 1.0.0
disable-model-invocation: true
argument-hint: "[counterparty or rule name]"
metadata:
  openclaw:
    emoji: "🔁"
    homepage: https://norman.finance
    requires:
      mcp:
        - norman-finance
---

Help the user turn bookings that repeat into rules.

## 1. What repeats
- `get_company_details`. A freelancer books on Norman's categories (`category_id`); a GmbH or UG, an sp. z o.o. or a JDG on its own chart books on its accounts (`company_category_id` from `list_company_categories`). A rule takes one of the two, never both.
- `list_rules`: the rules there are, how often each acted, and how many more the plan allows.
- Look for counterparties booked the same way again and again: `get_counterparty_totals`, `find_same_counterparty_transactions`, `search_transactions`. Propose a rule only for a pattern the user confirms.

## 2. The conditions
- Each condition is `{"field", "operator", "value"}` on `description`, `iban`, `amount` or `cashflow_type`.
  - Prefer the counterparty's IBAN, or a word every such booking has (`contains`). A common word catches the wrong bookings.
  - `cashflow_type` "EXPENSE" or "INCOME" keeps the rule to one direction; `amount` with `gt` or `lt` when one supplier sends different kinds of bills.
  - `logic` "AND": every condition matches. "OR": any one of them; a `cashflow_type` condition still applies to all of them.
- The category: for a freelancer, the one on a booking that is already right (`get_transaction`) or `categorize_transaction`. For a company, the account from `list_company_categories` (a GmbH or UG may add a missing SKR account with `search_skr_by_code` and `create_company_category`).
- `mark_document_not_required` for bookings that never get a receipt of their own, such as a payment provider's fees its statement covers.

## 3. Preview, then create
- `preview_rule` with the conditions. Show both counts and a few sample matches. If one sample is wrong, narrow the conditions and preview again.
- After the user agrees: `create_rule` with a short name such as "Telekom → Internet". `is_active` false saves it switched off.

## 4. Past transactions
- A rule acts on new transactions. To book the matches already there, and only when the user asks: `apply_rule_to_existing`. It changes transactions still to review whose category no invoice or receipt sets; reviewed, locked, filed and closed-year ones stay as they are.
- Each call is a new run. If a result is unclear, read `list_rule_executions` before calling again.

## 5. Runs that wait for the user
- `list_rule_executions` with status `awaiting_review`: show each one (rule, booking, planned actions) and let the user decide. `approve_rule_execution` runs all its actions, reminder emails included; `dismiss_rule_execution` rejects it, and the rule never claims that booking again. Never decide for the user.

## 6. Change or undo
- `update_rule` changes the conditions or the category, or switches the rule off (`is_active` false). Switching it on again counts against the plan's limit.
- `undo_rule_execution` puts back what one run changed, once. A notification, a queued reminder or a prepared payment cannot be taken back: say so.
- `delete_rule` only when the user confirms; switching it off keeps it for later.

Rules:
- No rule and no run without the user's yes.
- A rule never changes reviewed or filed bookings.
