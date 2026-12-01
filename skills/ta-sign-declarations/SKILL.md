---
name: ta-sign-declarations
description: Sign German clients' tax declarations with the advisor's own ELSTER certificate (Germany only). Check each declaration waiting for the advisor's signature against the client's books, sign and submit it to the Finanzamt or send it back with a reason, and follow the filing. Use when a German tax advisor asks what waits for their signature, or to sign or reject a client's UStVA or annual return.
version: 1.0.0
metadata:
  openclaw:
    emoji: "\U0000270D"
    homepage: https://norman.finance
    requires:
      mcp:
        - norman-finance
---

Help the German tax advisor sign their clients' declarations:

## Step 1: What waits
- Call `list_signature_requests` with `status: pending`. It shows the client, the declaration, its label, and whether the advisor's ELSTER certificate is uploaded and until when it is valid
- No valid certificate: stop. Signing needs the certificate uploaded in the advisor portal first
- A certificate that runs out within 30 days: say so

## Step 2: Check each declaration before signing
Use the client's `company_id` on every call.
- Figures: `get_tax_report` gives the period, the lines and the amount to pay or refund. Find the report with `list_tax_reports` for the period
- Comparison: the previous period and the same period last year from `list_tax_reports`. Name any large jump
- Open items in the period: `get_missing_documents_summary` with the period's dates, and the client's row in `list_clients_for_period`. Missing documents or bookings not reviewed are a reason to send it back
- Validation: `get_tax_compliance_status` for issues the report carries
- A correction of a period already filed: `get_filed_report_changes` shows what changed since the first filing

## Step 3: Sign, or send back
- To sign, show the client, the declaration, its label and the amount, and wait for an explicit yes for that declaration
- Then `sign_and_submit_declaration` with `request_id` and the exact `label`
- This is a binding submission to the Finanzamt and cannot be undone. One yes signs one declaration
- To send it back, draft the reason in the client's language and confirm it with the advisor, then `reject_signature_request`. The client sees the reason and prepares a new request

## Step 4: After the filing
- `get_tax_submission_status_data` with the client's `company_id` and the report id: accepted, or the ELSTER error to relay word for word
- Filing is not paying: an amount to pay is still the client's transfer
- Tell the client only on the advisor's yes, with a short `reply_to_client`
- Report one line per declaration: signed, sent back or still waiting, and why
