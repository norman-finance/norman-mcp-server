---
name: ta-missing-receipts
description: Find and collect missing receipts for a client company. Identify high-priority items, suggest a ping strategy, and bulk-notify the client. Use when a tax advisor asks about missing documents, Belege, or requests receipts from a client.
version: 1.1.0
metadata:
  openclaw:
    emoji: "\U0001F4CE"
    homepage: https://norman.finance
    requires:
      mcp:
        - norman-finance
---

Help the tax advisor identify and collect missing receipts from a client:

## Before you start: the client
- Find the client in `list_tax_advisor_clients`: the clients your office has you handle (the lead first), or all of them if you see every client. Pass its `publicId` as `company_id` on every call, reads and writes alike: a call without it is refused (`client_required`) and lists the clients to ask about. If the advisor has not said which client, ask them
- Each result names its client in `activeClient`: name it in your answer, and stop if it is not the client the advisor means
- A 403 `advisor_block_closed` means the office or the client keeps that part of the books closed for you: say which part, and that the office's owner or a manager (or the client, for what it granted) opens it

## Step 1: Get the missing documents summary
- Call `get_missing_documents_summary` with the client's `company_id`
- This returns all transactions without receipts grouped by month with amounts
- Its `documentsWithoutBooking` counts the opposite gap by month: receipts and invoices the client uploaded that no booking holds yet, so the books miss them

## Step 2: Analyze and prioritize
Present the results in a structured format:

**By priority:**
1. **Critical** (>250 [currency]) — required for VAT deduction (DE: Vorsteuerabzug)
2. **High** (100–250 [currency]) — significant business expenses
3. **Medium** (<100 [currency]) — should be collected for compliance
4. **Informational** — small amounts that may be bundled

**By month:** Show which months have the most gaps, and name each month with documents without a booking: the client books or deletes them under Documents → Review documents

**By category:** Group by category to help the client understand what types of documents are needed

## Step 3: Suggest a ping strategy
- Recommend which transactions to ping the client about first (highest amount, oldest first)
- Suggest grouping pings by vendor or category to make it easier for the client
- Warn if the total missing count is very high (suggest batching requests)

## Step 4: Send reminders
- Ask the tax advisor to confirm before sending
- Call `ping_client_for_documents` with the selected transaction IDs
- Report how many reminders were sent successfully

## Step 5: Summary
- Show total missing documents before and after action
- Recommend a follow-up date to check again
- Remind about the retention requirement (DE: 10 years Aufbewahrungspflicht / PL: 5 years)

Tips for the advisor:
- DE: Receipts are mandatory for Vorsteuerabzug on expenses >250 EUR. Digital copies are GoBD-compliant when stored properly in Norman.
- PL: Receipts are mandatory for VAT deduction on expenses >450 PLN. Documents must comply with JPK requirements.
- Consider requesting receipts monthly to avoid large backlogs
