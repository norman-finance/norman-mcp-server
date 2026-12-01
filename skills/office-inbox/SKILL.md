---
name: office-inbox
description: Work through an accounting office's inbox across all its clients - who wrote and waits for an answer, which document requests are still open or overdue - read each conversation with the client's books at hand, draft short replies in the client's language, chase, change or withdraw requests, and archive what is done. Use when an office asks what its clients wrote, who is waiting for an answer, which documents are still owed, or to answer a client.
version: 1.0.0
metadata:
  openclaw:
    emoji: "\U0001F4E5"
    homepage: https://norman.finance
    requires:
      mcp:
        - norman-finance
---

Help the accounting office answer its clients:

## Step 1: Who is waiting
- Call `get_advisor_inbox`: the clients with unread messages or open document requests, most unread first
- For one subject across clients, call `list_client_conversations` (`unread_only`, `search`, `about`). It lists the newest first and says who wrote last: the office or the client
- A client missing from both may have closed their documents and messages to this person (`advisor_block_closed`). Say who opens that part and do not look for another way in

## Step 2: Read one client
- Call `get_client_messages` with the client's `company_id`, and with `conversation_id` for one thread. Every result names the client in `activeClient`: use that name
- A conversation about one transaction, document, invoice or tax report: read that record first with its own tool and the same `company_id` (`get_transaction`, `get_attachment_preview`, `get_invoice`, `get_tax_report`)

## Step 3: Answer
- Write the reply in the language the client wrote in. Keep it short: what the office needs, or what happens next. No internal codes or tool names
- Never promise a filing, a payment or a date that the books do not show
- Show the draft with the client's name and wait for the office's yes
- Then send it with `reply_to_client` in the same conversation
- For a new topic use `start_client_conversation`, with `about` and `about_id` when it is about one record

## Step 4: Document requests
- Call `list_document_requests` with `status: open`. Each request shows the client, the period, the due date and how many documents arrived. Overdue requests first
- To remind a client, reply in the request's conversation. To move the due date or change the wording, use `update_document_request`
- A request the client no longer needs to answer: name the client and the request, wait for a yes, then `cancel_document_request`
- The same request to many clients (the month's bank statements, say): `request_documents_from_clients` after the office's yes. Duplicates and closed clients are skipped with a reason; name them
- Receipts missing for single transactions: `ping_client_for_documents` with the transaction ids, after the yes

## Step 5: Tidy up and report
- `archive_client_conversation` for a thread that is done. Only the office's view changes; a new message from the client brings it back
- Report one line per client: what they asked, what was answered, and what still waits and on whom
