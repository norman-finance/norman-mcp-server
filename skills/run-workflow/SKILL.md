---
name: run-workflow
description: Run a Norman workflow (month-end close, monthly reconciliation, VAT-return readiness, invoice to payment, client document requests) on Norman's servers, answer the questions it asks, and schedule it to run by itself. Use when the user asks Norman to close a month, reconcile the bank, get ready for the VAT return, or "do it every month".
version: 1.1.0
argument-hint: "[workflow, e.g. 'close August' or 'VAT return']"
metadata:
  openclaw:
    emoji: "🔁"
    homepage: https://norman.finance
    requires:
      mcp:
        - norman-finance
---

Norman runs its workflows on its own servers. You start one, relay the user's answers, and report the result. You do not do the steps yourself.

## Step 1: Pick the workflow
- Match the user's words to a workflow. Each has its own tool:
  - "close the month" → `start_month_end_close`
  - "reconcile" → `start_monthly_reconciliation`
  - "VAT return", the German "UStVA", the Polish "JPK_V7" → `start_vat_readiness`
  - "invoice a client and follow up until it is paid" → `start_invoice_to_payment`
  - "ask my clients for the missing documents" → `start_client_document_requests`
- Call `list_workflows` to read the workflow's steps, its default period and the runs going now. It only reads.
- A workflow the company wrote itself (`custom` true) has no tool here: the user starts it in the Norman app, under Automations.
- If a run of that workflow is already active, continue with it (Step 3) instead of starting another.
- Tell the user which steps it will take (the `steps` of the workflow) and for which period (`defaultScope`, or the month they named).
- Invoice to payment has no period. Before starting, ask who to invoice and what to bill, and find the client's `publicId` with `list_clients`. Never invent lines or prices.

## Step 2: Start it
- Call the workflow's start tool. Pass `period_start`/`period_end` only if the user named a different period.
- `start_invoice_to_payment` takes `client_id` and `lines` (what to bill, in the user's words) instead. A refusal with code `invoice_scope_required` means one of them is missing or the client was not found: ask the user, do not retry without it.
- Say that Norman is now working on it and will stop only if it needs them.

## Step 3: Follow the run
- Call `get_workflow_run` when the user asks how it is going. Do not poll in a loop.
- Act on `blockedReason`:
  - `user_input`: show the question from `blockedDetail`. Send the user's own answer with `answer_workflow_question`. Never answer on their behalf.
  - `manual_step`: explain the step's instruction. Once the user did it, or wants to skip it, call `complete_workflow_step`.
  - `source_required`: ask them to connect the bank or source in Norman, then `continue_workflow`.
  - `step_failed`: say what stopped it (from `blockedDetail`). Offer `continue_workflow` to try again.
  - `ai_limit` or `chat_limit_reached`: this month's AI messages are used up. The workflow can continue when the messages renew next month.

## Step 4: Report and offer the schedule
- When `state` is `done` or `done_with_warnings`, summarize each step's `summary` in plain words.
- If the workflow has no `schedule`, offer to run it by itself: month-end close on day 3, reconciliation on day 5, VAT readiness 5 days before the deadline (`before_vat_deadline` follows the German UStVA only: for a Polish company schedule it on a day of the month before the JPK_V7 is due on the 25th). Only after the user agrees, call the workflow's own schedule tool: `schedule_month_end_close`, `schedule_monthly_reconciliation`, `schedule_vat_readiness`, `schedule_invoice_to_payment` or `schedule_client_document_requests`. A monthly invoice to payment takes `client_id` and `lines` once; Norman reuses them every month. A schedule with `needsScope` waits for them.
- A refusal with code `automation_paid_feature` means automatic runs need a paid plan. Say so; running by hand stays free.

Important:
- Start, answer, schedule and stop only when the user asked.
- Invoice to payment and client document requests send to clients only when the user asked for sending. Confirm before you relay a "yes, send it".
- For "what did Norman do this week?", call `get_agent_week` and quote its numbers.
