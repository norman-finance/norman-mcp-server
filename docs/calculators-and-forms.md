# Norman Tax Calculators MCP

Estimate Polish ZUS or split VAT into net, tax and gross **without a Norman account or API key**. Use fictional amounts. For your company's books, see [Connect with OAuth](#connect-with-oauth).

## Connect for free

1. Open the [official MCP Registry record](https://registry.modelcontextprotocol.io/v0.1/servers/finance.norman%2Ftax-calculators/versions/latest) for `finance.norman/tax-calculators`. Copy the first URL under `remotes` (the `remotes[0].url` field).
2. In your client, add a remote **Streamable HTTP** server with that URL and no authentication. Refresh its tools. Look for `norman_pl_zus_monthly` or `norman_de_vat`.
3. Try a question below. With Docker MCP Gateway you can also import the registry record directly.

```sh
docker mcp profile create --name "Norman Tax Calculators" --id norman-calc --server "https://registry.modelcontextprotocol.io/v0.1/servers/finance.norman%2Ftax-calculators/versions/latest"
```

The public server covers Germany, Poland, Austria, Czechia, the Netherlands and the UK. Availability varies by country and year. Only select the calculator you need. Other tools can issue a real German invoice or prepare a Polish KSeF file.

## Polish ZUS calculator for a JDG

> Oszacuj ZUS za cały marzec 2026 dla polskiej JDG na skali. Pełny ZUS z chorobowym, dochód do wyliczenia składki zdrowotnej przed odjęciem składek społecznych 10 000 zł. Pokaż składki i sumę.

Public tool `norman_pl_zus_monthly` takes these arguments.

```json
{"country":"PL","year":2026,"month":3,"stage":"full","sickness":true,"form":"scale","income":10000}
```

With these fictional inputs, the [ZUS calculator](https://norman.finance/pl/narzedzia/kalkulator-zus) returned PLN 1,926.76 including the Labour Fund plus PLN 726.59 for health insurance, **PLN 2,653.35** in total. With only `sickness` changed to `false`, the total was PLN 2,527.34.

The example assumes a 1.67% accident rate, no concurrent insurance and no age-based Labour Fund exemption. The monthly tool supports February through December. Confirm eligibility separately. Keep provisional warnings with any forecast.

## VAT calculators for Germany and Poland

| Ask your assistant | Public tool | Example result |
| --- | --- | --- |
| Teile 119 € brutto in Deutschland 2026 bei vorgegebenen 19 % Umsatzsteuer in Netto und Steuer auf. | `norman_de_vat` | [€100 net + €19 VAT](https://norman.finance/de/en/tools/vat-calculator) |
| Split PLN 123 gross at 23% Polish VAT for 2026. Show net and VAT. | `norman_pl_vat` | [PLN 100 net + PLN 23 VAT](https://norman.finance/pl/narzedzia/kalkulator-vat) |

The German tool takes `direction="gross-to-net"` and `rate=19`. The Polish tool takes `from="gross"` and `percent=23`. Include `country` (DE or PL), `year` and `amount`. Both examples assume a confirmed rate.

Use the current input schema in `tools/list`. Leave out names, tax IDs and documents. Keep the source, currency, year and assumptions with each estimate. Calculations do not access accounts, file returns or make payments.

For a second example, [download a workflow for n8n](n8n/README.md) with two sample inputs and compare the results.

## Connect with OAuth

[Connect Norman Finance](connecting.md) to work with company records. Its `calculate_*` tools supply the country automatically. Use `calculate_polish_zus_monthly`, `calculate_german_vat` or `calculate_polish_vat` for estimates. For an annual JDG illustration use `calculate_polish_jdg_annual_tax`. For an existing ZUS DRA use `list_tax_reports` and `get_tax_report`.

The `calculators_and_forms` prompt and [skill](../skills/calculators-and-forms/SKILL.md) cover estimates and [Polish forms](polish-forms.md). Use `list_polish_forms` and `get_polish_form` to find payment requests, handover protocols, annual leave requests or payment receipts. Request a PDF or DOCX with `generate_polish_document` for review and signature. Confirm receipt and allocation of funds before preparing a payment receipt. Leave requests require separate approval. Download links expire after ten minutes. Official form references do not submit declarations.
