---
name: manage-offers
description: Write, send and follow quotes (Angebote, oferty) in Norman, mark one accepted, turn it into an invoice and make a delivery note (Lieferschein) from it. German and Polish companies. Use for "make a quote", "Angebot schreiben", "wyślij ofertę", "the client accepted", "turn the quote into an invoice".
version: 1.0.0
disable-model-invocation: true
argument-hint: "[client name or quote number]"
metadata:
  openclaw:
    emoji: "📝"
    homepage: https://norman.finance
    requires:
      mcp:
        - norman-finance
---

Help the user quote a job, and turn an accepted quote into an invoice.

## 1. Client and lines
- Find the client with `list_clients`; create one with `create_client` only after the user agrees.
- The lines come from the user, or from the catalog with `list_products`. Never invent quantities or prices: ask for a price the user did not give.
- `get_company_details` gives the country. The VAT rules of an invoice apply to the lines of a quote: the rate, a small business or VAT exemption, reverse charge with its `tax_exempt_reason`.

## 2. Create the quote
- `create_offer` with `client_id` and `items`, `valid_until` (30 days when left out) and the `language` the client reads. Leave design, colour and font out to keep the company's branding.
- Keep it a draft (`status` "draft") while the user reviews it; "saved" issues it with its number. Leave `is_to_send` false and send in step 3.
- Change an existing quote with `update_invoice`: only the changed fields in `changes`, and keep the line ids.
- Show the number, lines, net, VAT, gross, validity and the PDF link.

## 3. Send it
- Only after the user said to send it: `send_offer` with a short subject and body in the client's language. Name the recipient first; `additional_emails` for copies.
- `list_invoice_emails` shows each email to the client and whether it was delivered.

## 4. Follow up
- `list_offers` by `status`: draft, saved, sent, approved, invoiced. A sent quote past its `valid_until` may need a word with the client: ask the user before writing.
- The client accepted: `update_invoice` with status "approved" on the quote.

## 5. From quote to invoice
- `convert_offer_to_invoice` makes a draft invoice; the quote stays, as "invoiced", and the invoice refers to it.
- Check the service period or delivery date on the draft (`update_invoice`). Issue it with status "saved", then send it with `send_invoice` as in the `create-invoice` skill.
- `create_delivery_note` from the approved quote or the issued invoice makes a Lieferschein without prices; pass `items` for a part delivery.
- The same quote for another client or month: `duplicate_invoice` with the quote's id.

Rules:
- Nothing goes to a client without the user's yes for that email.
- A quote books no revenue and owes no VAT; only the issued invoice does.
