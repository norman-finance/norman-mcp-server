---
name: office-client-care
description: Look after an accounting office's relationship with each client - answer clients' invitations to work on their books, find who is behind a client and how to reach them, ask a client to choose a plan, and end the office's work on a client the safe way. Use when an office asks about new invitations, a client's contact details, owner or plan, who pays for it, or wants to stop working with a client.
version: 1.0.0
metadata:
  openclaw:
    emoji: "\U0001F91D"
    homepage: https://norman.finance
    requires:
      mcp:
        - norman-finance
---

Help the accounting office with its clients, from the first invitation to the last day:

## Step 1: Invitations from clients
- Call `list_advisor_invitations`. Each shows the company, its legal form, who invited and until when the invitation is open
- Name the client and the answer, wait for a clear yes, then `answer_advisor_invitation` (accept or decline)
- Accepting adds the client to the office and tells the owner by email
- After accepting, ask who handles the new client and set it on a yes with `set_client_handlers`
- A Polish client's KSeF and power of attorney come next: see pl-office-month. Clients the office adds itself: see office-client-onboarding

## Step 2: Who is behind a client
- Call `get_client_details` with the client's `company_id`. It returns:
  - the legal form, address, tax number, VAT ID, contact email and phone;
  - the owner, since when the office works on it, and who in the office handles it;
  - the client's plan and whether the office pays for it
- These are personal details: give what the question needs, not the whole card
- The client's own people and what they may open: `list_client_people` (see office-team)

## Step 3: The client's plan
- `list_tax_advisor_clients` shows each client's plan, and whether the office may ask the client to choose one (`canRequest`)
- When the work needs a plan the client does not have, and the office says yes: `ask_client_for_plan` with `reason` books, filing or general, and an optional note
- Only the client chooses and pays; never pick or quote a plan for them
- Refusals to relay: `client_not_claimed` (the owner has not taken the company over yet), `plan_request_not_needed`, `plan_request_recent`

## Step 4: Ending the work on a client
- Only the office's owner or a manager may do it: `canEnd` in `get_client_details` says whether this person may
- Before asking, show what is still open for that client:
  - `list_client_deadlines` items for it;
  - `list_document_requests` with its `company_id`;
  - for a German client, the last DATEV hand-off in `list_clients_for_period`
- Then name the client and what happens:
  - everyone at the office loses access at once;
  - a Polish power of attorney ends with it;
  - the client leaves the office's bill;
  - nothing in the client's books is deleted, and the owner gets an email;
  - the office cannot undo it: the client would have to invite it again
- Only on a clear yes: `stop_working_with_client`
