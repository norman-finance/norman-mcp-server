# Five free n8n workflows for Norman Tax Calculators

Import one JSON file with **Import from File** and select **Execute workflow**. Each workflow runs manually on two fictional scenarios. Open **Edit scenarios** to replace the numbers. Use only the fields in the [live schema](https://norman.finance/api/calculators). Keep personal data, IDs and invoices out of this public endpoint.

Each workflow calls one read-only tool twice at `https://norman.finance/api/calculators/mcp` using the native MCP Client v1.1 over Streamable HTTP. No credentials, language model, schedule, webhook or account access. The last step returns one item per example, a comparison or batch total, the original inputs, source and assumptions. All examples use 2026. A failed call stops the workflow.

| Workflow | Example | Expected result for the bundled inputs |
| --- | --- | --- |
| [Split German invoice amounts into net and VAT](de-vat.json) | Compare two gross invoice amounts at manually confirmed German rates. Replace the sample amounts and rates with hypothetical figures in EUR. | Vat total 19.00 and 7.00 EUR. Total 26.00 EUR. |
| [Check Polish invoice totals from net amounts](pl-vat.json) | Calculate VAT and gross totals for two net prices in PLN. Supply the confirmed rate per line. This workflow does not select a VAT rate. | Gross invoice total 123.00 and 270.00 PLN. Total 393.00 PLN. |
| [Compare two Polish JDG tax scenarios](pl-jdg.json) | Compare annual results for skala and liniowy with identical revenue, expenses and ZUS stage. Enter annual PLN excluding deductible VAT. The example assumes a complete year on full ZUS. | Annual net income 106,978.87 and 103,638.03 PLN. Difference from first scenario -3,340.84 PLN. |
| [Compare two monthly salary budgets in Poland](pl-employer.json) | Compare annual employer costs at two different monthly gross salaries in PLN. The illustration uses one employment contract and equal salaries across the year. Review the assumptions before using it. | Annual employer cost 115,660.80 and 144,576.00 PLN. Difference from first scenario 28,915.20 PLN. |
| [Compare German trade tax at two municipal rates](de-gewerbesteuer.json) | Hold a corporation’s modeled annual profit constant and compare two hypothetical Hebesätze. Enter each multiplier in percent and profit in EUR. | Annual trade tax 10,412.50 and 12,792.50 EUR. Difference from first scenario 2,380.00 EUR. |

These are examples, not filing instructions. Keep assumptions with every result. Public calculators cannot access your books. For a review of real expenses, [connect a Norman account](https://norman.finance/de/en/mcp?utm_source=n8n&utm_medium=referral&utm_campaign=tax_calculators#ask) and ask which receipts are missing.
