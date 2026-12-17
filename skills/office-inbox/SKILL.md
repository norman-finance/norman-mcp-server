---
name: office-inbox
description: Work through an accounting office's inbox across all its clients - who wrote and waits for an answer, which document requests are still open or overdue, which letters from the tax office came in (German clients' Finanzamt letters from ELSTER, letters German and Polish clients uploaded) - read each conversation or letter with the client's books at hand, draft short replies in the client's language, chase, change or withdraw requests, mark letters taken or done, and archive what is done. Use when an office asks what its clients wrote, who is waiting for an answer, which documents are still owed, which tax office letters came in, or to answer a client.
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

## Step 5: Letters from the tax office
- Call `list_tax_office_letters` for all clients, or with `company_id` for one. `office_status: new` gives the letters nobody at the office has taken yet, `unread_only` the ones nobody opened, `due_before` the ones with a deadline soon. Each names its client, the sender, the kind of letter, the deadline and the amount due as Norman read them
- German clients' letters from the Finanzamt arrive through ELSTER by themselves once the client's mailbox is connected in Norman. Any German or Polish client's letter can be uploaded: `request_tax_office_letter_upload` with the client's `company_id`, one file per letter
- Read one with `get_tax_office_letter` and the client's `company_id`: Norman's explanation in plain words, the reference numbers, the amounts, each deadline and how it was counted, and the options the letter itself names. Norman describes a letter and gives no tax advice: whether it is right and how to answer it is the office's judgement
- When someone at the office takes a letter, or is done with it, use `mark_tax_office_letter_handled` with `in_progress` or `done`. Only the office's view changes: the client keeps their own marks and is not notified
- A letter the client should know about or act on: tell them with `reply_to_client` or `start_client_conversation`, after the office's yes. Never promise the tax office's answer or a date the letter does not give

## Step 6: Tidy up and report
- `archive_client_conversation` for a thread that is done. Only the office's view changes; a new message from the client brings it back
- Report one line per client: what they asked, what was answered, the letters from the tax office and their deadlines, and what still waits and on whom
