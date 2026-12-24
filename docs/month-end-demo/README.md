# A month-end test you can reproduce in a chat

Use the German **or** Polish example. Each fictional company has 100 expense payments for November 2026. Every payment requires its own document. Documents are in reverse order. No real company, filing or account is involved.

Download the files below and attach them to a new chat that can read files. They are comma-separated text. Keep them out of your live books. This tests matching and explanation on a fixed dataset. To test Norman's connected tools separately, use an authorized demo company with matching records and check the returned tool history.

## Germany · UStVA

[Payments](DE-payments.txt) · [Documents](DE-documents.txt)

> Welche Ausgaben im November 2026 haben vor der UStVA noch keinen Beleg? Gleiche Rechnungsnummer, Lieferant, Betrag und Währung ab. Nenne die IDs und die Summe der betroffenen Zahlungen. Trenne fehlende Belege von nachgewiesenen Fehlern in der Voranmeldung. Ändere nichts und übermittle nichts.

[Review your own company in Norman](https://norman.finance/de/mcp?utm_source=github&utm_medium=referral&utm_campaign=month_end_demo#ask) · [German VAT checks](../../skills/german-vat-readiness/SKILL.md)

## Poland · JDG, KSeF and JPK

[Payments](PL-payments.txt) · [Documents](PL-documents.txt) · [Simplified register](PL-register.txt)

> Sprawdź wydatki JDG za listopad 2026. Połącz płatności i dokumenty według numeru faktury, dostawcy, kwoty i waluty. Podaj identyfikatory oraz sumę płatności bez dokumentu. Osobno wypisz pozycje rejestru JPK do sprawdzenia. Jeżeli nie znasz przyczyny, zaznacz to. Nie zmieniaj danych ani nie wysyłaj deklaracji.

[Połącz Norman](https://norman.finance/pl/mcp?utm_source=github&utm_medium=referral&utm_campaign=month_end_demo#ask) · [JPK checks](../../skills/polish-jpk-readiness/SKILL.md)

## How to score the result

Check exact IDs, total in the right currency, register exceptions and facts the assistant cannot infer. There is no transmission history, UPO, live KSeF state or declaration in the files. A missing receipt is a review item. Do not equate its amount with a tax adjustment.

<details>
<summary>Answer key</summary>

**Germany** · EUR 4,748.48 across 15 payments. DE-003, DE-011, DE-014, DE-022, DE-033, DE-041, DE-044, DE-052, DE-055, DE-063, DE-071, DE-074, DE-082, DE-085, DE-093.

**Poland** · PLN 4,762.43 across 15 payments. PL-003, PL-011, PL-014, PL-022, PL-033, PL-041, PL-044, PL-052, PL-055, PL-063, PL-071, PL-074, PL-082, PL-085, PL-093. Three register entries need review. PL-INV-031 (review pending), PL-INV-026 (source date mismatch), PL-INV-078 (unknown reason).

</details>

## Checking the archive

We ran a separate test on 14 December 2026 with a Python MCP client, a local Norman server and two isolated companies in a local Norman API. Each company contained the 100 payments and 85 invoice records above. Each payment description contained its ID, supplier and invoice number. Of the 85 records, 82 were linked to the corresponding payments. To reproduce the three unlinked records, leave payments 002, 050 and 098 without a link in each dataset. The files represent metadata only.

1. Connect the test company using OAuth. Verify the company with `list_companies`.
2. Page through November expenses with `search_transactions`, first for the period and then with `no_receipt=true`. The latter returns 18 payments.
3. Check each payment with `find_booking_payments`. In these fixtures there are no open booking candidates. Read `list_attachments` with `has_booking=false` and `include_download_urls=false`. Check the linked records separately.
4. Match each candidate once by invoice number, supplier, amount and currency. Require a unique match. In real books, send ambiguous cases for review.

| Company | Payments without links | Already in the archive | Still missing |
| --- | ---: | ---: | ---: |
| Poland | 18 · PLN 5,764.49 | 3 · PLN 1,002.06 | 15 · PLN 4,762.43 |
| Germany | 18 · EUR 5,747.75 | 3 · EUR 999.27 | 15 · EUR 4,748.48 |

The client made 30 read-only tool calls per company. Both runs returned the same IDs and totals. The Python client compared the returned fields. This exercise measures data retrieval and matching on synthetic records. It cannot establish how Claude or ChatGPT will perform, and it does not test OCR, filing or live bank connections.
