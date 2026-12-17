---
name: office-week
description: Plan an accounting office's week across all its clients - what is due by day (Polish JPK_V7, PIT and CIT advances, ZUS DRA and payroll lists; German UStVA and annual returns), which of those clients are not ready, who waits for an answer, which declarations wait for a signature, which clients invited the office - and who in the office takes what. Use when an office asks what to do this week, what is due, or what is urgent.
version: 1.0.0
metadata:
  openclaw:
    emoji: "\U0001F4C5"
    homepage: https://norman.finance
    requires:
      mcp:
        - norman-finance
---

Help the accounting office plan its week. This skill only reads: nothing is sent, changed or filed.

## Step 1: What is due
- Call `list_client_deadlines` with `days: 7`, or up to the month's end if the office asks. Each item names the client, what is due (a report with its type and period, or a payroll list) and the day
- Past dates are not listed. An office often files outside Norman, so a report still open in Norman after its date may well be filed: ask, do not call it late

## Step 2: Is each client ready
- Polish clients: `list_polish_clients_jpk` gives the open JPK period, the operations still to review and how far the preparation got
- German clients: `list_clients_for_period` for the VAT period gives each status: changed, missing_documents, in_progress, ready, handed_over, period_closed or closed
- Put the due items whose client is not ready first, and say what is missing

## Step 3: What waits for the office
- `get_advisor_inbox`: clients waiting for an answer
- `list_document_requests` with `status: open`: requests past their due date
- `list_signature_requests` with `status: pending`: German clients' declarations waiting for the advisor's signature
- `list_tax_office_letters` with `office_status: new`: letters from the tax office nobody at the office has taken yet, with their deadlines
- `list_advisor_invitations`: clients who invited the office to their books
- Where the office has bots of its own, `list_office_bots`: steps waiting for the office's decision. Skip this when the tool is not there

## Step 4: Who does what
- Call `get_firm_team` to see who handles each client, the lead first. Group the week by person
- Clients nobody handles go to the office's owner or a manager

## Step 5: The plan
- For each day: what is due, the client, what is missing and who acts (the office, the client, Norman)
- After the days: the inbox, signatures, invitations and waiting bot steps
- For the work itself, offer the matching skill: pl-office-month, de-office-month, office-inbox, ta-sign-declarations, office-client-care, and office-bots where the office has bots
- To see all clients at a glance, offer `open_office_portal`
