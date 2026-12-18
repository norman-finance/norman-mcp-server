---
name: cost-centers
description: Book costs and revenue per project, property or department with cost centers (Kostenstellen KOST1 and KOST2 for DATEV; MPK in a Polish journal) in Norman - create and rename them, assign them to bookings and split lines, archive old ones. For a German GmbH or UG on the ledger and a Polish company with full books. Use for "Kostenstelle", "KOST1", "MPK", "costs per project", "per property".
version: 1.0.0
disable-model-invocation: true
argument-hint: "[project or cost center]"
metadata:
  openclaw:
    emoji: "🗂"
    homepage: https://norman.finance
    requires:
      mcp:
        - norman-finance
---

Help the user see costs and revenue per project, property or department.

## 1. Who has cost centers
- `get_company_details`. A German GmbH or UG on the ledger has two (KOST1 and KOST2, which the DATEV export carries). A Polish company with full books in Norman (sp. z o.o., PL_FULL) has one, its MPK. Other companies have none: say so.

## 2. The list
- `list_cost_centers` (`include_inactive` for archived ones). Reuse one that fits before making a near-duplicate.
- `create_cost_center` with a short `code` (unique, stored in capitals, such as 1001 or OBJEKT-A) and a `name` that says what it stands for.
- `update_cost_center` renames or archives one (`is_active` false: it stays on its bookings but cannot be assigned again). Its code cannot change once a booking uses it: archive it and create a new one.

## 3. Assign
- A booking: `update_transaction` with `cost_center_1_id` (and `cost_center_2_id`, German ledger only) from `list_cost_centers`. A split booking takes them per line in `items`.
- A new booking: `create_transaction` with the same fields. A manual ledger entry: `create_manual_ledger_entry`.
- Many bookings for one project: find them (`search_transactions` by counterparty, words or dates), show the list, and assign after the user's yes.

## 4. Per cost center
- Reports filtered by a cost center (the BWA, the Polish journal and trial balance by MPK) are in Norman. The DATEV export carries KOST1 and KOST2.

Rules:
- Never guess a cost center for a booking; ask which project it belongs to.
