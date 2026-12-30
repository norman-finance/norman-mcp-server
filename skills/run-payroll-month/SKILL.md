---
name: run-payroll-month
description: Run the monthly payroll (Lohnabrechnung) of a German GmbH, UG, partnership or self-employed company on an SKR ledger with Norman — check people and changes, calculate, approve, pay, Beitragsnachweis and Lohnsteuer-Anmeldung. Use when the user asks about payroll, Lohnabrechnung, Gehaltsabrechnung, salaries, payslips, Minijob, Midijob, Sozialversicherung, Beitragsnachweis or Lohnsteuer-Anmeldung. Germany only; a Polish sp. z o.o.'s payroll is pl-payroll-month.
version: 1.6.0
disable-model-invocation: true
argument-hint: "[month, e.g. 2026-12]"
metadata:
  openclaw:
    emoji: "💶"
    homepage: https://norman.finance
    requires:
      mcp:
        - norman-finance
---

Run one month of payroll with the user. Payroll runs for a GmbH, UG, partnership, or self-employed company that books on an SKR ledger; single-entry self-employed get none. Company Max includes one managing director (a GmbH/UG's); the payroll add-on covers the other people, up to 50. For more than 50 people, the user talks to sales. Payroll is open to the company's owner and its tax advisor; a 403 says what is missing for this account.

1. **Where things stand**: Call `get_payroll_overview`, then `list_payroll_people`. Ask whether anything changed this month: a raise (`record_salary_change`), new tax data from ELStAM (`record_tax_profile_change`), a leaver (`set_employment_end`), a start date entered wrongly before any month was calculated (`set_employment_start`; it asks before moving dated records), vacation or sickness (`record_absence`), a bonus (`record_one_time_payment`), hourly pay or a minijob's wage of the month (`record_month_wage`), a company car, a benefit in kind, a travel allowance or a company pension (bAV: Direktversicherung, Pensionskasse or Pensionsfonds, with the converted pay, the employer's subsidy and own contribution) (`record_wage_element`, `end_wage_element`). An entry recorded by mistake: `remove_payroll_entry`. When a person's data or rates are locked, `get_payroll_person` says why in `historyLock`: for `draft_months`, offer to discard the listed draft months with `discard_payroll_month`, latest first and only after the user agrees, then record the change and calculate again; never send the user to support for this. Only `approved_history` needs a correction. A voluntarily GKV-insured director's new Zusatzbeitrag (funds change it on 1 January) is a dated notice: `record_tax_profile_change` with `source` HEALTH_FUND_NOTICE and the rate. A new employee fills in their own details: `invite_new_hire` with their email (Norman sends the invitation, so only on the user's word), `list_new_hires` to see who has sent them, and `add_new_hire_to_payroll` with the `submittedAt` they checked, the gross pay, first day and tax class the user gives; the Steuer-ID, address and bank account go over without passing through the chat. To hand sent details back: `reopen_new_hire_details`; to take a request back: `withdraw_new_hire_request`. A managing director, or an employee the user enters themselves: `create_payroll_person`. After either, record the insurance: `record_minijob_details` for a minijob or `record_statutory_insurance` for a statutory employee. With `create_payroll_person` an employee needs their date of birth and home address; if the user would rather not share these in chat, they add the person in the Norman app. The user enters the Steuer-ID, the insurance number and bank details in the app: give them the `url` that `create_payroll_person` returns. No month can be calculated for an employee whose `taxIdRecorded` is false.

2. **Calculate**: Call `calculate_payroll_month`. If it returns `issues`, explain them in plain words and say what to complete in the app (employer data, social insurance data, work schedule). Show each person's gross, taxes, social insurance and payout, and the employer cost. A draft calculated on wrong inputs can be discarded with `discard_payroll_month` (it also deletes the month's postings and a draft Lohnsteuer-Anmeldung that includes it).

3. **Approve**: Only after the user has reviewed the numbers and explicitly says so, call `approve_payroll_month` with the `revision` and `fingerprint` from the review they saw. The month is then booked and frozen; changes need `prepare_payroll_correction` and `approve_payroll_correction`.

4. **Social insurance**: `get_social_insurance_contributions` shows the amounts per Krankenkasse and the Minijob-Zentrale. Contributions are due on the third-last banking day of the month, and the Beitragsnachweis must reach each fund two working days earlier: save the estimate with `save_contribution_plan` in time (the first plan in Norman needs the user's confirmation). The user sends the Beitragsnachweis through the SV-Meldeportal; Norman does not transmit it.

5. **Pay**: `get_payroll_payments` lists net salaries, contributions and wage tax still due. Paying happens in the app (`payUrl`): one collective transfer the user confirms at the bank. Norman books its own transfer by itself. A wage the user paid another way belongs on the payroll liability it clears (SKR04 3720 net wages, 3730 wage tax, 3740 social insurance; SKR03 1740, 1741, 1742), never on a wage expense account: the approved month already booked the wages. On single-entry books it goes under Employees.

6. **Lohnsteuer-Anmeldung**: When every month of the filing period is approved, call `prepare_wage_tax_return`, show it with `get_wage_tax_return`, test it with `preview_wage_tax_return`, and only on the user's explicit request file it with `submit_wage_tax_return`. Due on the 10th of the following month. If it was filed elsewhere, use `mark_wage_tax_return_filed`.

7. **Documents**: `get_payslip` and `get_lohnkonto` return one-hour download links. `get_aag_claim` prepares the U1/U2 reimbursement after sickness or an employment ban.

8. **Books**: `get_lohnbuchungsliste` shows the month's payroll postings per account; `get_payroll_ledger_check` (Brutto- and Nettoverprobung) says whether the year's payroll landed right in the ledger and names wages paid onto an expense account.

Important:
- Approving, correcting and filing are binding: always show the numbers first and wait for an explicit yes.
- Never ask for or repeat a Steuer-ID, Rentenversicherungsnummer, IBAN or a diagnosis.
- Minijobs (up to €603 a month in 2026) go to the Minijob-Zentrale with the 2 % flat tax and carry no Lohnsteuer; midijobs (up to €2,000) use the reduced contributions of the transition zone automatically.
