---
name: calculators-and-forms
description: Calculate public what-if estimates or find and prepare Polish forms. Use for VAT/net/gross, JDG PIT/ZUS, depreciation, employment cost, company tax/dividends, payment requests, handover protocols, annual leave requests and payment receipts. Triggers include UK salary or dividends, corporation tax, Self Assessment, kalkulator, oblicz, formularz, wezwanie do zapłaty, protokół przekazania, calculator, form generator.
argument-hint: "[calculation or document request]"
---

# Calculators and Polish forms

Use the existing Norman tools to complete the request. Respond in the user's language. The language does not establish tax jurisdiction. Do not ask again for facts already supplied in the conversation. If a named tool is absent from the app turn, discover its exact name with `search_available_tools` before calling it.

## Choose the right tool family

| User intent | Flow |
| --- | --- |
| Hypothetical amount, VAT conversion, B2B/JDG PIT/ZUS, depreciation, employment cost, CIT/dividend | The `calculate_*` tool of that country and topic, such as `calculate_polish_vat` |
| Actual tax due or an existing declaration for the selected company | `list_tax_reports` → `get_tax_report`, or `get_polish_tax_estimates` where applicable |
| Create an invoice in the account | Existing `create_invoice` flow, not a letter template |
| Find an official Polish form or blank document | `list_polish_forms` → `get_polish_form` |
| Prepare a payment request, handover protocol, annual leave request or payment receipt | `get_polish_form` → `generate_polish_document` |

## Public calculations

For a request to calculate without signing in, offer the [public calculator guide](https://github.com/norman-finance/norman-mcp-server/blob/main/docs/calculators-and-forms.md). That separate service exposes `norman_pl_zus_monthly`, `norman_pl_vat` and `norman_de_vat` with an explicit country. Only use tools available in the current client. The steps below describe the connected Norman `calculate_*` tools.

1. Resolve requested country, year and legal form. Use existing company context only when the request concerns that company; a hypothetical Polish scenario must not be replaced with the selected German company's jurisdiction. Never change company selection for public arithmetic.
2. Pick the calculator tool for that country and topic. Follow its input schema and description; ask one concise question for missing required or conditional inputs, including user-confirmed tax regime, VAT rate or relief eligibility. A tool supports only the years its schema lists. Never substitute one for an unsupported year.
3. Send only the tool's own fields: numbers, booleans, enums and the dates it asks for (YYYY-MM-DD), with nested numeric details when required. The tool knows its country. Amounts are major currency units. Do not send names, email, NIP/PESEL, BSN, UTR, National Insurance numbers, tax identifiers, account IDs, documents or the whole conversation. Do not classify a ryczałt rate or determine relief eligibility for the user.
4. Present the returned result with country/year/currency, material assumptions and the returned source link. Do not perform a second calculation using invented formulas. The result is an estimate, not a tax report, filing, eligibility decision or payment.

The calculators: PL `calculate_polish_vat`, `calculate_polish_jdg_annual_tax`, `calculate_polish_zus_monthly`, `calculate_polish_depreciation`, `calculate_polish_company_dividend`, `calculate_polish_sole_shareholder_zus`, `calculate_polish_employment_cost`; DE `calculate_german_vat`, `calculate_german_income_tax`, `calculate_german_self_employed_tax`, `calculate_german_company_tax`, `calculate_german_trade_tax`, `calculate_german_depreciation`; AT `calculate_austrian_self_employed_net_income`, `calculate_austrian_svs_contributions`, `calculate_austrian_profit_allowance`, `calculate_austrian_flat_rate_comparison`, `calculate_austrian_depreciation`, `calculate_austrian_travel_allowance`, `calculate_austrian_tax_calendar`; CZ `calculate_czech_self_employed_tax`, `calculate_czech_flat_tax`, `calculate_czech_sro_or_trade_licence`, `calculate_czech_dividend_or_director_pay`, `calculate_czech_vat_registration`, `calculate_czech_depreciation`, `calculate_czech_travel_allowance`, `calculate_czech_tax_calendar`; NL `calculate_dutch_self_employed_net_income`, `calculate_dutch_legal_form_comparison`, `calculate_dutch_hourly_rate`, `calculate_dutch_hours_test`, `calculate_dutch_vat`, `calculate_dutch_director_pay`, `calculate_dutch_tax_calendar`, `calculate_dutch_depreciation`, `calculate_dutch_kor_check`; GB `calculate_uk_director_pay`, `calculate_uk_corporation_tax`, `calculate_uk_dividend_tax`, `calculate_uk_sole_trader_tax`, `calculate_uk_legal_form_comparison`, `calculate_uk_mtd_check`, `calculate_uk_self_assessment_penalty`, `calculate_uk_self_assessment_calendar`. A British tax year goes by the year it starts in: 2026 is 2026/27. Ask whether the person is a Scottish taxpayer. An sp. z o.o. is not a JDG; shareholder ZUS is not company employer DRA. Annualized JDG illustrations are not monthly filing schedules.

## Forms and documents

1. Search using Polish or English (`pl`, `en`). If a narrow query gives no results, broaden it or inspect a known form ID; do not conclude the feature is absent from one empty search.
2. `payment-request`: wezwanie do zapłaty, payment request, demand letter. `handover-protocol`: protokół przekazania, handover protocol. `annual-leave-request`: wniosek o urlop wypoczynkowy, annual leave request. `payment-receipt`: pokwitowanie odbioru zapłaty, acknowledgment of payment received. Confirm actual receipt and allocation of funds, including remaining amounts, before preparing a receipt. Leave preparation neither approves an absence nor calculates entitlement. Get the current version and required fields. Ask only for missing facts; never invent parties, dates, amounts or interest.
3. Prepare only on the user's request using `generate_polish_document` with that version and exact field keys. PDF is the default unless DOCX is requested. The file is Polish regardless of the chat language. Show the real preview/download returned by the tool. Say that the user reviews and signs; the bearer link expires after 10 minutes and anyone holding it can download it.
4. Any entry with `kind=official`, including PIT, VAT, ZUS, NIP-8, ORD-IN and authorizations, is an official-source reference only. Provide the current authority link and instructions; do not claim to fill, sign, send or file these forms. For the company's prepared ZUS DRA, use its report flow instead of the blank-form entry.

Preparation never sends a reminder, signs a document, files a declaration or pays money. A request to send an account invoice reminder belongs to the separate reminder tool and its own authorization, not this generator. Calculator and form requests do not authorize other account mutations.

If any service returns an error or 404, report the specific unavailable operation. Never fabricate a successful calculation, document or download URL. Refresh the schema after a version conflict; regenerate an expired document only if the user still wants it. A source-code registration alone is not evidence that a service is deployed.
