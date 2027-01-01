# Changelog

Changes to the hosted Norman MCP server at `https://mcp.norman.finance/mcp`.
The full list of tools is in [docs/tools.md](docs/tools.md).

## Unreleased

- `get_polish_jpk_register`, `explain_tax_report` and the JPK readiness skill say where a correction counts: one that
  lowers a sale is in the JPK_V7 of the month it was issued, not of its invoice. Before, assistants called the invoice's
  month wrong.
- `list_tax_reports` and `get_tax_report` mark an open German ZM of a period without sales to businesses in other EU
  countries with `nothingToReport`. None is filed for it (§ 18a UStG) and the app does not show it. Before, assistants
  called it open and due. The financial overview and the event `tax_report.deadline_approaching` leave it out.
- `get_invoice` finds a document by a number with slashes again (`FV/0012/10/2026`, usual in Poland). The check of ids
  refused such a number before the search.
- `get_cash_forecast` counts the VAT of finished periods for Swiss, Austrian, Czech and Dutch businesses, and the direct
  federal tax of a Swiss GmbH or AG. Needs the API's forecast taxes of these countries.
- `list_company_categories`: `search` also takes an everyday word in the owner's language, such as "Porto", and returns the
  account the company books it on. `categorize_transaction` answers such a word the same way. Needs the API's everyday
  words.
- `update_transaction` takes `category_for_all_items`: one category for every line of a split booking in one call. The
  lines keep their amounts, VAT rates and cost centers; a VAT-free category takes their VAT away. Before, an assistant
  had to send all lines again. Needs the API's `category_for_all_items`.
- `pay_booking` and the reconciliation skill say how to book a sale that PayPal, Stripe or a card paid less its fee: the
  sale in full and the fee as an expense. Before, assistants called the sale's euro value wrong.
- `answer_likely_duplicate`: a document that looks like a duplicate of another one is kept and not booked twice. The user
  says whether it belongs to the same booking or is a purchase of its own. Needs the API's `duplicate` endpoint.
- `list_attachments` states the VAT per rate (`vatByRate`) of a document with several rates, from the lines Norman read,
  so a restaurant receipt with 7 % and 19 % can be split without asking the user for its figures. Needs the API's field.
- The bookkeeping bot's questions on a business meal and a gift can be answered: `answer_bookkeeping_question` takes
  `note` (the occasion and the guests) and `count` (how many people got the gift). `create_transaction` and
  `update_transaction` name the field that keeps the note. An operation the owner settled after a run no longer reads as
  one still waiting for them (`outcomeBefore` in `list_bookkeeping_run_rows`).

Older changes are in the [history of this file](https://github.com/norman-finance/norman-mcp-server/commits/main/CHANGELOG.md).
