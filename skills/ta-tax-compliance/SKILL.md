---
name: ta-tax-compliance
description: Tax compliance check for a German or Polish client company. Checks all tax periods (UStVA, ZM and EÜR in Germany; JPK_V7, VAT-UE, PIT or CIT advances and ZUS DRA in Poland), identifies unfiled or overdue reports, verifies tax registration, and generates a compliance summary. Use when a tax advisor asks about tax deadlines, compliance status, or filing obligations.
version: 1.2.0
metadata:
  openclaw:
    emoji: "\U00002705"
    homepage: https://norman.finance
    requires:
      mcp:
        - norman-finance
---

Perform a thorough tax compliance check for the tax advisor:

## Before you start: the client
- Find the client in `list_tax_advisor_clients`: the clients your office has you handle (the lead first), or all of them if you see every client. Pass its `publicId` as `company_id` on every call, reads and writes alike: a call without it is refused (`client_required`) and lists the clients to ask about. If the advisor has not said which client, ask them
- Each result names its client in `activeClient`: name it in your answer, and stop if it is not the client the advisor means
- A 403 `advisor_block_closed` means the office or the client keeps that part of the books closed for you: say which part, and that the office's owner or a manager (or the client, for what it granted) opens it

## Step 1: Check compliance status
- Call `get_tax_compliance_status` with the client's `company_id`
- This returns tax reports status, tax settings, and registration info

## Step 2: Review tax settings
- Call `list_tax_settings` to verify the reporting frequency and VAT configuration
- Check if the settings match the company type (DE: VAT subject, Kleinunternehmer (§ 19 UStG) or VAT-exempt sales (§ 4 UStG, e.g. Heilberufe or Versicherungsvermittler: no input VAT deduction, annual VAT return; a company with only some exempt sales stays VAT subject and books those sales at 0 %, which Norman reports in UStVA Kz 48); PL: VAT-exempt vs. VAT payer, monthly JPK_V7M vs. quarterly JPK_V7K)

## Step 3: Verify registration
Check the following registration details:
- Germany:
  - **Steuernummer** (tax ID): Is it set? Is it in the correct format for the tax state?
  - **USt-IdNr.** (VAT ID): Is it set? Is it needed based on EU trade activity?
  - **Tax state** (Bundesland): Is it correctly assigned?
- Poland (no tax state):
  - **NIP** (tax ID): Is it set?
  - **EU VAT number** (PL + NIP, VAT-UE registration): Is it set? It is needed only for EU trade.

## Step 4: Analyze report filing status
For each unfiled report:
- Identify the report type (DE: USt-VA, ZM, EÜR, annual VAT, trade tax; PL: JPK_V7M or JPK_V7K, VAT-UE, PIT or CIT advance, ZUS DRA, annual PIT, CIT-8)
- Note the period and due date
- Flag if it is overdue

## Step 5: Present the compliance report

### Registration Status
- Tax ID: ✅/❌ with value if present
- VAT ID: ✅/❌ with value if present
- Tax state (German companies): ✅/❌ with name

### Filing Status
| Report Type | Period | Status | Due Date |
|-------------|--------|--------|----------|
| ...         | ...    | ...    | ...      |

### Upcoming Deadlines
- List the next 3 filing deadlines with dates
- Note the standard deadlines:
  - DE:
    - Monthly USt-VA: 10th of the following month (+ Dauerfristverlängerung = 10th of the month after)
    - Quarterly USt-VA: 10th of the month after the quarter ends
    - Annual USt: July 31 of the following year (with advisor extension: end of February of the year after)
  - PL, each moved to the next working day:
    - JPK_V7M or JPK_V7K and VAT-UE: 25th of the following month
    - PIT and CIT advances and ZUS DRA: 20th of the following month
    - Annual PIT (and a JDG's JPK_PKPIR or JPK_EWP): April 30 of the following year
    - CIT-8: end of the third month after the tax year (March 31 for a calendar year)

### Action Items
Prioritized list:
1. Overdue reports that must be filed immediately
2. Reports due within the next 30 days
3. Registration issues that need attention
4. Settings that may need adjustment

Be precise with dates and report periods. Use the tax terminology of the company's country (DE or PL).
