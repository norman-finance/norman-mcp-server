---
name: de-office-month
description: Run a German tax office's month across its clients (Steuerberatung, German clients only) - which clients are ready for the UStVA and the DATEV hand-off, what is missing, what changed after a hand-off or a close - then ask for the documents, export DATEV and close each VAT period. Use when a German office asks what is left this month, who is ready to hand over, or to close the month.
version: 1.0.0
metadata:
  openclaw:
    emoji: "\U0001F4C6"
    homepage: https://norman.finance
    requires:
      mcp:
        - norman-finance
---

Help the German tax office through the month of all its clients:

## Step 1: The month across clients
- Call `list_clients_for_period` with the month's first and last day; a quarterly filer's period is the quarter. Each client has a status:
  - changed: something changed since the DATEV file or the close;
  - missing_documents, in_progress;
  - ready: ready to hand over;
  - handed_over, period_closed;
  - closed: bookkeeping is not opened for the office
- Call `list_client_deadlines` with `days` up to the month's end for each UStVA's due date
- Order the clients: due soonest first, then changed, missing_documents, in_progress
- `get_firm_team` says who handles each client, if the office asks per person

## Step 2: What holds each client back
Work client by client, always with its `company_id`.
- missing_documents: `get_missing_documents_summary` with the period's dates. Check `list_document_requests` first so nobody is asked twice
- Asking for documents: several clients at once with `request_documents_from_clients`, one with `request_documents_from_client`, single transactions with `ping_client_for_documents`, each after the office's yes
- in_progress: bookings still to review, with the client's `company_id` (see categorize-transactions)
- changed: `get_client_period_close_changes` lists what changed after the close. After a DATEV file, the row's `file.changes` counts the changes
- closed, or `closedBlocks` on the row: the client or the office has not opened that part to this person. Say who opens it, and do not look for another way in

## Step 3: The DATEV hand-off
- For a ready client, call `trigger_datev_export` with its `company_id` and the period. `only_changes: true` sends just what changed since the last file
- A GmbH or UG hands over its full Ledger: `validate_ledger_datev_export` first. The checks are in ta-datev-preparation
- The `downloadUrl` is valid for one hour: hand it over at once

## Step 4: The UStVA
- Filed in DATEV or Mein ELSTER by the office: the report stays open in Norman. With the office's yes, `mark_tax_report_filed_elsewhere` with the client's `company_id` and the report id, `paid` if it is paid
- Sent from Norman with the advisor's signature: the client asks for it, and the advisor signs with ta-sign-declarations

## Step 5: Close the period
- Call `close_client_period` with the client's `company_id` and the period as the row's `close.period` names it
- Closing locks nothing: it records what the period holds, and later changes show up as changed
- Reopen only on the office's yes: `reopen_client_period`. A GmbH's or UG's annual close does not reopen here

## Step 6: Report
- One line per client: its name, its status, what is left and who acts next (the office, the client, Norman)
- Every result names its client in `activeClient`: use those names, never a guess
