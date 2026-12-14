# Norman Tax Calculators

Use `https://norman.finance/api/calculators/mcp` as a remote Streamable HTTP server. No login, API key or Norman account is needed. The [official listing](https://registry.modelcontextprotocol.io/v0.1/servers/finance.norman%2Ftax-calculators/versions/latest) and [live input schemas](https://norman.finance/api/calculators) cover Germany, Poland and Austria.

Try “Split 123 PLN gross at 23% Polish VAT for 2026.” The `norman_pl_vat` tool takes `{"country":"PL","year":2026,"amount":123,"from":"gross","percent":23}` and returns 100 PLN net and 23 PLN VAT. Review the [Polish VAT calculator](https://norman.finance/pl/narzedzia/kalkulator-vat) or [import the n8n examples](n8n/README.md).

Use hypothetical amounts. Keep the currency, year, assumptions, provisional warnings and source with the estimate. The public server cannot read invoices, file returns or make payments. To check for real missing receipts, [connect your books with Norman OAuth](https://norman.finance/de/en/mcp?utm_source=github&utm_medium=referral&utm_campaign=calculator_docs#ask).

## Working in a connected account

The default MCP initialization instructions describe when to calculate a hypothetical estimate, read actual company reports or prepare a Polish business document. The `calculators_and_forms` MCP prompt provides the full workflow. The plugin source contains the same workflow as `skills/calculators-and-forms/SKILL.md`; publishing a plugin update is a separate step.

## Calculator contract

- `list_public_calculators(country)` lists the available PL/DE/AT calculators.
- `get_public_calculator(calculator)` returns the live input schema and scope.
- `calculate_public_estimate(calculator, inputs)` validates the inputs and calls the existing public engine at `https://norman.finance/api/calculators`.

The adapter uses its own unauthenticated HTTP client, with no company token/header or environment proxy/netrc credentials. It does not copy formulas. Unknown fields, personal identifiers, unsupported years/countries, non-finite numbers and invalid decimal amounts are rejected before the calculation POST. Monetary inputs/outputs use major units. Returned source, assumptions, country, year, currency and estimate status are retained. Service errors remain tool errors.

Read the live schema before choosing a year. Support varies by tool. A hypothetical calculation does not access the selected company’s books or create a report, filing or payment.

## Natural-language examples

| Request | Expected flow |
| --- | --- |
| Oblicz VAT z 361 zł brutto w Polsce w 2026, stawka 23% | `pl_vat` schema, then estimate with supplied values |
| Calculate Polish JDG tax on hypothetical annual revenue | `pl_jdg_annual` schema, ask for missing regime/eligibility/amounts |
| Przygotuj wezwanie do zapłaty w PDF | Current `payment-request` schema, then document generation |
| Generate a Polish handover protocol in DOCX | Current `handover-protocol` schema, then DOCX generation |
| Przygotuj wniosek o urlop wypoczynkowy | Current `annual-leave-request` schema; collect dates and parties; no approval of leave |
| Prepare a payment receipt | Confirm money was received, collect allocation and remaining amounts; use `payment-receipt` |
| Pokaż moją deklarację ZUS DRA za wrzesień | Existing company tax-report flow, not a public estimate or blank form |
| Utwórz fakturę dla klienta | Existing invoice workflow, not a payment-request letter |

[Forms contract and hosted prerequisites](polish-forms.md). Official form references do not fill or submit tax returns. A generated PDF/DOCX is for user review and signature; its download link expires after ten minutes.