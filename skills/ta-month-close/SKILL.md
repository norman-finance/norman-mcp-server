---
name: ta-month-close
description: Close, reopen or check a German client's VAT period for a tax advisor, and read the state of its year. Use when a tax advisor says a month, quarter or year is done, asks what changed after a close, or asks whether a year is closed.
version: 1.2.0
metadata:
  openclaw:
    emoji: "\U0001F512"
    homepage: https://norman.finance
    requires:
      mcp:
        - norman-finance
---

Help the tax advisor close a client's period:

## Before you start: the client
- Find the client in `list_tax_advisor_clients`: the clients your office has you handle (the lead first), or all of them if you see every client. Pass its `publicId` as `company_id` on every call, reads and writes alike: a call without it is refused (`client_required`) and lists the clients to ask about. If the advisor has not said which client, ask them
- Each result names its client in `activeClient`: name it in your answer, and stop if it is not the client the advisor means
- A 403 `advisor_block_closed` means the office or the client keeps that part of the books closed for you: say which part, and that the office's owner or a manager (or the client, for what it granted) opens it

## Step 1: Find the period
- Call `list_clients_for_period` with the period the advisor names. Without one, take last month
- `close.period` is the client's VAT period that closes from here: the month of a monthly filer, the quarter of a quarterly filer, otherwise the year. If it is null, the picked period spans several VAT periods: ask which one
- `close.canChange` is false while the period runs or when the advisor may not write bookings. Say so

## Step 2: Name what is open
- If `close.period` differs from the period you read, call `list_clients_for_period` again with `close.period`: the counts must be those of the VAT period that closes
- Name the open items of that VAT period: `documentsWithoutBooking`, `missingDocuments` and `openBookings`
- Open items never block the close. Say this plainly and let the advisor decide

## Step 3: Close, with the advisor's yes
- This is a write. Ask first, then call `close_client_period` with the client and the VAT period
- Closing keeps a record of the bookings and documents the period holds now. It locks nothing: the client can still change the period and sees nothing of the close
- A late document keeps its legal date, also in a closed period

## Step 4: Changes after the close
- `close.changes` counts the changes since the close, also in a quarter or year whose months the advisor closed one by one. `get_client_period_close_changes` names them per closed period: new, changed and removed bookings, and new documents. A new booking counts even before it is reviewed
- The document facts are null while the client's documents are closed to the advisor. Say so instead of reading them as zero
- To accept them, close the period again with the advisor's yes: it takes a new record
- Call `reopen_client_period` only when the advisor asks for it

## Step 5: The year
- Pick the calendar year: `year.closed` and `year.missing` give its state
- A self-employed year is closed when its last period is closed and the EUeR and, where due, the annual VAT return are filed. There is no extra step to close it
- A GmbH's or UG's year is closed when its annual close is locked: read it with `list_annual_closes` and `get_annual_close`. Its months read as closed then, with 0 changes. They do not close or reopen here: the API answers `year_closed`
