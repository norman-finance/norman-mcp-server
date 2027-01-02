---
name: bookkeeping-bot-run
description: Run Norman's bookkeeping bot over a month, quarter or year, the way the "Run the bookkeeping bot" button on Accounting → Operations does. It confirms what the documents prove, fixes VAT, category or supplier country from the document, and leaves questions and missing documents for the owner, who answers them one at a time. Germany and Poland, paid plans. Use when the user wants the books checked before the VAT return, says "run the bookkeeping bot", "check my October", "prüfe meine Buchungen", "sprawdź moje księgowanie", or asks what the bot left for them.
version: 1.0.0
argument-hint: "[period, e.g. October 2026 or Q3 2026]"
metadata:
  openclaw:
    emoji: "🧾"
    homepage: https://norman.finance
    requires:
      mcp:
        - norman-finance
---

Guide the owner through one run of the bookkeeping bot. The bot changes bookings in their books, so every decision stays theirs: never answer a question, mark a document as not needed, undo or stop on the owner's behalf.

## Before you start
- An accounting office (a tax advisor account) runs the bot in a client's books: find the client in `list_tax_advisor_clients` and pass its `publicId` as `company_id` on every call below. Each result names its client in `activeClient`: name it in your answer. For many clients at once, see "For an accounting office" below.
- Call `get_bookkeeping_run` without `run_id`:
  - `locked` true: the bot is part of Norman's paid plans and this company is on the free plan. Say so in one sentence, give the plans page (`plansUrl`) and stop. An office says the client chooses the plan and offers to ask them (`ask_client_for_plan`).
  - `run.active` true: a run is still going. Follow it (Step 2) instead of starting another.
  - A finished run of the period the owner means that is not undone (`undoneAt` empty): offer its results (Step 3) before running again.

## Step 1: Pick the period
- The owner named one: a month (`period` month, `year`, `number` 1-12), a quarter (`period` quarter, `number` 1-4), a year (`period` year), or exact dates (`period_start`, `period_end`).
- Otherwise take `suggestedPeriod`: the last full quarter for a quarterly VAT filer, the last full month for everyone else, as the app reads the company's sales VAT setting. That is the period of the next VAT return: the UStVA in Germany, the JPK_V7 in Poland (JPK_V7K quarterly, JPK_V7M monthly).
- Say the period in one line ("October 2026, the period of your monthly VAT return") and start only on the owner's yes: `start_bookkeeping_run`. Without arguments it takes the same suggested period.
- `started` false: a run of this company is still going. Follow that one.
- `subscription_required`: the bot is in the paid plans; give `plansUrl`. `office_running`: the company's accounting office is running the bot in these books now; its results show in Norman when it is done.

## Step 2: Wait for it
- Call `get_bookkeeping_run` with the run's `id` and `wait_seconds` 20, again until `active` is false. Say how far it is (`checked` of `total`) once if it takes a while, not after every call.
- `status` failed: the run stopped on its own; what it did stays. Offer to start it again.
- `status` stopped: someone stopped it; what it did stays.

## Step 3: Summarize like the app
One short paragraph, in the owner's language:
- "<period> is checked: N operations, X confirmed, Y fixed." (`total`, `confirmed`, `fixed`)
- `decisions` above 0: "Z need your answer." `waitingForDocuments` above 0: "W wait for their documents." These are counted apart: a missing document is not a decision.
- `vatChange` other than 0: the fixes add that much input VAT (positive) or take it out because the documents do not show it (negative).
- Nothing open (`needsYou` 0) on a month or a quarter: the period is ready for the VAT return (the UStVA in Germany, the JPK_V7 in Poland). Filing is a separate step the owner starts.
- Every change can be undone. Offer to go through the questions now, and to show what the bot fixed (`list_bookkeeping_run_rows` with `show` fixed: each operation's `checked` has what the document states, what the booking has now and what it had before, `was`).

## Step 4: The questions, one at a time
- `list_bookkeeping_run_rows` with `show` questions. Take one operation at a time: name it (name, date, amount), say what the bot asks and why, and give its options in plain words:
  - `asset`: an asset written off over `months` months, or an expense of the month? (its net amount is above `threshold`)
  - `owner`: what was this payment to `name`? A private withdrawal, the managing director's salary, a loan to the director, expenses paid back, or a profit payout. Offer only the options the question lists.
  - `category`: the review suggests `target.name` instead of `was`, because `why`. Apply it or keep the booking.
  - `vat`: the review suggests `rate` % instead of `was` %, because `why`. Apply it or keep the booking.
  - `meal`: what was the occasion and who was at the table, the owner included? Answer `noted` with both in `note`, in the owner's words. `private` only when listed.
  - `gift`: how many people got it? One: `one`. More: `several` with `count`.
  - `unusual`: `why`. Keep it as booked, or the owner changes it in Norman.
  - `white_list` (Poland): on `date` more than 15,000 PLN went to an account that is not on the VAT white list for `nip`. Did the company report the payment to the tax office within 7 days (ZAW-NR)? With `not_deductible` in the options the invoice was issued before 1 January 2027: an unreported payment is no tax cost, and the answer books it so. With `not_reported` (`about` vat_liability) the cost stays either way: the company can be liable for the VAT the supplier does not pay, unless it reported the payment or used split payment.
- Wait for the owner's answer, then call `answer_bookkeeping_question` with that option exactly as listed. Never choose for them, not even an obvious one.
- After an answer the bot checks the operation again: say what it is now (confirmed, fixed, or still waiting for its document).
- The owner skips one: leave it open. It stays in Norman for later.

## Step 5: Missing documents
- `list_bookkeeping_run_rows` with `show` documents lists the operations without a document. Show them together (name, date, amount), not one question each.
- An operation whose `checked` carries `hint` not_needed: the bot thinks it needs no document (source habit: the owner's earlier bookings of this supplier; source review: the AI review, with `why`). Say so; the owner decides.
- Only when the owner says an operation needs no document: `mark_bookkeeping_no_document` for that operation. Never on a hint alone, and never for all of them unless the owner says so for each.
- The owner adds the others in Norman (upload, or a match from a connected source). The next run compares them with the bookings.

## Undo and stop
- `undo_bookkeeping_row` puts one operation back as it was before the bot: its fix, the answer booked on it and its confirmation. Only when the owner asks.
- `undo_bookkeeping_run` puts back everything the run changed. Say first how many operations it reopens (`confirmed` plus `fixed`), then undo only on the owner's yes.
- `stop_bookkeeping_run` while it goes, only when the owner asks. What it did so far stays.

## For an accounting office
- `list_clients_bookkeeping_runs` for a period (the last full month unless the advisor names one) gives each client's state: ready, client (waits for the client's documents), office (waits for the office), running, not_checked, failed or no_plan.
- `start_clients_bookkeeping_runs` with the ids of the clients whose `canRun` is true, after the advisor confirmed the clients and the period. It runs one client after another.
- Then go through one client at a time with the steps above and its `company_id`. The questions are the office's to answer: the advisor decides, not the client.
- Documents only the client has: `ask_client_for_bookkeeping_documents` sends the client one request that lists them (Norman's messages and an e-mail). Show the client, the count and the text first, and send only on the advisor's word.
- `no_plan`: the client's plan has no bot. Offer to ask the client to choose one (`ask_client_for_plan`).

## How to speak
- Say operations and documents, not rows and facts. Do not name tools or codes to the owner: say what they mean.
- Keep each answer short. One question at a time.
