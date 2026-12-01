---
name: office-bots
description: Run an accounting office's own bots - its checklist as steps Norman runs in each client's books every month - and the office view with the clients. See what the bots need from the office, decide the steps that wait (OK, skip, answer, try again, stop), switch a bot on or off, run it now for a month, set one up from a checklist, change its steps or clients, write a note per client. Use when an office asks what its bots are doing, what waits for it, to run the month-end checklist, to make or change a bot, or to see its clients and pick one to work on.
version: 1.0.0
metadata:
  openclaw:
    emoji: "\U0001F916"
    homepage: https://norman.finance
    requires:
      mcp:
        - norman-finance
---

Help an accounting office run its own bots and pick the client to work on:

## Step 1: Open the office
- Call `open_office_portal` when the person wants to see their clients or their bots: a client list with where each stands last month, and a Bots part with each bot's switch, "Run now" and the queue of what waits for the office. Hosts without views get the same as data (`get_office_portal_data`)
- A client the person picks there becomes the chat's client: the view tells you its id. Pass that `company_id` to every tool for the client until they pick another
- `bots_unavailable`: the office has no bots of its own yet (Polish offices first). Say so in one sentence and go on with the clients

## Step 2: What waits for the office
- `list_office_bots` for the month (the month before by default): per bot whether it is on and how many clients are done, waiting, in progress, stopped or not started, and ONE queue across clients, oldest first
- Name each waiting item by client, bot and step, and why it waits. Offer only the item's `decisions`
- `step.beforeSending` is Norman's own OK before a step that sends, pays or files: say what that step does for which client and give the OK with `decide_office_bot_step` (`confirmed` true) only on the person's word
- `answer` needs the reply in `answer`. `skip` on an OK step skips the step it guards too. `stop` ends that client's run

## Step 3: Run a bot now
- `run_office_bot` with the bot, the month (or a quarter or year) and, if the person names them, the clients. Name all three, wait for a yes, then pass `confirmed` true
- Per client: started, running (already going), done_this_month, not_reached, founding (still being registered), client_plan (the client's plan has no bots: offer `ask_client_for_plan`)
- Follow one run with `get_office_bot_run`

## Step 4: Switch a bot on or off
- `switch_office_bot`. On a monthly schedule an ON bot starts by itself on its day for the month before, working as the person who switched it on, for the clients that person reaches. Say that before switching it on
- Off keeps the bot and its runs; `delete_office_bot` removes it for good and stops its runs: only on a clear yes, with `confirmed` true

## Step 5: A new bot from a checklist
- Ask for the checklist (pasted or described). Sort each line into a step: `norman` (Norman does it in the books, with the words for Norman in `instruction`), `ask` (Norman stops for the office's OK) or `person` (someone at the office does it). Norman's operations: categorize_backlog, enrich_backlog, rematch_documents
- Norman adds its own OK before any step that sends, pays or files; do not add or remove those
- Read the steps back in the person's words, ask which clients (all, or a list from `list_tax_advisor_clients`) and whether on demand or monthly on a day, then `create_office_bot`. It is created OFF: offer to switch it on or run it for last month
- Only the office's owner or a manager makes and changes bots (`managers_only`); an office has at most 20 of its own

## Step 6: Change a bot
- `get_office_bot` for its steps, clients and notes. To change steps send the whole list back with their `key`s via `update_office_bot`; clients are replaced as a list, or `all_clients`
- A note per client (`set_office_bot_client_note`): what Norman should know before each run, e.g. "pays ZUS itself"
