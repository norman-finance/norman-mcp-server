# Tools

The hosted Norman MCP server offers 546 tools. Your AI client
picks them by itself; you never need to call one by name. Tools marked
**reads** only read your data.

This page is generated from the server's tool list at each release.

## Company and overview

| Tool | What it does | |
| :-- | :-- | :-- |
| `get_cash_forecast` | The company's cash forecast: its bank balance on each of the next 60 days, the lowest day and what causes it, and every payment behind the line. | reads |
| `get_company_balance` | Get the current balance of the company. | reads |
| `get_company_details` | Get detailed information about the user's company. | reads |
| `get_counterparty_totals` | Totals per client (INCOME) or per vendor (EXPENSE) over a period, largest first, with the number of bookings each: the figures behind the Insights chart "who pays you" / "whom you pay". | reads |
| `get_financial_overview` | Get a financial overview in one call: company, current balances, period revenue/costs/profit, current tax estimates and next VAT period. Independent reads run concurrently. | reads |
| `get_partnership_profit_key` | Germany only. Whether a German partnership's partners can be declared for a year: at least two partners, and shares that add up to exactly 1 on every day of the year. | reads |
| `list_coa_templates` | List available Chart of Accounts templates (e.g. SKR03, SKR04, PL_KPIR, PL_FULL) supported for the selected company. | reads |
| `list_companies` | List every company the user can work in: the ones they own or are a member of, and the ones they advise as a tax advisor. | reads |
| `list_company_categories` | List categories from the selected company chart (SKR03/SKR04, PL_KPIR or PL_FULL). Use these company-specific IDs whenever usesCompanyChart or isSme is true. | reads |
| `list_partnership_partners` | Germany only. The partners (Gesellschafter) of the selected company when it is a German partnership: a GbR, an eGbR or a PartG (company details: isPartnership true). | reads |
| `trigger_datev_export` | Germany only. Export DATEV and return a downloadUrl valid for one hour. By default GmbH/UG use the complete Ledger, including opening, manual, payroll, depreciation and closing entries; other companie… |  |
| `update_company_details` | Update company information. |  |

## Clients

| Tool | What it does | |
| :-- | :-- | :-- |
| `create_client` | Create a new client. |  |
| `delete_client` | Delete a client. |  |
| `get_client` | Get detailed information about a specific client. | reads |
| `list_client_duplicates` | Find clients that look like the same company. | reads |
| `list_clients` | Get the company's clients, or only those whose name, contact person or email contains `search`. | reads |
| `mark_clients_not_duplicates` | Take a group out of list_client_duplicates when the user says the clients are different companies. The clients, their bookings and their documents do not change. |  |
| `merge_clients` | Merge duplicate clients into the one to keep. This cannot be undone: ask the user which client to keep before you call it. |  |
| `update_client` | Update an existing client. |  |

## Vendors

| Tool | What it does | |
| :-- | :-- | :-- |
| `create_vendor` | Create a new vendor (supplier). |  |
| `delete_vendor` | Delete a vendor. |  |
| `get_vendor` | Get detailed information about a specific vendor. | reads |
| `list_vendor_duplicates` | Find vendors that look like the same supplier. | reads |
| `list_vendors` | Get a list of all vendors (suppliers) for the company. | reads |
| `mark_vendors_not_duplicates` | Take a row out of list_vendor_duplicates when the user says the vendors are different companies. The vendors and their bookings do not change. |  |
| `merge_vendor_with_suggestion` | Tell Norman that an own vendor is a suggested brand (for example "amazon"). |  |
| `merge_vendors` | Merge duplicate vendors into the one to keep. This cannot be undone: ask the user which vendor to keep before you call it. |  |
| `update_vendor` | Update an existing vendor. Only the fields you pass are changed. |  |

## Products and services

| Tool | What it does | |
| :-- | :-- | :-- |
| `archive_product` | Archive a product: it stops being offered for new invoices; existing invoices keep their lines. Restore it later with update_product(status="active"). |  |
| `create_product` | Create a catalog product or service. |  |
| `get_product` | Get one product with its usage (how many invoices and recurring invoices use it). | reads |
| `list_products` | List the company's catalog products and services. | reads |
| `list_units` | List the company's own units of measure (besides the built-in items, hours and days) with the UN/ECE code its EN 16931 e-invoices send for each. | reads |
| `set_unit_code` | Choose the UN/ECE code EN 16931 e-invoices send for one of the company's own units, when the code Norman reads from the name is wrong (it falls back to C62, "one", for names it does not know). |  |
| `update_product` | Update a product. Only the given fields change; existing invoices are never touched. |  |

## Stock

| Tool | What it does | |
| :-- | :-- | :-- |
| `create_inventory_count` | Start a stock count (Inventur, spis z natury, inventura): a draft sheet prefilled with the journal's stock on the day, which the owner corrects to what was physically counted (set_inventory_count_line… |  |
| `delete_stock_movement` | Delete a stock movement recorded by mistake. A stock count's adjustment is undone by reopening the count. |  |
| `finalize_inventory_count` | Finalise a stock count after the owner confirmed the sheet: each difference to the journal becomes an adjustment on the count's day, so the stock afterwards is what was counted. |  |
| `find_stock_documents` | The document lines of a period that have not moved stock yet: the work list for record_stock_movements. | reads |
| `get_inventory_count_file` | The count sheet as a PDF to print and sign: a spis z natury for Polish books, an Inventurliste for German and Austrian ones, an inventurní soupis for Czech ones. Returns a temporary download link. | reads |
| `get_inventory_counts` | One stock count with its sheet and what the books need (`bookkeeping`), or, without count_id, the list of the company's counts. | reads |
| `get_stock` | What is on stock: quantity and value of every goods item, valued at the moving weighted average purchase cost. | reads |
| `list_stock_movements` | The stock journal, newest first. | reads |
| `record_stock_movements` | Record stock movements in one batch (up to 500). |  |
| `set_inventory_count_lines` | Enter what was counted on a draft count. A line names a goods product, its counted quantity and, optionally, its unit price in cents (the journal's average cost otherwise). |  |

## Invoices

| Tool | What it does | |
| :-- | :-- | :-- |
| `cancel_invoice` | Reverse an issued invoice with a cancellation invoice (Stornorechnung; for a Polish company a faktura korygująca to zero). |  |
| `create_credit_note` | Credit part or all of an issued invoice with a credit note (Rechnungskorrektur; for a Polish company a faktura korygująca). |  |
| `create_delivery_note` | Make a delivery note (Lieferschein) from an issued invoice or an approved quote. |  |
| `create_invoice` | Create a new invoice. Ask for additional information if needed, for example: - If the client is not found, ask for the client details and create a new client if necessary. |  |
| `create_recurring_invoice` | Set up a recurring invoice: a template and a rule. Norman makes nothing in advance. On each run date it makes one ordinary invoice from the template, with the next number of the company's normal seque… |  |
| `delete_invoice_draft` | Delete a draft of an invoice, quote, credit note or delivery note, or an issued credit note or cancellation invoice made by mistake. This cannot be undone. |  |
| `duplicate_invoice` | Copy an invoice or a quote into a new draft of the same kind. |  |
| `end_recurring_invoice` | End a recurring invoice for good, including ongoing contract billing. Invoices it already made stay as they are. |  |
| `get_einvoice_xml` | Get the e-invoice XML for a specific invoice. | reads |
| `get_invoice` | Get detailed information about a specific invoice or quote. | reads |
| `get_invoice_email_settings` | Read the company's reminder rule (steps, days, fees) and whether it gets a copy of client emails. | reads |
| `get_invoice_preview` | Get a visual preview of an invoice. | reads |
| `get_invoice_settings` | Read the active company's logo and defaults for future invoices and quotes. | reads |
| `get_recurring_invoice` | Get a recurring invoice: its template, rule, mode, status (active, paused, ended), nextRunOn, the next dates and the invoices it made. | reads |
| `link_transaction` | Pay an invoice with a transaction and finalize the transaction. |  |
| `list_invoice_email_templates` | List the email wording for each document type and reminder step in one language. | reads |
| `list_invoice_emails` | List every email to the client about an invoice or quote, newest first. | reads |
| `list_invoice_templates` | List templates, appearance choices, defaults and the active company's plan access. | reads |
| `list_invoices` | List invoices with optional filtering. To open one document by its number, call get_invoice with the number. | reads |
| `list_recurring_invoices` | List the company's recurring invoices with client, amount, rule, mode, status and nextRunOn. | reads |
| `make_invoice_recurring` | Repeat an existing invoice. It becomes the first of a series; Norman makes the next invoices on the rule, each billing the period after the one before. An invoice of an ended series can repeat again. |  |
| `pause_recurring_invoice` | Pause a recurring invoice: Norman makes no invoices until it is resumed. |  |
| `record_invoice_payment` | Record a payment that is not in the bank feed (cash, card, PayPal or a bank account Norman does not see) and let it pay the invoice, in one step: if the invoice cannot take it, no payment is saved. |  |
| `reset_invoice_email_template` | Delete the company's wording for one email and go back to Norman's default text. |  |
| `resume_recurring_invoice` | Resume a paused recurring invoice. It carries on from the next date; dates missed while it was paused stay skipped. |  |
| `save_invoice_email_template` | Save the company's wording for one kind of email in one language. |  |
| `send_invoice` | Send an invoice or quote to the client by email, with the PDF attached. |  |
| `send_invoice_overdue_reminder` | Send a payment reminder for an unpaid invoice by hand, one level above the last one. |  |
| `skip_invoice_reminder` | Stop a planned reminder: an email with status "scheduled" from list_invoice_emails. |  |
| `update_invoice` | Update invoice/quote fields, lines, dates, branding, payment or email settings. |  |
| `update_invoice_email_settings` | Change the company's reminder rule or its own copy of client emails. |  |
| `update_invoice_settings` | Change company defaults for future invoices and quotes. Existing documents keep their design. |  |
| `update_recurring_invoice` | Update a recurring invoice: its template, its rule or its mode. |  |

## Offers

| Tool | What it does | |
| :-- | :-- | :-- |
| `convert_offer_to_invoice` | Convert a quote into a draft invoice. |  |
| `create_offer` | Create a new offer/quote, with the same line, design, payment and sender options as create_invoice. Omit document_design, colour and font to inherit company branding. |  |
| `get_offer` | Get detailed information about a specific offer/quote. | reads |
| `list_offers` | List offers/quotes with optional filtering. | reads |
| `send_offer` | Send an offer/quote via email. |  |

## Contracts

| Tool | What it does | |
| :-- | :-- | :-- |
| `prepare_invoice_from_contract` | Contract to invoice: save a source contract and extract an editable invoice proposal. |  |

## Bills

| Tool | What it does | |
| :-- | :-- | :-- |
| `approve_bill` | Record the signed-in person's approval of a bill at the step it waits at. Only on that person's explicit word for this bill, after they saw its amount, payee and document; never on your own judgement. |  |
| `cancel_bill` | Cancel a bill that will not be paid (sent twice, withdrawn by the supplier, replaced by a corrected invoice): it is kept as CANCELLED and leaves the bills to pay. Moves no money. |  |
| `cancel_bill_payment` | Germany only. End a bill payment whose bank page (the finAPI web form from ``pay_bill``) the user closed or aborted before the bank confirmed it, so the bill can be paid again. |  |
| `cancel_payment_run` | Cancel a prepared payment run; its bills stay open and can go in another run. A sent run, or one whose bank file was made, is not cancelled here. Moves no money. |  |
| `create_bill` | Record an incoming invoice/payable when the user asks to add a bill. |  |
| `create_recurring_bill` | Add a recurring bill: a supplier paid the same amount on a schedule by transfer (rent, leasing, a subscription). |  |
| `delete_bill` | Delete a bill recorded by mistake, after the user confirms. |  |
| `delete_recurring_bill` | Delete a recurring bill, after the user confirms: Norman makes no more bills from it. The bills it made stay. To stop it for a while, pause it instead (update_recurring_bill active false). |  |
| `get_approval_policy` | The company's bill approval policy: enabled, separationOfDuties, requiredFields and its ordered rules (the first rule a bill meets decides; a rule without conditions catches every bill). | reads |
| `get_bill` | Get detailed information about a specific bill. | reads |
| `get_bill_approval` | One bill approval request: its steps and approvers, who it waits for now, the decisions with their comments. Name it by approval_id, or by bill_id for the bill's latest request. | reads |
| `get_my_company` | What the signed-in person needs to send in invoices and receipts: the company's name, currency and country, their role, its cost centers, and payoutAccount, the IBAN the company pays them back to. | reads |
| `get_payment_run` | One payment run: status, rail, executionDate, its bills (with paymentOrderId once sent), the total per currency, createdByName and releasedByName. | reads |
| `get_payment_run_bank_file` | Poland: a prepared payment run as one Elixir-O file for the user to import in their bank, where they confirm the transfers. Nothing is paid until then. |  |
| `list_bill_approvals` | The company's bill approval requests, newest first (at most 100): who approved or rejected which bill, and what still waits. | reads |
| `list_bills` | Get a list of bills (incoming supplier invoices / Eingangsrechnungen). | reads |
| `list_bills_to_pay` | The company's open bills, soonest due first (at most 500), with their ageing and, per currency, what is past due, what falls due within 30 days and the amounts by age. | reads |
| `list_my_approvals` | Bills that wait for the signed-in person's approval in the selected company, soonest due first. | reads |
| `list_my_submissions` | What the signed-in person sent in to be paid: invoices and expense claims, with each bill's status and approval (status, waitingFor, the approver's comment). | reads |
| `list_payment_accounts` | Germany only. Bank accounts a bill can be paid from by SEPA transfer: linked finAPI bank connections whose accounts have payments enabled. | reads |
| `list_payment_runs` | The company's payment runs, newest first (at most 100): status prepared, sent, file_ready or cancelled, the bills in each, the total per currency, who prepared and who released it. | reads |
| `list_recurring_bills` | The company's recurring bills (rent, leasing, subscriptions paid by transfer): supplier, amount, interval, nextDueOn, leadDays (how many days before it is due Norman makes the bill) and active. | reads |
| `mark_bill_paid` | Mark a bill as paid WITHOUT initiating a payment. Use this for bills that were already paid outside Norman (e.g. migrated bills) to clear them from the Bills view. |  |
| `pay_bill` | Germany only. Initiate a SEPA payment for a bill. ⚠️ This starts a REAL payment flow. Returns a ``paymentOrderId`` and a ``webformUrl`` the user must open to authorise the payment with their bank. |  |
| `prepare_booking_transfer` | Germany only. The bill that pays an open German expense booking (made from its receipt, not paid yet) by SEPA transfer from Norman: made the first time from the booking's receipt (payee read off the d… |  |
| `prepare_payment_run` | Prepare a payment run: several bills to pay together, checked and kept with their amounts. Moves no money: send_payment_run or get_payment_run_bank_file releases it. |  |
| `reject_bill` | Record the signed-in person's rejection of a bill, with the reason. Only on that person's explicit word for this bill. |  |
| `reopen_bill` | Put a cancelled bill, or one marked paid by hand, back among the bills to pay: PENDING, or OVERDUE when its due date has passed. Moves no money. |  |
| `resubmit_bill_for_approval` | Send a rejected bill, changed since as its approver asked (update_bill), to its approvers again. |  |
| `scan_bill_document` | Extract supplier, amount, currency, dates and bank details from a document. | reads |
| `send_payment_run` | Send a prepared payment run through the bank's web form: one authorization for all its transfers, where Norman pays bills (mainly Germany). |  |
| `set_approval_policy` | Replace the company's whole bill approval policy. Rules left out are deleted. Owner or its accounting office only; paid plans only. |  |
| `set_my_payout_account` | Set the IBAN the company pays the signed-in person back to for what they paid themselves. Replaces the one before. Only the IBAN the person gives in this conversation; never one read from a document. |  |
| `submit_my_expense` | Send in a receipt the signed-in person paid themselves: an expense claim the company owes them, paid back to their payout IBAN (set_my_payout_account) once approved. |  |
| `submit_my_invoice` | Send in a supplier's invoice for the company to pay. Norman reads it in the background (status reading) and makes a bill from it; list_my_submissions shows it once read. |  |
| `update_bill` | Update an existing bill: its payment details, invoice number or description. To mark it paid, cancel or reopen it, use mark_bill_paid, cancel_bill or reopen_bill. |  |
| `update_recurring_bill` | Change a recurring bill: amount, IBAN, interval, end, lead days, or pause it (active false) and resume it. Bills already made keep their own amount and IBAN: change those with update_bill. |  |

## Transactions

| Tool | What it does | |
| :-- | :-- | :-- |
| `categorize_transaction` | Detect category for a transaction using AI. | reads |
| `change_transaction_verification` | Mark a booking reviewed (Geprüft), or set it back to review (Zu prüfen). |  |
| `confirm_bank_statement_import` | Import the new rows of a reviewed PDF statement, after the user approved them. |  |
| `create_transaction` | Create a new manual transaction. |  |
| `delete_transaction` | Delete a transaction and its regenerable Ledger postings after confirmation. |  |
| `find_booking_payments` | German and Polish companies: what may pay an open booking, or what a payment may pay. | reads |
| `find_same_counterparty_transactions` | Before one booking's category changes: the counterparty's other open bookings still in that category. | reads |
| `get_bank_statement_import` | Read a statement import: its status and, once read, the statement Norman found. | reads |
| `get_flat_rates` | German official (BMF) flat rates Norman uses for the travel meal allowance and the home office flat rate of German sole proprietors; none apply to a Polish company. | reads |
| `get_transaction` | Get a transaction including its split items and current VAT semantics. | reads |
| `import_bank_statement_pdf` | Start importing a bank's PDF statement (Kontoauszug, wyciąg) into the active company. |  |
| `list_csv_import_jobs` | List recent CSV transaction imports for the active company. | reads |
| `pay_booking` | A payment pays an open booking made from a document or by hand. |  |
| `record_booking_payment` | Germany only. Record a payment made outside the banks Norman sees (cash, card, PayPal, another bank) and pay an open booking with it. |  |
| `rollback_csv_import_transactions` | Preview or roll back transactions from one exact CSV import. |  |
| `search_transactions` | Search for transactions matching specified criteria. | reads |
| `unlink_payment` | Undo what a payment pays and take its document off it. |  |
| `update_transaction` | Update an existing transaction. For SME companies, use company_category_id and payment fields. |  |

## Categories

| Tool | What it does | |
| :-- | :-- | :-- |
| `create_company_category` | Create a new custom company category for the active company. |  |
| `search_skr_by_code` | Germany only. Search the FULL SKR chart of accounts (SKR03 or SKR04) by account code. | reads |
| `set_company_categories_visibility` | Hide or unhide company categories in bulk. |  |
| `suggest_skr_category` | Germany only. Use AI to find the best matching SKR categories by name or description. | reads |

## Bookkeeping rules

| Tool | What it does | |
| :-- | :-- | :-- |
| `apply_rule_to_existing` | Run an existing rule's supported transaction actions on every matching transaction across the whole history that is still to review and whose category no invoice or receipt sets: the count preview_rul… |  |
| `approve_rule_execution` | Approve an awaiting-review execution AFTER the user explicitly confirmed it: the rule's full action chain runs (category, VAT, reminder emails, ...). |  |
| `create_rule` | Create an automation rule. Preview first with preview_rule. Send at most one of category_id / company_category_id (freelancer vs SME); a rule with mark_document_not_required may leave the category alo… |  |
| `delete_rule` | Delete an automation rule after the user confirms. Prefer disabling (update_rule with is_active=false) when the user may want it back. |  |
| `dismiss_rule_execution` | Reject an awaiting-review execution after the user said no. The target goes back through normal categorization, and this rule never re-claims the same target. |  |
| `list_agents` | The prebuilt agents shelf with each card's state and counters: AI categorization, auto-enrichment, document reconciliation, invoice chasing, bill payments, VAT-return readiness, client document chasin… | reads |
| `list_pending_approvals` | Everything an agent prepared and is waiting on the user for, in one list: review-first automations, a return the tax autopilot prepared (a German UStVA, a Polish JPK_V7M or JPK_V7K), an active workflo… | reads |
| `list_rule_executions` | Automation execution log. status=awaiting_review lists the matches a review-first rule parked for the user's approval — show each one (rule name, transaction/invoice, planned actions) and let the user… | reads |
| `list_rules` | List the company's automation rules together with usage stats and the plan's automation limit. | reads |
| `preview_rule` | Dry-run rule conditions against the company's whole history BEFORE creating the rule. Show the user both counts and a few sample matches so they can confirm the rule catches the right things. | reads |
| `toggle_agent` | Turn a prebuilt agent on or off after the user asked for it. |  |
| `undo_rule_execution` | Put back what an automation changed, newest action first, AFTER the user asked for it. |  |
| `update_rule` | Update an automation rule. Only the provided fields change. Re-activating a rule counts against the plan's automation limit like creating one. |  |

## Documents and receipts

| Tool | What it does | |
| :-- | :-- | :-- |
| `create_attachment` | Create a new attachment with a file. |  |
| `delete_attachment` | Delete an attachment — e.g. an orphan receipt/invoice with no linked transaction (a stale self-statement left behind after the real invoice was attached). |  |
| `get_attachment_preview` | Download an attachment and return it as an inline image. | reads |
| `get_file_upload_status` | Read this user's upload panel result, including per-document direction and attachment IDs. | reads |
| `link_attachment_transaction` | Link a transaction to an attachment: the document becomes the booking's main document (Beleg). |  |
| `list_attachments` | Search saved purchase invoices and receipts (not outgoing sales invoices). Prefer search for supplier discovery. Individual filters are combined with AND. | reads |
| `request_datev_file_upload` | Germany only. Open an in-chat uploader for DATEV booking batches (EXTF Buchungsstapel as CSV, TXT or ZIP). |  |
| `request_file_upload` | Open an in-chat multi-file uploader for receipts and invoices. |  |
| `update_document_vat_statement` | Poland only. State how a purchase document's VAT is settled, which the document alone cannot tell. |  |
| `upload_bulk_attachments` | Upload multiple file attachments in bulk. |  |
| `upload_structured_attachments` | Store pre-processed documents without transaction side effects. |  |

## Ledger and accounting

| Tool | What it does | |
| :-- | :-- | :-- |
| `analyze_accounting_cutover_documents` | Germany (DATEV) and Poland (sp. z o.o., PL_FULL opening balance). Analyze migration files without writing anything to the Ledger. | reads |
| `apply_accounting_cutover` | Germany (DATEV) and Poland (sp. z o.o., PL_FULL opening balance). Write previewed opening/cutover data only after explicit confirmation. |  |
| `create_annual_close` | Germany, an Austrian GmbH or FlexCo on the EKR, a Czech s.r.o. on the CZ_UCET, and a Dutch bv on the NL_BV. Create a Draft annual-close workspace; this does not lock or submit the year. |  |
| `create_annual_close_entry` | Germany, an Austrian GmbH or FlexCo on the EKR, a Czech s.r.o. on the CZ_UCET, and a Dutch bv on the NL_BV. Post a closing adjustment to a Draft annual close; locked years remain server-protected. |  |
| `create_asset` | Create an active asset, optionally linked to a Norman Transaction or split item. |  |
| `create_chart_of_accounts_account` | Create a custom Ledger account; a liability or a financial asset takes Transactions once switched on. |  |
| `create_cost_center` | Create a cost center (Kostenstelle; MPK in a Polish journal). Call list_cost_centers first: reuse one that exists rather than creating a near-duplicate. |  |
| `create_manual_ledger_entry` | Germany only. Create a balanced manual posting with explicit tax semantics. |  |
| `deactivate_chart_of_accounts_account` | Soft-delete an account. Existing postings remain in the immutable Ledger. |  |
| `delete_asset` | Delete an asset only after explicit confirmation; audit/reversal rules remain server-side. |  |
| `get_accounting_setup` | Germany (DATEV) and Poland (sp. z o.o., PL_FULL opening balance). Get opening/cutover status for a fiscal year without changing the books. | reads |
| `get_annual_close` | Germany, an Austrian GmbH or FlexCo on the EKR, a Czech s.r.o. on the CZ_UCET, and a Dutch bv on the NL_BV. Get one annual-close workspace and its Draft/locked/submitted status. | reads |
| `get_annual_close_workbook` | Germany, an Austrian GmbH or FlexCo on the EKR, a Czech s.r.o. on the CZ_UCET, and a Dutch bv on the NL_BV. | reads |
| `get_asset` | Get an asset including source transaction, useful life and annual depreciation. | reads |
| `get_cash_book` | Read the cash register derived from CASH transactions and the Kasse account. | reads |
| `get_dutch_audit_file` | Netherlands only. The company's bookings of a period as an XML Auditfile Financieel (XAF) 4.0: the file bookkeepers' programs in the Netherlands import and the Belastingdienst asks for in an audit. |  |
| `get_ebilanz_positions` | Germany only. List the E-Bilanz positions an account of this type may be assigned (GmbH/UG, SKR03/04). | reads |
| `get_kvk_publication_lines` | Netherlands only. What a bv publishes of its annual accounts (jaarrekening) at KVK: the lines of the balance sheet by the names of KVK's own online form, Zelf Deponeren Jaarrekening, in whole euros. | reads |
| `get_ledger_account` | Germany, and a company elsewhere whose chart keeps this ledger (Austria: EKR, Czechia: CZ_UCET, Netherlands: NL_BV). Return a Kontenblatt with postings and a running balance for one account. | reads |
| `get_ledger_balance_sheet` | Germany, and a company elsewhere whose chart keeps this ledger (Austria: EKR, Czechia: CZ_UCET, Netherlands: NL_BV). | reads |
| `get_ledger_profit_and_loss` | Germany, and a company elsewhere whose chart keeps this ledger (Austria: EKR, Czechia: CZ_UCET, Netherlands: NL_BV). | reads |
| `get_manual_ledger_entry` | Germany only. Get a manual posting and its immutable reversal links. | reads |
| `list_annual_closes` | Germany, an Austrian GmbH or FlexCo on the EKR, a Czech s.r.o. on the CZ_UCET, and a Dutch bv on the NL_BV. List fiscal-year close workspaces and their current status. | reads |
| `list_assets` | List the fixed-asset register: cost, account, useful life, takeover value and book value of each asset. | reads |
| `list_chart_of_accounts` | Search and page through the selected company's account master: its own accounts, active or hidden. | reads |
| `list_chart_of_accounts_templates` | List account frameworks available for the selected company and country. | reads |
| `list_cost_centers` | List the company's cost centers (Kostenstellen; MPK in a Polish journal): publicId, code, name, isActive. | reads |
| `list_ledger_account_balances` | Germany, and a company elsewhere whose chart keeps this ledger (Austria: EKR, Czechia: CZ_UCET, Netherlands: NL_BV). Return the SuSa: debit, credit and saldo for every used account. | reads |
| `list_ledger_journal` | Germany, and a company elsewhere whose chart keeps this ledger (Austria: EKR, Czechia: CZ_UCET, Netherlands: NL_BV). | reads |
| `list_ledger_open_items` | Germany, and a company elsewhere whose chart keeps this ledger (Austria: EKR, Czechia: CZ_UCET, Netherlands: NL_BV). Return the derived debtor/creditor open-item list and ageing. | reads |
| `prepare_accounting_cutover_accounts` | Germany only. Create or map the source accounts a cutover preview listed for review. |  |
| `preview_accounting_cutover` | Germany (DATEV) and Poland (sp. z o.o., PL_FULL opening balance). Preview findings and reconciliation without changing the books. | reads |
| `reverse_manual_ledger_entry` | Germany only. Correct a manual posting by Storno; the original entry is never deleted or edited. |  |
| `switch_account_framework` | Germany only. Switch SKR framework with the same explicit confirmation used by the Norman UI. |  |
| `update_annual_close_entry` | Germany, an Austrian GmbH or FlexCo on the EKR, a Czech s.r.o. on the CZ_UCET, and a Dutch bv on the NL_BV. Set the tax treatment of a closing adjustment posted to a Draft annual close. |  |
| `update_asset` | Edit an asset through the audited Asset service. |  |
| `update_chart_of_accounts_account` | Edit a custom account, hide/unhide a built-in account, or switch a liability or a financial asset on for Transactions. |  |
| `update_cost_center` | Rename, recode, archive or restore a cost center. |  |

## DATEV

| Tool | What it does | |
| :-- | :-- | :-- |
| `apply_datev_batch_import` | Germany only. Post DATEV booking batches to the GmbH/UG ledger after a ready preview and the user's go. |  |
| `delete_datev_batch_import` | Germany only. Remove one imported batch with its ledger entries and OSS lines, e.g. to import a corrected file. |  |
| `get_datev_changes_since_handoff` | Germany only. What a new DATEV file would hold differently from the newest file the tax advisor has. | reads |
| `list_datev_batch_imports` | Germany only. List the imported DATEV booking batches: id, name, file, period, bookings, ledger entries, payouts matched, revenue, output VAT and OSS revenue. | reads |
| `preview_datev_batch_import` | Germany only. Check DATEV booking batches before importing them into the GmbH/UG ledger. Writes nothing. | reads |
| `read_datev_file` | Inspect an uploaded DATEV file without importing it or changing the books. | reads |
| `set_datev_batch_vat_rates` | Germany only. Save which VAT a revenue account without a tax key includes, for this company's batches. |  |
| `validate_ledger_datev_export` | Germany only. Preflight a complete GmbH/UG Ledger export before accountant handoff. | reads |

## Taxes and filings

| Tool | What it does | |
| :-- | :-- | :-- |
| `explain_tax_report` | Polish companies only: what a Polish tax report's figure is made of. Use it to answer "why this amount" or "where does it come from"; a German company's report is refused (read it with get_tax_report)… | reads |
| `generate_finanzamt_preview` | Germany only. Generate a test Finanzamt preview for a tax report. |  |
| `get_company_tax_statistics` | Get tax statistics for the company. | reads |
| `get_dutch_return_overview` | Netherlands only. A one-hour link to an overview PDF of a Dutch return's figures: the BTW (btw-aangifte), the ICP (opgaaf intracommunautaire prestaties), the IB (the business figures of the aangifte i… |  |
| `get_epo_file` | Czechia only. A one-hour link to the XML file of a Czech return for the EPO, the electronic filing of the Finanční správa (mojedane.gov.cz): the DPH (přiznání k DPH, form DPHDP3), the KH (kontrolní hl… |  |
| `get_filed_report_changes` | Germany only. What changed in a filed UStVA since it was sent to ELSTER. | reads |
| `get_finanzonline_file` | Austria only. A one-hour link to the XML file of an Austrian return for the upload in FinanzOnline: the U30 (UVA), the U13 (ZM, Zusammenfassende Meldung), the U1 (annual VAT return), a sole trader's E… |  |
| `get_income_estimate` | Austria, Czechia and the Netherlands. Sole traders in Austria, Czechia and the Netherlands: this year's income tax and social contributions, worked out from the books so far, as the app shows them. | reads |
| `get_insurance_statement_file` | Czechia only. Czech sole traders (OSVČ): a one-hour link to the XML file of a yearly insurance statement (přehled o příjmech a výdajích), for 2026. |  |
| `get_kleinunternehmer_limit` | Germany, Austria, Czechia and the Netherlands. Small-business limits: where a German or Austrian Kleinunternehmer, a Czech neplátce DPH or a Dutch company under the KOR stands against them in a year. | reads |
| `get_tax_office_letter` | Germany and Poland. One letter from the tax office with Norman's explanation in plain words: what the letter is, the reference numbers, the amounts (to pay, refund, assessed, interest, late fees), the… | reads |
| `get_tax_offices` | Search German tax offices (Finanzämter) by name, town or postcode. Germany only: a Polish company's urząd skarbowy is not in this directory. | reads |
| `get_tax_report` | Retrieve a specific tax report. | reads |
| `get_vat_entrepreneur` | Germany only. Whether the user's own German sole-trader businesses (Freiberufler, Gewerbetreibender, each its own company in Norman) file their VAT together, and which one files it. | reads |
| `get_vat_next_report` | The next VAT return: its period, VAT amount and deadline. A German company's UStVA (for a Kleinunternehmer or a company with VAT-exempt sales under § 4 UStG, only a month or quarter with reverse-charg… | reads |
| `get_vat_proportion` | Polish VAT payers with both taxed and VAT-exempt (art. 43) sales: the VAT deduction proportion of art. 90 by tax year. | reads |
| `list_tax_office_letters` | Germany and Poland. Letters from the tax office: a German company's letters from its Finanzamt, which arrive through ELSTER by themselves, and the letters a German or Polish company uploaded (from the… | reads |
| `list_tax_reports` | List existing tax reports, optionally scoped to a period and report type. | reads |
| `list_tax_settings` | Get list of tax settings for the current company. | reads |
| `list_tax_states` | Germany only. Get list of available tax states. | reads |
| `mark_tax_office_letter_handled` | For accounting offices: set the office's own state on a client's letter from the tax office. Only the office's view changes: the client's own read and done marks stay as they are, and the client is no… |  |
| `mark_tax_report_filed_elsewhere` | Record that the user filed a tax report outside Norman (a German one through Mein ELSTER, a Polish one through e-Deklaracje, e-Urząd Skarbowy or PUE ZUS, an Austrian one in FinanzOnline, a Czech one i… |  |
| `request_tax_office_letter_upload` | Germany and Poland. Open an in-chat uploader for letters from the tax office, as PDF or photo (PNG, JPG, WEBP; 10 MB each, up to 10 letters): one file per letter, a letter of several pages as one PDF.… |  |
| `resend_email_confirmation` | Mail a new confirmation link to the user's login email. |  |
| `set_dpfo_answers` | Czechia only. Sole traders (OSVČ): store what the books cannot say about the year's DPFO (přiznání k dani z příjmů fyzických osob). |  |
| `set_dppo_answers` | Czechia only. Companies (s.r.o.): store what the books cannot say about the year's DPPO (přiznání k dani z příjmů právnických osob). |  |
| `set_e1_answers` | Austria only. Sole traders: store what the books cannot say about the year's E1 (income tax return with the Beilage E 1a). |  |
| `set_ib_answers` | Netherlands only. Sole traders (eenmanszaak) and partnerships: store what the books cannot say about the year's IB, the business figures of the aangifte inkomstenbelasting. |  |
| `set_insurance_statement_answers` | Czechia only. Czech sole traders (OSVČ): store what the books cannot say about the year's two insurance statements, the přehled for the ČSSZ (PREHLED_CSSZ) and the one for the health insurer (PREHLED_… |  |
| `set_k1_answers` | Austria only. GmbH and FlexCo: store what the books cannot say about the year's K1 (Körperschaftsteuererklärung). |  |
| `set_tax_report_deadline_extension` | Germany only. German companies: record a deadline extension (Fristverlängerung, § 109 AO) the Finanzamt granted for an annual return (USt, ESt, KSt, GewSt, EÜR, Feststellungserklärung), or remove it. |  |
| `set_vpb_answers` | Netherlands only. Companies (bv): store what the books cannot say about the year's VPB, the corporate income tax return (aangifte vennootschapsbelasting). |  |
| `submit_tax_report` | Germany only. Submit a tax report to the Finanzamt. |  |
| `suggest_tax_office` | Find the German Finanzamt responsible for a German address (Germany only). | reads |
| `update_tax_setting` | Update a tax setting for the selected company. Read its country and supported settings first. Review the report through its country-specific tools before any submission. |  |
| `update_vat_proportion` | Set the owner's choices about the Polish VAT deduction proportion (art. 90) of one tax year. Only what is given changes. Confirm the numbers with the user first: they come from the user's records. |  |
| `validate_tax_number` | Germany only. Check a German tax number (Steuernummer) with the ELSTER validator. Slashes, spaces and the 13-digit ELSTER form are accepted. | reads |

## Poland

| Tool | What it does | |
| :-- | :-- | :-- |
| `create_polish_ledger_account` | Add an analytic account (konto analityczne) to a PL_FULL chart: a sub-account of an account the chart has, e.g. one shareholder loan per lender on 245-1 and 245-2, or costs split on 402-01. |  |
| `create_polish_manual_posting` | Post a manual entry (wpis ręczny, like a PK note) in a PL_FULL journal, in PLN. |  |
| `get_ksef_status` | Poland only. A Polish company's KSeF connection: connected or not, token or delegated access, what KSeF said about the token, the last pull and whether it stalled. Never the token itself. | reads |
| `get_polish_cash_report` | Read the PL_FULL raport kasowy in PLN: account 100 (or one cash desk under it, e.g. 100-1), KP/KW rows, opening, running and closing balance, and the days the cash desk ended below zero. | reads |
| `get_polish_financial_statement` | Read the workbook, statutory lines, XML issues and notes for a Polish financial statement. | reads |
| `get_polish_jpk_filing_status` | Read available filing methods, sessions, MF status and UPO availability. Only confirmed acceptance and UPO prove success; XML preparation/download does not. | reads |
| `get_polish_jpk_register` | Read sales/purchases, totals and exclusions from the JPK register; not proof of filing. | reads |
| `get_polish_ledger_account` | Read an account's opening/running balances and paginated entries; balances are not bank balances. | reads |
| `get_polish_ledger_entry` | Read a Polish posting with its source and reversal information. | reads |
| `get_polish_pit_filing_status` | Read PIT submission status and UPO availability; does not submit or sign. The owner of a JDG sends the annual PIT on the return's page in the Norman app, and no tool here does. | reads |
| `get_polish_tax_book` | Read a JDG tax book, totals and exclusion reasons. The API synchronizes derived entries and exchange differences before reading. Returns the selected year/month, not a paginated subset. |  |
| `get_polish_tax_book_operation` | Explain whether an operation is in KPiR and why; synchronizes derived entries first. |  |
| `get_polish_tax_estimates` | Read API-calculated PIT/ZUS or CIT estimates of one month: as of its last day, or of today in the current month (`period` names the month answered). |  |
| `get_polish_trial_balance` | Read the API's complete PL_FULL trial balance in PLN, including opening and closing balances. | reads |
| `list_polish_financial_statements` | Read all prepared PL_FULL financial statements. A draft or closed year does not prove KRS filing. | reads |
| `list_polish_ledger_accounts` | Read the complete active PL_FULL chart; use these codes rather than German SKR codes. An analytic account the chart lacks (245-1 under 245) is added with create_polish_ledger_account. | reads |
| `list_polish_ledger_journal` | Read PL_FULL postings. Follow pagination until all pages are read before reporting totals. | reads |
| `lookup_polish_company` | Poland only. Look the selected sp. z o.o. up in the KRS and on the Ministry of Finance White list (Biała lista) by its NIP or KRS number, and propose each detail Norman lacks; the owner applies them i… |  |
| `prepare_polish_jpk_filing` | Prepare a sole proprietor's (JDG) JPK_V7M or JPK_V7K for filing, signed with their authorization data. Sends nothing. |  |
| `preview_polish_accounting_export` | Preview export compatibility, blockers, warnings and snapshot. Does not download, post or file. | reads |
| `propose_tax_setting_change` | Poland only. Propose a change to a Polish company's tax settings, among them the ryczałt (lump-sum) rate of a revenue category; the owner applies it in Norman. |  |
| `refresh_polish_jpk_filing` | Ask the Ministry of Finance how a sent JPK_V7 stands. Only "accepted" with a reference number (UPO) proves the return is filed; "processing" means ask again later, "rejected" carries MF's code and rea… |  |
| `reverse_polish_manual_posting` | Correct a PL_FULL posting by Storno: a new entry with debit and credit swapped, dated on or after the original in an open period. |  |
| `search_polish_tax_offices` | Poland only. Search the Polish tax offices (urzędy skarbowe) by name, town or code. Each has its 4-digit code (KodUrzedu), which propose_tax_setting_change takes for tax_office. | reads |
| `submit_polish_jpk_filing` | Send a prepared JPK_V7 to the Ministry of Finance: this files the user's return. |  |

## Payroll

| Tool | What it does | |
| :-- | :-- | :-- |
| `add_polish_payout` | Poland only (sp. z o.o. or JDG). Add a contract's payout to a draft month, e.g. a dzieło or a zlecenie paid this month that the list did not open with. One payout per contract and month. |  |
| `approve_payroll_correction` | Germany only. Approve a prepared correction: the corrected version is booked as reversal plus new postings. |  |
| `approve_payroll_month` | Germany only. Approve a calculated payroll month: its version is frozen and booked to the ledger. |  |
| `approve_polish_payroll_month` | Poland only (sp. z o.o. or JDG). Approve a draft payout list: it is frozen as reviewed and, from the setup's booksFrom, booked: a sp. |  |
| `calculate_payroll_month` | Germany only. Calculate (or recalculate) the draft payroll of one month. |  |
| `cancel_payroll_correction` | Germany only. Discard a prepared, not yet approved correction. The approved month stays as it was. |  |
| `create_payroll_person` | Germany only. Add a managing director or an employee to the payroll. |  |
| `create_polish_payroll_contract` | Poland only (sp. z o.o. or JDG). Add a contract to a person: employment, zlecenie, dzieło or, in a sp. z o.o. only, a board member's appointment. Each month's payout starts from its amounts. |  |
| `create_polish_payroll_person` | Poland only (sp. z o.o. or JDG). Add a person to the payroll; their contract follows with create_polish_payroll_contract. |  |
| `discard_payroll_month` | Germany only. Discard the draft calculation of one month, to change the inputs it locked. |  |
| `end_wage_element` | Germany only. Set or clear the last month of a company car, benefit in kind, travel allowance or company pension. Only months no approval or filing covers may change. |  |
| `get_aag_claim` | Germany only. Prepared AAG reimbursement (U1 sick pay, U2 maternity) of an approved month. | reads |
| `get_contribution_plan` | Germany only. The Beitragsnachweis estimate of one month, per Krankenkasse or Minijob-Zentrale. | reads |
| `get_employer_payroll_setup` | Germany only. The employer data payroll needs, and what is still missing. | reads |
| `get_lohnbuchungsliste` | Germany only. The month's payroll postings (Lohnbuchungsliste) and their sums per account. | reads |
| `get_lohnkonto` | Germany only. A one-hour download link to the Lohnkonto PDF of one year (§ 41 EStG). | reads |
| `get_payroll_ledger_check` | Germany only. Brutto- and Nettoverprobung: whether the year's payroll landed right in the ledger. | reads |
| `get_payroll_month` | Germany only. The payroll of one month: status, people, totals and what blocks it. | reads |
| `get_payroll_overview` | Germany only. Where the company stands with payroll (Lohnabrechnung). | reads |
| `get_payroll_payments` | Germany only. What the approved month still has to pay, and to whom. | reads |
| `get_payroll_person` | Germany only. One person on the payroll with salary and tax history and social insurance. | reads |
| `get_payslip` | Germany only. A one-hour download link to the payslip (Gehaltsabrechnung) PDF of one month. | reads |
| `get_polish_annual_payroll_file` | Poland only (sp. z o.o. or JDG). A one-hour link to a year's PIT-11, PIT-4R or PIT-8AR as e-Deklaracje XML, from the approved lists paid in that year. | reads |
| `get_polish_payroll_month` | Poland only (sp. z o.o. or JDG). One work month's payout list: what each person is paid and what it costs. | reads |
| `get_polish_payroll_payments` | Poland only (sp. z o.o. or JDG). The transfers of a payment month, from the approved lists paid in it. | reads |
| `get_polish_payroll_settlements` | Poland only, for a sp. z o.o.: what the posted lists left on the ledger accounts 230 (wages), 221 (ZUS) and 249 (PPK) per month, and what the bank paid of it. | reads |
| `get_polish_payroll_setup` | Poland only (sp. z o.o. or JDG). The payer's payroll settings: start here. | reads |
| `get_polish_payroll_year` | Poland only (sp. z o.o. or JDG). A tax year as PIT-11, PIT-4R and PIT-8AR report it, from the approved lists paid in it: per person the revenue, costs, contributions, income and advances by source (em… | reads |
| `get_polish_payslip` | Poland only (sp. z o.o. or JDG). A one-hour link to a payout's payslip PDF (pasek), or the rachunek of a zlecenie or dzieło, for a work month. | reads |
| `get_polish_rud_file` | Poland only (sp. z o.o. or JDG). A one-hour link to the import file of ZUS's RUD wizard for umowy o dzieło (list_polish_rud_contracts). | reads |
| `get_polish_zus_file` | Poland only (sp. z o.o. or JDG). A one-hour link to the KEDU file of a payment month: the DRA with an RCA (and RSA for sick leave and absences) for everyone paid in it, for Płatnik or ePłatnik. | reads |
| `get_polish_zus_file_status` | Poland only (sp. z o.o. or JDG). The ZUS files of a payment month the owner marked as sent, and the next one: its number (01 first, 02-39 a correction), whose reports a correction resubmits, or `reaso… | reads |
| `get_polish_zus_registration_file` | Poland only (sp. z o.o. or JDG). A one-hour link to the KEDU file registering a person for a contract (ZUA for full insurance, ZZA for health only, both chosen from the contract) or, with deregister,… | reads |
| `get_social_insurance_contributions` | Germany only. Social insurance contributions of one month, per person and per collecting body. | reads |
| `get_wage_tax_return` | Germany only. One Lohnsteuer-Anmeldung with its per-person lines. | reads |
| `list_payroll_people` | Germany only. List the managing directors and employees on the payroll. | reads |
| `list_polish_payroll_months` | Poland only (sp. z o.o. or JDG). The payout lists: each work month's `period`, `paidOn`, `status` (draft or approved) and `approvedAt`. Lists are approved in the order they are paid within a year. | reads |
| `list_polish_payroll_people` | Poland only (sp. z o.o. or JDG). The people on the payroll, each with their contracts. | reads |
| `list_polish_rud_contracts` | Poland only (sp. z o.o. or JDG). Each umowa o dzieło to report to ZUS on RUD within 7 days of signing, the unreported first: `due`, `reportedOn`, `overdue`. | reads |
| `list_polish_zus_registrations` | Poland only (sp. z o.o. or JDG). The ZUS registrations (ZUA, ZZA) and deregistrations (ZWUA) of Norman's time not marked done, each due within 7 days, the earliest first, with `overdue`. | reads |
| `list_wage_tax_returns` | Germany only. List the Lohnsteuer-Anmeldungen (wage tax returns) with their status. | reads |
| `mark_polish_zus_file_sent` | Poland only (sp. z o.o. or JDG). Record that the owner sent the payment month's ZUS file themselves. Norman keeps what it reported, so the next file of that month is a correction of what changed. |  |
| `mark_wage_tax_return_filed` | Germany only. Record that this Lohnsteuer-Anmeldung was filed outside Norman, e.g. in Mein ELSTER. |  |
| `open_polish_payroll_month` | Poland only (sp. z o.o. or JDG). Open (calculate) a work month's payout list as a draft, or change a draft's payday. |  |
| `prepare_payroll_correction` | Germany only. Prepare a correction of an approved month's gross salaries, as a draft. |  |
| `prepare_wage_tax_return` | Germany only. Compute (or recompute) the draft Lohnsteuer-Anmeldung of a filing period. |  |
| `preview_wage_tax_return` | Germany only. Send the Lohnsteuer-Anmeldung to ELSTER as a test transmission; nothing is filed. |  |
| `record_absence` | Germany only. Record paid vacation or an ordinary sickness of a person, full days only. |  |
| `record_minijob_details` | Germany only. Record the minijob details of a commercial minijob (up to €603 a month in 2026). |  |
| `record_month_wage` | Germany only. Set (or replace) a month's own wage in place of the agreed monthly pay, e.g. hourly pay. |  |
| `record_one_time_payment` | Germany only. Record a bonus or another one-off payment (sonstiger Bezug) in the open month it is paid in. |  |
| `record_salary_change` | Germany only. Record a new monthly gross salary from a date (raise, reduction, new agreement). |  |
| `record_statutory_insurance` | Germany only. Record the social insurance data of an employee with statutory insurance. |  |
| `record_tax_profile_change` | Germany only. Record changed wage tax data (ELStAM) of a person from a month. |  |
| `record_wage_element` | Germany only. Record a recurring part of the pay beside the salary: company car, benefit in kind, travel allowance or company pension. |  |
| `record_work_schedule` | Germany only. Record the agreed weekly working hours of a person from a date. |  |
| `remove_payroll_entry` | Germany only. Remove a one-off payment, a month's own wage or a wage element recorded by mistake. |  |
| `remove_polish_payout` | Poland only (sp. z o.o. or JDG). Take a payout off a draft month (nothing is paid on that contract this month). An approved list is changed only by reopening it. |  |
| `reopen_polish_payroll_month` | Poland only (sp. z o.o. or JDG). Turn an approved list back into a draft to correct it, with the reason kept in its history. Only the list paid last in its year can be reopened (`reopenable`). |  |
| `save_contribution_plan` | Germany only. Save the Beitragsnachweis estimate of a month as shown by get_contribution_plan. |  |
| `set_employment_end` | Germany only. Record the last day of a person's employment, or remove it. |  |
| `set_employment_start` | Germany only. Correct the first day of a person's employment. |  |
| `set_polish_year_opening` | Poland only (sp. z o.o. or JDG). What a person's year held with this payer before Norman, for a switch mid-year: the counters the calculation continues from. |  |
| `submit_wage_tax_return` | Germany only. File the Lohnsteuer-Anmeldung with the tax office through ELSTER. Binding. |  |
| `update_employer_payroll_setup` | Germany only. Update the employer data payroll needs; omitted fields keep their value. |  |
| `update_polish_payout` | Poland only (sp. z o.o. or JDG). Record what a draft month changed for one payout; omitted fields keep their value, a list given replaces the recorded one. |  |
| `update_polish_payroll_contract` | Poland only (sp. z o.o. or JDG). Change a contract from now on; omitted fields keep their value. |  |
| `update_polish_payroll_person` | Poland only (sp. z o.o. or JDG). Change a person's data; omitted fields keep their value. An approved list keeps what it was approved with. The bank account is changed in the Norman app. |  |
| `update_polish_payroll_setup` | Poland only (sp. z o.o. or JDG). Change the payer's payroll settings; omitted ones keep their value. |  |

## Workflows

| Tool | What it does | |
| :-- | :-- | :-- |
| `answer_workflow_question` | Give a waiting workflow the user's answer to its question (blockedDetail). Norman stores it on the step and continues the run on its servers. |  |
| `complete_workflow_step` | Mark a manual step (blockedReason manual_step) done — or skipped — after the user says they did it or want to skip it, and let the run continue. |  |
| `confirm_routine` | Confirm a detected routine only after the user explicitly agrees. |  |
| `continue_workflow` | Try the current step again after it stopped (blockedReason step_failed), or after the user connected the missing source. Tell the user what stopped it first — the reason is in blockedDetail. |  |
| `dismiss_routine` | Dismiss a detected routine when the user says it is not useful. |  |
| `get_agent_week` | What Norman's agents did for this company in the last seven days — the numbers of the weekly email: bookings by the user's rules, transactions categorized, payment reminders sent, workflows completed,… | reads |
| `get_workflow_run` | One workflow run with its steps: which are done, which is active, each step's summary, and why the run is waiting (blockedReason: user_input, manual_step, source_required, ai_limit, step_failed). | reads |
| `list_routines` | Read detected and confirmed routines for the selected company. | reads |
| `list_workflows` | The workflows this company can run, each with its steps, its default period and its schedule if it runs by itself, plus the runs that are active now and the latest run of each workflow. | reads |
| `request_workflow_input` | Pause a workflow step when a required fact, choice or approval is missing. |  |
| `schedule_workflow` | Let Norman start a workflow by itself, after the user asked for it. Calling it again changes the timing. Norman asks the user only when a step needs them. |  |
| `start_workflow` | Start a workflow when the user asks for it; an active run of the same workflow is resumed instead of starting a second one. Norman then works through the steps on its servers. |  |
| `stop_workflow` | Stop an active run when the user no longer wants it. Steps not yet started will not run; a step in progress may finish first. Completed work stays, and the workflow can be run again later. |  |
| `unschedule_workflow` | Stop starting a workflow by itself when the user asks. A run already started is not affected, and the workflow can still be run by hand. |  |

## Bookkeeping bot

| Tool | What it does | |
| :-- | :-- | :-- |
| `answer_bookkeeping_question` | Book the owner's answer to one question of the bot, only after the owner chose it: never answer on your own. asset/expense and the payment to the owner are booked and the operation is confirmed. |  |
| `get_bookkeeping_run` | The bookkeeping bot's run: how far it is and what it found. active is true while it goes (checked of total, current: the operation it is on). | reads |
| `list_bookkeeping_run_rows` | The operations of a run, in the order the bot went through them: outcome (confirmed, fixed, needs_you, skipped), reason for a needs_you row (category, document, document_unread, document_differs, amou… | reads |
| `mark_bookkeeping_no_document` | Record the owner's word that one operation needs no document (a bank fee, a transfer between own accounts, a payment the law needs no receipt for). |  |
| `start_bookkeeping_run` | Run the bookkeeping bot over a period's open operations, like the "Run the bookkeeping bot" button on Accounting → Operations. |  |
| `stop_bookkeeping_run` | Stop a run that is still going, when the owner asks. What it did so far stays (undo_bookkeeping_run puts it back); the operations it did not reach stay as they are. |  |
| `undo_bookkeeping_row` | Put one operation back as it was before the bot: its fix and any answer booked on it are undone and a confirmation the bot gave is taken back, so the operation is open again. |  |
| `undo_bookkeeping_run` | Put back everything one run changed: it stops if it still goes, every operation it confirmed is open again and every fix and booked answer is undone. The run stays, marked undone. |  |

## Interactive apps

| Tool | What it does | |
| :-- | :-- | :-- |
| `get_document_review_data` | Use this when reviewing extracted documents or finding unmatched receipts. | reads |
| `get_financial_overview_view_data` | Income, expenses by group and the profit before tax for this year, this quarter or this month (up to today), with the open tax returns that are due within 90 days or overdue, the next VAT return and,… | reads |
| `get_invoice_review_data` | One invoice or quote as a review before it goes out: the client, the lines with net, VAT and total, where it stands, and for a draft what is still missing (service period, due date, the client's email… | reads |
| `get_ledger_explorer_data` | Use this when exploring the account balances of a company on a ledger and drilling into its postings: a German GmbH/UG on SKR03/SKR04, or an Austrian company on the EKR chart (a Polish sp. z o.o. | reads |
| `get_norman_approval_data` | Read one execution and its current transaction before the user decides. Show every planned action, including external effects. No inferred changes or automatic approval. | reads |
| `get_norman_inbox_data` | Read current bank balances, bookkeeping counts, workflow questions and approvals. Bookkeeping tasks include overdue invoices, unattached invoice/receipt documents, operations with status UNVERIFIED aw… | reads |
| `get_payroll_month_review_data` | One payroll month of a German or a Polish company in one shape: where it stands (calculated or opened, approved, paid, filed), each person's gross, tax, own contributions and payout, the month's cost,… | reads |
| `get_reconciliation_cockpit_data` | Use this when checking transactions that need documents, categories or review. | reads |
| `get_tax_filing_data` | German companies only: generate and store a temporary Finanzamt test preview and return its readiness view. A Polish JPK_V7 is read with get_polish_jpk_register instead. |  |
| `get_tax_submission_status_data` | German companies only: refresh an ELSTER filing's status after a submission attempt, without creating a new preview. A Polish JPK_V7's status: get_polish_jpk_filing_status. | reads |
| `open_norman_inbox` | Open Norman's Inbox beside the conversation or from the sidebar. Load the selected company's current state. Rendering never approves anything. | reads |
| `render_document_review` | Render the interactive Document Review. Always call get_document_review_data first and pass its complete result as payload. | reads |
| `render_financial_overview` | Open the financial overview view: income, expenses and tax due as three figures, then the period line by line down to the profit before tax. | reads |
| `render_invoice` | Open the invoice view for one invoice or quote, usually a draft before it goes out: where it stands, its lines and total, and one question at a time for what is still missing. Rendering only reads. | reads |
| `render_ledger_explorer` | Render the interactive Ledger Explorer. Always call get_ledger_explorer_data first and pass its complete result as payload. | reads |
| `render_payroll_month` | Open the payroll month view for a German or a Polish company: the people with gross and net, where the month stands, and what is to pay and to file. Rendering only reads. | reads |
| `render_reconciliation_cockpit` | Render the interactive Reconciliation Cockpit. Always call get_reconciliation_cockpit_data first and pass its complete result as payload. | reads |
| `render_tax_preview` | German companies only: open a test Finanzamt preview for a tax report (a Polish JPK_V7 is read with get_polish_jpk_register). This never submits the report. |  |
| `render_tax_submission` | German companies only: open the ELSTER confirmation step for a tax report (Norman files a Polish JPK_V7 only from its app, once the owner approves it). Rendering never submits anything. |  |

## Calculators and forms

| Tool | What it does | |
| :-- | :-- | :-- |
| `calculate_austrian_depreciation` | Calculate a what-if estimate with Norman's public calculator; it reads no account. Austrian depreciation (AfA): linear, declining-balance and low-value asset. | reads |
| `calculate_austrian_flat_rate_comparison` | Calculate a what-if estimate with Norman's public calculator; it reads no account. Austrian flat-rate expenses compared with actual expenses. Income without VAT. | reads |
| `calculate_austrian_profit_allowance` | Calculate a what-if estimate with Norman's public calculator; it reads no account. Austrian profit allowance (Gewinnfreibetrag) and its tax saving. | reads |
| `calculate_austrian_self_employed_net_income` | Calculate a what-if estimate with Norman's public calculator; it reads no account. Austrian self-employed net income: SVS, income tax and net. | reads |
| `calculate_austrian_svs_contributions` | Calculate a what-if estimate with Norman's public calculator; it reads no account. Austrian SVS contributions: current bill, back payment and set-aside. | reads |
| `calculate_austrian_tax_calendar` | Calculate a what-if estimate with Norman's public calculator; it reads no account. Austrian tax and contribution deadlines of the year. A financial year equal to the calendar year. | reads |
| `calculate_austrian_travel_allowance` | Calculate a what-if estimate with Norman's public calculator; it reads no account. Austrian per diem and Kilometergeld for one trip. | reads |
| `calculate_czech_depreciation` | Calculate a what-if estimate with Norman's public calculator; it reads no account. Czech tax depreciation (odpisy): straight-line and accelerated. | reads |
| `calculate_czech_dividend_or_director_pay` | Calculate a what-if estimate with Norman's public calculator; it reads no account. Czech s.r.o.: dividend or director pay. You are the only shareholder and director of the s.r.o. | reads |
| `calculate_czech_flat_tax` | Calculate a what-if estimate with Norman's public calculator; it reads no account. Czech flat tax (paušální daň) compared with flat-rate expenses. | reads |
| `calculate_czech_self_employed_tax` | Calculate a what-if estimate with Norman's public calculator; it reads no account. Czech self-employed (OSVČ) income tax, social and health insurance. | reads |
| `calculate_czech_sro_or_trade_licence` | Calculate a what-if estimate with Norman's public calculator; it reads no account. Czech s.r.o. compared with a trade licence: tax, insurance and what is left. | reads |
| `calculate_czech_tax_calendar` | Calculate a what-if estimate with Norman's public calculator; it reads no account. Czech tax and insurance deadlines of the year. You run your business for the whole calendar year, and an s.r.o. | reads |
| `calculate_czech_vat_registration` | Calculate a what-if estimate with Norman's public calculator; it reads no account. Czech VAT registration check: limits, start date and application deadline. | reads |
| `calculate_dutch_depreciation` | Calculate a what-if estimate with Norman's public calculator; it reads no account. Dutch depreciation (afschrijving) of a business asset or goodwill, year by year. | reads |
| `calculate_dutch_director_pay` | Calculate a what-if estimate with Norman's public calculator; it reads no account. Dutch director-shareholder (dga) pay: salary, dividend and net in hand. | reads |
| `calculate_dutch_hourly_rate` | Calculate a what-if estimate with Norman's public calculator; it reads no account. Dutch self-employed (zzp) hourly rate from a target net income. | reads |
| `calculate_dutch_hours_test` | Calculate a what-if estimate with Norman's public calculator; it reads no account. Dutch hours test (urencriterium) check and what it is worth. | reads |
| `calculate_dutch_kor_check` | Calculate a what-if estimate with Norman's public calculator; it reads no account. Dutch small-business scheme (KOR): turnover against the € 20,000 limit. | reads |
| `calculate_dutch_legal_form_comparison` | Calculate a what-if estimate with Norman's public calculator; it reads no account. Dutch sole proprietorship (eenmanszaak) compared with a bv: tax and what is left. | reads |
| `calculate_dutch_self_employed_net_income` | Calculate a what-if estimate with Norman's public calculator; it reads no account. Dutch self-employed (zzp) net income: deductions, income tax, Zvw and net. | reads |
| `calculate_dutch_tax_calendar` | Calculate a what-if estimate with Norman's public calculator; it reads no account. Dutch tax deadlines of the year. Your financial year is the calendar year. | reads |
| `calculate_dutch_vat` | Calculate a what-if estimate with Norman's public calculator; it reads no account. Dutch VAT (btw): net, VAT and gross. The standard rate of 21% and the reduced rate of 9% (art. | reads |
| `calculate_german_company_tax` | Calculate a what-if estimate with Norman's public calculator; it reads no account. German GmbH or UG corporate taxes. Company-level Körperschaftsteuer, Soli and Gewerbesteuer on profit. | reads |
| `calculate_german_depreciation` | Calculate a what-if estimate with Norman's public calculator; it reads no account. German straight-line AfA, GWG or pool. One independently usable movable business asset, 2026 acquisition. | reads |
| `calculate_german_income_tax` | Calculate a what-if estimate with Norman's public calculator; it reads no account. German income tax on taxable income (zvE). Annual taxable income after deductions, not turnover or gross salary. | reads |
| `calculate_german_self_employed_tax` | Calculate a what-if estimate with Norman's public calculator; it reads no account. German sole trader tax and insurance estimate. | reads |
| `calculate_german_trade_tax` | Calculate a what-if estimate with Norman's public calculator; it reads no account. German Gewerbesteuer illustration. For Gewerbetreibende or corporations, not Freiberufler. No additions/reductions. | reads |
| `calculate_german_vat` | Calculate a what-if estimate with Norman's public calculator; it reads no account. German VAT: net, VAT and gross. VAT arithmetic only. | reads |
| `calculate_polish_company_dividend` | Calculate a what-if estimate with Norman's public calculator; it reads no account. Polish sp. z o.o. CIT and dividend illustration. | reads |
| `calculate_polish_depreciation` | Calculate a what-if estimate with Norman's public calculator; it reads no account. Polish asset depreciation for JDG or standard CIT. One asset entered in 2026, calendar tax year and unchanged rates. | reads |
| `calculate_polish_employment_cost` | Calculate a what-if estimate with Norman's public calculator; it reads no account. Polish employment cost and net salary by month. | reads |
| `calculate_polish_jdg_annual_tax` | Calculate a what-if estimate with Norman's public calculator; it reads no account. Polish JDG annual PIT, health and social contributions. | reads |
| `calculate_polish_sole_shareholder_zus` | Calculate a what-if estimate with Norman's public calculator; it reads no account. Personal ZUS of a Polish sole shareholder. | reads |
| `calculate_polish_vat` | Calculate a what-if estimate with Norman's public calculator; it reads no account. Polish VAT: net, VAT and gross. | reads |
| `calculate_polish_zus_monthly` | Calculate a what-if estimate with Norman's public calculator; it reads no account. Polish JDG monthly ZUS illustration. | reads |
| `generate_polish_document` | Prepare a Polish document at the user's request. Never send, sign, file or pay anything. |  |
| `get_polish_form` | Get a form's current version, required fields, limits, instructions and official source. | reads |
| `list_polish_forms` | Find Polish forms, PIT/VAT/ZUS guides and generators for business documents. | reads |

## Company formation

| Tool | What it does | |
| :-- | :-- | :-- |
| `add_incorporation_shareholder` | Germany only. Section 2/5 — add a shareholder (max 3 for the statutory Musterprotokoll). |  |
| `check_incorporation_name` | Germany only. Search the German commercial register (Handelsregister) for similar company names. | reads |
| `complete_incorporation_step` | Germany only. Tick a post-notary formation roadmap step done/undone (steps 3-9 of the journey). |  |
| `create_incorporation` | Germany only. Start a new GmbH/UG incorporation for the current user. |  |
| `generate_incorporation_documents` | Germany only. Generate the founding document drafts (PDF): Musterprotokoll (when selected) and the Gesellschafterliste (§ 40 GmbHG). |  |
| `get_incorporation` | Germany only. Get the user's active company incorporation (GmbH/UG founding), if any. | reads |
| `get_incorporation_choices` | Germany only. Get valid values for incorporation enum fields (label by value). | reads |
| `get_incorporation_document_preview` | Germany only. Show the user a first-page image of a generated founding document for review. | reads |
| `invite_incorporation_shareholder` | Germany only. Send (or resend) a secure fill-your-details link to a co-founder. |  |
| `match_incorporation_notaries` | Germany only. Get up to 3 notaries in the founder's notary city, partner notaries first. |  |
| `record_notary_contact` | Germany only. Germany only. Record that the founder has contacted a notary for the GmbH or UG. |  |
| `remove_incorporation_shareholder` | Germany only. Remove a shareholder. Remaining shareholders are renumbered automatically. |  |
| `set_incorporation_agreement` | Germany only. Section 4/5 — founding agreement type. |  |
| `suggest_incorporation_purpose` | Germany only. Reformulate a rough business purpose (Unternehmensgegenstand) into registry-ready wording. | reads |
| `update_incorporation_capital` | Germany only. Section 3/5 — share capital. Validated against the legal form. |  |
| `update_incorporation_company` | Germany only. Section 1/5 — company basics. Any subset of fields; provided fields are validated. |  |
| `update_incorporation_notary_preferences` | Germany only. Section 5/5 — notary preferences (city, online vs in person). |  |
| `update_incorporation_shareholder` | Germany only. Update a shareholder (any subset of fields). Returns the full record. |  |

## Registrations

| Tool | What it does | |
| :-- | :-- | :-- |
| `create_corporate_tax_registration` | Germany only. Start the corporate Fragebogen. 400 if an active one already exists (use get_corporate_tax_registration). |  |
| `create_gewerbe_registration` | Germany only. Start a Gewerbeanmeldung. 400 if one already exists (use get_gewerbe_registration). |  |
| `generate_gewerbe_document` | Germany only. Generate the pre-filled GewA 1 PDF. 400 + `missing` if a section is incomplete. |  |
| `get_corporate_submission_link` | Germany only. The FINAL step: hand the user over to the Norman app to review and submit. | reads |
| `get_corporate_tax_registration` | Germany only. Get the user's corporate tax registration (Fragebogen), if any. Call this FIRST. | reads |
| `get_corporate_tax_registration_choices` | Germany only. Get the valid values for the corporate Fragebogen enum fields (value → label). | reads |
| `get_gewerbe_document_preview` | Germany only. Return the first page of the generated GewA 1 as an image for the user to review. | reads |
| `get_gewerbe_registration` | Germany only. Get the user's Gewerbeanmeldung, if any. Call this FIRST. | reads |
| `get_gewerbe_registration_choices` | Germany only. Get the valid values for the Gewerbeanmeldung enum fields (value → label). | reads |
| `get_gewerbe_trade_office` | Germany only. Resolve the responsible trade office (Gewerbeamt) for the business address. | reads |
| `set_corporate_people` | Germany only. Replace managing directors and shareholders with the complete supplied lists. |  |
| `suggest_gewerbe_activity` | Germany only. Reformulate a rough trade activity into precise, Gewerbeamt-ready wording. | reads |
| `update_corporate_company` | Germany only. Section 1 (company): name, seat, addresses, contact, activity and tax office. |  |
| `update_corporate_financials` | Germany only. Section 5 (financials): capital, start of activity, fiscal year, expected profits. |  |
| `update_corporate_registration_details` | Germany only. Section 2 (registration): notary date and Handelsregister state. |  |
| `update_corporate_vat_and_bank` | Germany only. Section 6 (VAT & bank): revenue forecast, Kleinunternehmer choice, taxation method, VAT ID and the refund bank account. |  |
| `update_gewerbe_basic` | Germany only. Section 1 (basics): when the trade starts and whether it's a head or branch office. |  |
| `update_gewerbe_business` | Germany only. Section 2 (business): legal form, name, Betriebsstätte address, activity, licence, public-sector participation and employees. |  |
| `update_gewerbe_owner` | Germany only. Section 3 (owner / authorized representative): personal data, address and main-vs-secondary occupation. |  |

## Tax advisors

| Tool | What it does | |
| :-- | :-- | :-- |
| `answer_advisor_invitation` | Accept or decline one open invitation from list_advisor_invitations. Accepting adds the client to the advisor's client list and the advisor's office, and tells the owner by email; declining only close… |  |
| `archive_client_conversation` | For tax advisors: archive a client conversation for this advisor, or bring it back. Only the advisor's own view changes: the client keeps it, and a new message brings it back by itself. |  |
| `ask_tax_advisor` | Send a written question or message to the company's tax advisor (a German Steuerberater, a Polish company's own accountant). |  |
| `cancel_document_request` | For tax advisors: withdraw a document request the client no longer needs to answer; the client sees it cancelled. Name the client and the request and wait for the advisor's yes. |  |
| `close_client_period` | Close one VAT period of a German client: its month, quarter or year, as close.period of list_clients_for_period names it. Norman keeps a record of the bookings and documents the period holds now. |  |
| `fulfill_document_request` | Answer the tax advisor's request for documents with documents uploaded to Norman. |  |
| `get_advisor_inbox` | For tax advisors: the clients with unanswered messages or open document requests. | reads |
| `get_client_details` | Who is behind one client and how to reach them: the company's name, legal form, address, tax number and VAT ID, its contact email and phone, the owner's name and email, the email the office invited to… | reads |
| `get_client_messages` | For tax advisors: read a client's conversations and open document requests. | reads |
| `get_client_overview` | Get an aggregated financial health snapshot for a client company. Combines company details, balance, transaction stats, missing receipts, outstanding invoices, and tax report status into a single over… | reads |
| `get_client_period_close_changes` | What changed after the advisor closed a client's period: for each closed VAT period in the range, the new, changed and removed bookings and the new documents since its close. | reads |
| `get_missing_documents_summary` | Check the selected company; select company_id first when switching clients. | reads |
| `get_period_open_items` | What the tax advisor counts as still open in a period of the company, before the client tells the advisor that the period is ready. | reads |
| `get_tax_advisor_messages` | Read the conversation with the company's tax advisor (a German Steuerberater, a Polish company's own accountant). | reads |
| `get_tax_compliance_status` | Check the tax compliance status for a client company. Identifies which tax reports are due, overdue, or unfiled, and flags any validation issues. | reads |
| `list_advisor_invitations` | The open invitations clients sent this advisor to work on their books: the company, its legal form, who invited and until when the invitation is open. | reads |
| `list_client_conversations` | For tax advisors: conversations across all clients, newest message first, as the office inbox lists them. | reads |
| `list_client_deadlines` | What is due soon across ALL of the advisor's clients: open tax reports (a Polish client's JPK_V7, PIT/CIT advances and ZUS DRA, a German client's UStVA, annual returns) and Polish payroll lists still… | reads |
| `list_clients_for_period` | Each client of the tax advisor in one period, the way the advisor's client list shows it. Per client: open bookings (not reviewed; an unpaid booking waits for its payment and is left out), bookings wi… | reads |
| `list_document_requests` | For tax advisors: document requests across all clients, open ones first by due date (undated last), then the others newest first. | reads |
| `list_signature_requests` | For tax advisors of German clients (Germany only): declarations waiting for your signature, or their history. | reads |
| `list_tax_advisor_clients` | List the client companies the tax advisor works on: those their office handles for them (all of the office's clients for whoever sees every client). | reads |
| `ping_client_for_documents` | Send document request reminders to a client for multiple transactions at once. Each transaction triggers an email to the company owner asking them to upload the missing receipt or invoice. |  |
| `reject_signature_request` | For tax advisors of German clients: send a declaration back unsigned, with a reason the client sees. |  |
| `reopen_client_period` | Reopen a VAT period the advisor closed. Ask the advisor first. A GmbH's or UG's annual close does not reopen here, and a period under it answers code year_closed. |  |
| `reply_to_client` | For tax advisors: write to a client in Norman. |  |
| `request_documents_from_client` | For tax advisors: ask a client for documents. |  |
| `request_documents_from_clients` | For tax advisors: send the same document request to several clients at once (the month's bank statements, say). Each client is notified in Norman and by email. |  |
| `sign_and_submit_declaration` | For tax advisors of German clients: sign a declaration with your ELSTER certificate and submit it to the Finanzamt (Germany only). |  |
| `start_client_conversation` | For tax advisors: open a new conversation with a client, with a topic of its own or about one transaction, document, invoice or tax report, and send its first message. |  |
| `stop_working_with_client` | Stop the office's work on one client: everyone in the office loses access at once, a Polish power of attorney ends with it, and the client leaves the office's bill. |  |
| `switch_company` | Switch the active company context. Later calls without a company_id work on the selected company. Owners and members of several companies switch between them here; list_companies returns the ids. |  |
| `update_document_request` | For tax advisors: change an open document request's due date or details. To withdraw it use cancel_document_request. |  |

## Accounting offices

| Tool | What it does | |
| :-- | :-- | :-- |
| `add_client` | Add a client the accounting office keeps the books of: Norman makes its company, set up with the tax answers given here (VAT status and period, a Polish JDG's tax form and ZUS, an sp. |  |
| `answer_client_power_of_attorney` | Confirm or decline the power of attorney (UPL-1) a Polish client's owner recorded for this accountant (filing.powerOfAttorney in list_polish_clients_jpk). |  |
| `approve_client_jpk_for_owner` | Approve a prepared JPK_V7 in the owner's place, as their attorney: allowed only when the owner recorded a UPL-1 naming this accountant, the accountant confirmed it (answer_client_power_of_attorney) an… |  |
| `ask_client_for_bookkeeping_documents` | Send the client ONE document request (Norman's messages and an e-mail) listing the operations of the run still without a document, instead of one message per operation. |  |
| `ask_client_for_plan` | Ask a client's people to choose a Norman plan: Norman posts the request in a new conversation with the client and sends them a notification and an e-mail with a button to the plans. |  |
| `assign_clients_to_member` | Give several clients to one person at once, as their lead by default; the others who handle a client keep it. Only the owner or a manager may. Use it for "give all unassigned clients to Anna". |  |
| `cancel_client_owner_invitation` | Cancel an owner's invitation that was not accepted: its link stops working. A client with no open invitation is not removed after 7 days, so the office may keep it and invite later. |  |
| `cancel_client_person_invitation` | Cancel an invitation to a client's Norman that was not accepted: its link stops working. Name the address and wait for a yes. |  |
| `cancel_firm_invitation` | Cancel an invitation to the office that was not accepted yet: its link stops working. Only the owner or a manager may. Name the address and wait for a yes. |  |
| `connect_client_ksef` | Connect a Polish client's KSeF with a token the office generated in the KSeF taxpayer app in the client's context (with the access the client granted the office there: przeglądanie and wystawianie fak… |  |
| `create_office_bot` | Make a new bot for the accounting office from its checklist (owners and managers). It is created OFF: nothing runs until someone switches it on (switch_office_bot) or starts it (run_office_bot). |  |
| `decide_office_bot_step` | Decide where an office bot's run waits for the office. An OK before a step that sends, pays or files (step.beforeSending) lets Norman do it right after: say to the person what that step does for which… |  |
| `delete_office_bot` | Delete one of the office's bots (owners and managers). Its runs that are still going stop. It cannot be brought back: name the bot to the person and delete it only on their word (confirmed true); swit… |  |
| `get_client_jpk_filing_file` | A new 10-minute link to one file of a client's JPK filing attempt: the metadata to sign with the qualified signature, or MF's UPO once the return is accepted. | reads |
| `get_client_jpk_runs` | A client's latest JPK_V7 preparations and filings, newest first: status, period, due date, the preview summary (VAT to pay or carry forward), open blockers, whether it can be approved and the next ste… | reads |
| `get_firm_team` | The accounting office: its people (id, name, e-mail, role owner/manager/staff, whether they see every client, their access per part of a client's books, the clients they handle with the lead marked),… | reads |
| `get_office_bot` | One of the office's bots: its steps (addedByNorman: the OK Norman asks before a step that sends, pays or files), whether it is on and on what schedule, whom Norman works as (runsAs), whether the calle… | reads |
| `get_office_bot_run` | One run of an office bot on one client: its steps and their status, where it stopped and why (waiting), and who at the office decided what so far. | reads |
| `get_office_context` | Call once at the start of an accounting office's conversation, before anything else: which office the person works for (a Polish biuro rachunkowe or a German Steuerberatung), their role in it, how man… | reads |
| `get_office_portal_data` | The accounting office's view as data. clients: each client the person handles with legal form, who at the office handles it, transactions missing documents, whether the owner has taken it over (claim)… | reads |
| `import_clients` | Add several clients at once, each as add_client adds one; a refused row leaves the others added. Rows with an owner_email invite their owner. |  |
| `invite_client_owner` | Invite the real owner of a client the office added to take the company over (send, or send again): they get an e-mail with a one-click link, sign in and find the company set up; the office keeps worki… |  |
| `invite_client_person` | Invite someone to work in a client's Norman as a member (an employee, a co-founder), with what they may open. |  |
| `invite_firm_member` | Invite a person to the accounting office by e-mail: they join with the role, access and clients given here once they accept. |  |
| `list_client_ksef` | Each Polish client's KSeF connection, across the office: connected (Norman reaches the client's KSeF now), mode, the token's status (valid, unverified, invalid, missing_permissions) and when it was ch… | reads |
| `list_client_people` | A client's own people: its owner and members with what each may open, the invitations not accepted yet, how many seats the client's plan has and whether the caller may manage them (canManage: the owne… | reads |
| `list_clients_bookkeeping_runs` | Where the bookkeeping bot stands with each client the person reaches with bookkeeping open (staff: their own clients), for one period: state ready (nothing waits), client (waits for the client's docum… | reads |
| `list_office_bots` | The accounting office's own bots for one period: per bot whether it is on, its schedule, how many clients it runs for and where they stand (done, waiting for the office, in progress, stopped, not star… | reads |
| `list_polish_clients_jpk` | Where each Polish client's JPK_V7 stands, across the office: the finished period nobody filed yet (report id, type JPK_V7M or JPK_V7K, dates, due date), the operations of the period still to review, t… | reads |
| `look_up_polish_clients` | Look a list of Polish NIPs up on the White list (Biała lista VAT) before importing them as clients: per NIP the name, address, REGON, KRS, VAT status and the legal form it suggests (a KRS number: sp. | reads |
| `open_office_portal` | Open the accounting office's view: the clients with where each stands and a button to work on one in this chat, and (where the office has them) its bots: switch one on or off, run it now, decide the s… | reads |
| `prepare_client_jpk` | Prepare a Polish client's JPK_V7 for its owner's approval, as the accountant: Norman builds the file from the books in the background and lists what blocks it. |  |
| `prepare_client_jpk_signing` | File a Polish client's JPK_V7 as their attorney, step 1 of 3: Norman prepares the file for the Ministry of Finance and its metadata (InitUpload), which the accountant signs with their own qualified si… |  |
| `remove_client_person` | Take a member's access to a client away. The owner cannot be removed (a partnership's partner who has left can). The person keeps their own Norman account. |  |
| `remove_firm_member` | Let a person go from the accounting office: they lose access to every client at once. With hand_over_to their clients pass to that colleague first. |  |
| `request_signed_jpk_upload` | Step 2 of filing a client's JPK_V7 as their attorney: open an in-chat uploader for the one metadata file the accountant signed with their qualified signature (XML, up to 100 KB). |  |
| `run_office_bot` | Start one of the office's bots now, one run per client, in the background. Norman's steps work in each client's books; anything that sends, pays or files waits for the office's OK in the queue (list_o… |  |
| `set_client_handlers` | Set who in the office handles one client and who leads it: a hand-over of one client. People left out stop handling it (those who see every client still reach it). Only the owner or a manager may. |  |
| `set_member_clients` | Set exactly which clients one person handles, as the Team page does from the person. A client they newly get makes them its lead when it has none; a client they leave keeps its other people. |  |
| `set_office_bot_client_note` | The office's note on one client for one bot: Norman reads it before each run on that client. Anyone at the office who reaches the client writes it. |  |
| `start_client_company` | A Polish office starts a new sp. z o.o. or JDG for its client: Norman adds the client with a stand-in owner and an empty registration draft of its legal form, which the office fills in Norman (the cli… |  |
| `start_clients_bookkeeping_runs` | Run the bookkeeping bot in the named clients' books for one period, one client after another in the background. |  |
| `submit_client_jpk_signed` | Step 3 of filing a client's JPK_V7 as their attorney: send the file to the Ministry of Finance with the metadata the accountant signed. This files the client's return. |  |
| `switch_office_bot` | Switch one of the office's bots on or off (owners and managers). On a monthly schedule an ON bot starts by itself on its day, for the month before, working as the person who switched it on, for the cl… |  |
| `update_client_person_access` | Set what one member of a client may open; the owner's own access never changes. A closed part answers the person with member_block_closed from then on. |  |
| `update_firm_member` | Change one person's role, access per part of a client's books, or whether they see every client. Only the office's owner or a manager may; only an owner changes another owner; the office keeps at leas… |  |
| `update_office_bot` | Change one of the office's bots (owners and managers): its name, description, steps, clients or schedule. Only what is passed changes. |  |

## Integrations

| Tool | What it does | |
| :-- | :-- | :-- |
| `disconnect_integration` | Disconnect only the connection the user explicitly asked to remove. |  |
| `list_integrations` | List the selected company's connections to services and shops, with their import status. | reads |
| `sync_integration` | Import new records once when the user requests a sync. |  |

## Feedback

| Tool | What it does | |
| :-- | :-- | :-- |
| `submit_feedback` | Report a problem with Norman's tools to the Norman team, who fix the tools from these reports. |  |
