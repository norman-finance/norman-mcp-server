---
name: pl-payroll-month
description: Run the monthly payroll (lista płac) of a Polish sp. z o.o. or JDG with Norman - people and contracts (umowa o pracę, zlecenie, dzieło, powołanie), the month's payout list, approval, payslips, payments, the ZUS KEDU file (DRA, RCA, RSA), ZUS registrations, RUD and the yearly PIT-11, PIT-4R and PIT-8AR. Use when a Polish company or its biuro rachunkowe asks about wynagrodzenia, lista płac, pasek, ZUS DRA, ZUA, RUD, PIT-11 or PIT-4R. Poland only; German payroll is run-payroll-month.
version: 1.1.0
disable-model-invocation: true
argument-hint: "[work month, e.g. 2026-12]"
metadata:
  openclaw:
    emoji: "💵"
    homepage: https://norman.finance
    requires:
      mcp:
        - norman-finance
---

Run one work month of Polish payroll with the user. Polish payroll in Norman is for a sp. z o.o. and for a JDG with staff; a spółka cywilna has none. It is open to the company's owner and its accounting office, with Sp. z o.o. Max or JDG Max (one person) or the payroll add-on for more. A refusal says what is missing.

What differs for a JDG: its lists are entered in the KPiR, not in a ledger (on ryczałt nowhere); it has no board, so no powołanie; its contributions and ZUS file are due by the 20th, not the 15th; and its ZUS file also carries the owner's own contributions.

Norman prepares, never files: ZUS has no API, so the owner sends the KEDU file in Płatnik or ePłatnik, the RUD in PUE ZUS and the PIT files in e-Deklaracje. Never say Norman sent anything to ZUS or the tax office.

1. **Where things stand**: Call `get_polish_payroll_setup` (accident rate, payday, `booksFrom`: from which work month Norman books payroll), `list_polish_payroll_people` and `list_polish_payroll_months`. Ask what changed this month: a raise or a new contract term (`update_polish_payroll_contract`), a new person (`create_polish_payroll_person`, then `create_polish_payroll_contract`; the user enters the PESEL and the bank account in the Norman app under Payroll, People, and `peselRecorded` says whether the PESEL is there), a contract that ends (its `ends_on` and, for employment, `end_mode`). Confirm the statements a person gave (PIT-2, a zero-PIT relief, PPK) with the user; never assume them. A person who joined mid-year from another payroll: `set_polish_year_opening` with the counters of their year so far.

2. **Open the month**: `open_polish_payroll_month` for the work month (and its payday if it differs; the payday decides the ZUS and PIT period). Record what the month held per payout with `update_polish_payout`: sick leave, absences without pay, paid leave, bonuses, a zlecenie's hours or amount, the ekwiwalent of a leaver. A dzieło or a zlecenie paid this month that the list did not open with: `add_polish_payout`. Ask for dates as they are; never invent them.

3. **Review**: `get_polish_payroll_month`. Show each person's gross, ZUS, health, PIT advance, PPK and net, and the employer's cost (`totals`). Explain `issues` in plain words; a `blocking` one stops approval.

4. **Approve**: Only after the user saw the numbers and said to approve, call `approve_polish_payroll_month` with the `fingerprint` of the version they saw and confirmed=true. Lists are approved in payment order within a year. From `booksFrom` the list is booked: a sp. z o.o.'s in the ledger (404/405 against 230, 221, 220; PPK on 249), a JDG's in the KPiR. A mistake found later: `reopen_polish_payroll_month` with the reason (only the list paid last in its year), fix it, approve again.

5. **Documents and payments**: `get_polish_payslip` per payout (a one-hour link). `get_polish_payroll_payments` for the PAYMENT month lists net pay, ZUS to the NRS and the PIT advance to the tax mikrorachunek with their due days; the owner pays at the bank. For a JDG that ZUS amount is the staff's part only: the owner's own contributions, due the same day to the same NRS, are on the month's `ZUS_DRA` report in `list_tax_reports`. Name both, so the owner does not pay too little. For a sp. z o.o. `get_polish_payroll_settlements` shows what the bank has paid of 230, 221 and 249. A JDG has no such accounts: do not read its empty or zero answer as paid.

6. **ZUS**: `get_polish_zus_file` for the PAYMENT month (pay for November paid in December is in December's file), due with the contributions in the next month, by the 15th for a sp. z o.o. and by the 20th for a JDG. A JDG's file is its one DRA of the month, the owner's own contributions included, so the owner sends no second one. After the owner sent it in Płatnik or ePłatnik, `mark_polish_zus_file_sent` on their word; the next file of that month is then a correction (`get_polish_zus_file_status`). New or ended contracts: `list_polish_zus_registrations`, `get_polish_zus_registration_file` (ZUA, ZZA, ZWUA, 7 days), then record the day with `update_polish_payroll_contract`. Each dzieło: `list_polish_rud_contracts`, `get_polish_rud_file` (7 days from signing), then `rud_reported_on`.

7. **The year**: `get_polish_payroll_year`, then `get_polish_annual_payroll_file` for each person's PIT-11 and the payer's PIT-4R and PIT-8AR (e-Deklaracje XML, due by 31 January; the person gets the PIT-11 by the end of February). They are refused for a year whose payroll partly ran elsewhere: those come from the previous payroll.

Important:
- Approving, reopening and recording a sent ZUS file are binding: show the numbers first and wait for an explicit yes.
- Never ask for or repeat a PESEL, a home address, a bank account or a diagnosis in chat; a person may add their data in the Norman app instead.
- The work month (the list) and the payment month (ZUS file, payments, PIT) differ whenever pay goes out the next month.
