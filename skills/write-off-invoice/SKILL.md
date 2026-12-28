---
name: write-off-invoice
description: Close an invoice the client will not pay. Use when the user says a client will not pay, asks to write off an invoice, or mentions uneinbringlich, Forderungsausfall, Forderungsverlust, bad debt or a status "uncollectible". Writing off is for German companies; Polish companies can keep chasing.
version: 1.0.0
disable-model-invocation: true
argument-hint: "[invoice number or client name]"
metadata:
  openclaw:
    emoji: "✂"
    homepage: https://norman.finance
    requires:
      mcp:
        - norman-finance
---

Help the user decide what happens to an invoice that stays unpaid. Norman sets the status "uncollectible" on its own when an overdue invoice passes the company's uncollectible days; nothing in the books changes then. The user does not have to wait for that: any issued, unpaid invoice can be written off once the client clearly will not or cannot pay.

## Step 1: Find the invoice
- By the number or client the user gave, else `list_invoices` with status `uncollectible`; then `get_invoice`
- Only late is not enough for a write-off: ask why the client does not pay. The client refuses for good or is insolvent: write off. The invoice itself is wrong or the work was not delivered: `cancel_invoice`
- Polish companies cannot write off yet: offer "paid another way" or "keep chasing" only

## Step 2: Paid another way?
- Many such invoices are paid with a stale status. Look for the payment first: `search_transactions` by amount and client
- A bank payment: `link_transaction`. Cash, card or PayPal: `record_invoice_payment`

## Step 3: Keep chasing or write off
- Keep chasing an uncollectible invoice: `keep_chasing_invoice`. The invoice is overdue again and Norman asks again after the uncollectible days
- Write off (German companies): read `writeOff` from `get_invoice`. With `canWriteOff: false`, `refused.detail` says why it cannot be written off. Otherwise tell the user the effect in plain words before you ask:
  - `booksLoss: true` and `vatBack: true`: Norman books the net amount as a bad debt on `day` and takes the VAT back in the VAT return of that month (§ 17 UStG, Kz 50)
  - `booksLoss: true`, `vatBack: false`: a bad-debt booking without a VAT change (the VAT was never due)
  - `books: true`, `booksLoss: false`: the EÜR never counted the unpaid invoice, so it stays the same; Norman takes the VAT back in the VAT return of the month of `day` (Kz 50)
  - `books: false`: the company never counted the unpaid invoice as income and owed no VAT on it (EÜR on Ist, Kleinunternehmer), so taxes do not change; Norman only closes the invoice
- Name `writeOff.day` as the booking date. It is today, or the first open day when today is in a filed or closed period
- The VAT belongs to the month in which the money was lost. When the client refused or became insolvent in an earlier month that is filed already, say that Norman does not reopen it: a corrected return for that month is a question for the tax advisor
- Call `write_off_invoice` with the `reason` only after the user says yes. The client gets no email and sees nothing

## After a write-off
- Norman makes a slip (Ausbuchungsbeleg) in German with the amounts and the reason, for the tax advisor. It is the document of the booking and goes into the DATEV export with it. Seconds after the write-off `get_invoice` names it as `writeOff.slip`; `get_attachment_preview` opens it. With `slip: null` some seconds after the write-off, or on an invoice written off before Norman made slips, `create_write_off_slip` makes it with the `reason`; the booking stays as it is. Never undo a write-off and write it off again for a slip: that can move the loss and its VAT to another month
- A payment that comes in later is never matched on its own. When the user confirms it, link it with `link_transaction` or `record_invoice_payment`: Norman books it as income from a written-off receivable, with its VAT in the payment month
- A payment dated before the write-off is no late payment, and Norman refuses it: `undo_invoice_write_off`, then link it
- `undo_invoice_write_off` works while the month of the write-off is open; the invoice gets back the status it had

Important:
- Never write off on your own or for many invoices at once without the user's yes
- A cancellation (`cancel_invoice`) or credit note is a document to the client; do not use it for a bad debt
