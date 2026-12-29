# Tools

The hosted Norman MCP server offers 595 tools. Your AI client
picks them by itself; you never need to call one by name. Tools marked
**reads** only read your data.

This page is generated from the server's tool list at each release.

## Company and overview

| Tool | What it does | |
| :-- | :-- | :-- |
| `get_cash_forecast` | The company's cash forecast: its bank balance on each of the… | reads |
| `get_company_balance` | Get the current balance of the company. | reads |
| `get_company_details` | Get detailed information about the user's company. | reads |
| `get_counterparty_totals` | Totals per client (INCOME) or per vendor (EXPENSE) over a… | reads |
| `get_financial_overview` | Get a financial overview in one call: company, current… | reads |
| `get_partnership_profit_key` | Germany only. Whether a German partnership's partners can be… | reads |
| `list_coa_templates` | List available Chart of Accounts templates (e.g. SKR03, SKR04,… | reads |
| `list_companies` | List every company the user can work in: the ones they own or… | reads |
| `list_company_categories` | List categories from the selected company chart (SKR03/SKR04,… | reads |
| `list_partnership_partners` | Germany only. The partners (Gesellschafter) of the selected… | reads |
| `trigger_datev_export` | Germany only. Export DATEV and return a downloadUrl valid for… |  |
| `update_company_details` | Update company information. |  |

## Clients

| Tool | What it does | |
| :-- | :-- | :-- |
| `create_client` | Create a new client. |  |
| `delete_client` | Delete a client. |  |
| `get_client` | Get detailed information about a specific client. | reads |
| `list_client_duplicates` | Find clients that look like the same company. | reads |
| `list_clients` | Get the company's clients, or only those whose name, contact… | reads |
| `mark_clients_not_duplicates` | Take a group out of list_client_duplicates when the user says… |  |
| `merge_clients` | Merge duplicate clients into the one to keep. |  |
| `update_client` | Update an existing client. |  |

## Vendors

| Tool | What it does | |
| :-- | :-- | :-- |
| `create_vendor` | Create a new vendor (supplier). |  |
| `delete_vendor` | Delete a vendor. |  |
| `get_subscriptions` | List the company's subscriptions: business costs that repeat… | reads |
| `get_vendor` | Get detailed information about a specific vendor. | reads |
| `list_vendor_duplicates` | Find vendors that look like the same supplier. | reads |
| `list_vendors` | Get a list of all vendors (suppliers) for the company. | reads |
| `mark_vendors_not_duplicates` | Take a row out of list_vendor_duplicates when the user says… |  |
| `merge_vendor_with_suggestion` | Tell Norman that an own vendor is a suggested brand (for… |  |
| `merge_vendors` | Merge duplicate vendors into the one to keep. |  |
| `update_vendor` | Update an existing vendor. Only the fields you pass are… |  |

## Products and services

| Tool | What it does | |
| :-- | :-- | :-- |
| `archive_product` | Archive a product: it stops being offered for new invoices;… |  |
| `create_product` | Create a catalog product or service. |  |
| `get_product` | Get one product with its usage (how many invoices and… | reads |
| `list_products` | List the company's catalog products and services. | reads |
| `list_units` | List the company's own units of measure (besides the built-in… | reads |
| `set_unit_code` | Choose the UN/ECE code EN 16931 e-invoices send for one of the… |  |
| `update_product` | Update a product. Only the given fields change; existing… |  |

## Stock

| Tool | What it does | |
| :-- | :-- | :-- |
| `create_inventory_count` | Start a stock count (Inventur, spis z natury, inventura): a… |  |
| `delete_stock_movement` | Delete a stock movement recorded by mistake. |  |
| `finalize_inventory_count` | Finalise a stock count after the owner confirmed the sheet:… |  |
| `find_stock_documents` | The document lines of a period that have not moved stock yet:… | reads |
| `get_inventory_count_file` | The count sheet as a PDF to print and sign: a spis z natury… | reads |
| `get_inventory_counts` | One stock count with its sheet and what the books need… | reads |
| `get_stock` | What is on stock: quantity and value of every goods item,… | reads |
| `list_stock_movements` | The stock journal, newest first. | reads |
| `record_stock_movements` | Record stock movements in one batch (up to 500). |  |
| `set_inventory_count_lines` | Enter what was counted on a draft count. |  |

## Invoices

| Tool | What it does | |
| :-- | :-- | :-- |
| `cancel_invoice` | Reverse an issued invoice with a cancellation invoice… |  |
| `create_credit_note` | Credit part or all of an issued invoice with a credit note… |  |
| `create_delivery_note` | Make a delivery note (Lieferschein) from an issued invoice or… |  |
| `create_invoice` | Create a new invoice. Ask for additional information if… |  |
| `create_recurring_invoice` | Set up a recurring invoice: a template and a rule. |  |
| `create_write_off_slip` | Germany only. Make the slip (Ausbuchungsbeleg) of a… |  |
| `delete_invoice_draft` | Delete a draft of an invoice, quote, credit note or delivery… |  |
| `duplicate_invoice` | Copy an invoice or a quote into a new draft of the same kind. |  |
| `end_recurring_invoice` | End a recurring invoice for good, including ongoing contract… |  |
| `get_einvoice_xml` | Get the e-invoice XML for a specific invoice. | reads |
| `get_invoice` | Get detailed information about a specific invoice or quote. | reads |
| `get_invoice_email_settings` | Read the company's reminder rule (steps, days, fees) and… | reads |
| `get_invoice_preview` | Get a visual preview of an invoice. | reads |
| `get_invoice_settings` | Read the active company's logo and defaults for future… | reads |
| `get_recurring_invoice` | Get a recurring invoice: its template, rule, mode, status… | reads |
| `keep_chasing_invoice` | Put an uncollectible invoice back to overdue. |  |
| `link_transaction` | Pay an invoice with a transaction and finalize the… |  |
| `list_invoice_email_templates` | List the email wording for each document type and reminder… | reads |
| `list_invoice_emails` | List every email to the client about an invoice or quote,… | reads |
| `list_invoice_templates` | List templates, appearance choices, defaults and the active… | reads |
| `list_invoices` | List invoices with optional filtering. | reads |
| `list_recurring_invoices` | List the company's recurring invoices with client, amount,… | reads |
| `make_invoice_recurring` | Repeat an existing invoice. It becomes the first of a series;… |  |
| `pause_recurring_invoice` | Pause a recurring invoice: Norman makes no invoices until it… |  |
| `record_invoice_payment` | Record a payment that is not in the bank feed (cash, card,… |  |
| `reset_invoice_email_template` | Delete the company's wording for one email and go back to… |  |
| `resume_recurring_invoice` | Resume a paused recurring invoice. |  |
| `save_invoice_email_template` | Save the company's wording for one kind of email in one… |  |
| `send_invoice` | Send an invoice or quote to the client by email, with the PDF… |  |
| `send_invoice_overdue_reminder` | Send a payment reminder for an unpaid invoice by hand, one… |  |
| `skip_invoice_reminder` | Stop a planned reminder: an email with status "scheduled" from… |  |
| `undo_invoice_write_off` | Germany only. Undo a write-off while its period is open: the… |  |
| `update_invoice` | Update invoice/quote fields, lines, dates, branding, payment… |  |
| `update_invoice_email_settings` | Change the company's reminder rule or its own copy of client… |  |
| `update_invoice_settings` | Change company defaults for future invoices and quotes. |  |
| `update_recurring_invoice` | Update a recurring invoice: its template, its rule or its… |  |
| `write_off_invoice` | Germany only. Write off an issued, unpaid invoice the client… |  |

## Offers

| Tool | What it does | |
| :-- | :-- | :-- |
| `convert_offer_to_invoice` | Convert a quote into a draft invoice. |  |
| `create_offer` | Create a new offer/quote, with the same line, design, payment… |  |
| `get_offer` | Get detailed information about a specific offer/quote. | reads |
| `list_offers` | List offers/quotes with optional filtering. | reads |
| `send_offer` | Send an offer/quote via email. |  |

## Contracts

| Tool | What it does | |
| :-- | :-- | :-- |
| `prepare_invoice_from_contract` | Contract to invoice: save a source contract and extract an… |  |

## Bills

| Tool | What it does | |
| :-- | :-- | :-- |
| `approve_bill` | Record the signed-in person's approval of a bill at the step… |  |
| `cancel_bill` | Cancel a bill that will not be paid (sent twice, withdrawn by… |  |
| `cancel_bill_payment` | Germany only. End a bill payment whose bank page (the finAPI… |  |
| `cancel_payment_run` | Cancel a prepared payment run; its bills stay open and can go… |  |
| `create_bill` | Record an incoming invoice/payable when the user asks to add a… |  |
| `create_recurring_bill` | Add a recurring bill: a supplier paid the same amount on a… |  |
| `delete_bill` | Delete a bill recorded by mistake, after the user confirms. |  |
| `delete_recurring_bill` | Delete a recurring bill, after the user confirms: Norman makes… |  |
| `get_approval_policy` | The company's bill approval policy: enabled,… | reads |
| `get_bill` | Get detailed information about a specific bill. | reads |
| `get_bill_approval` | One bill approval request: its steps and approvers, who it… | reads |
| `get_my_company` | What the signed-in person needs to send in invoices and… | reads |
| `get_payment_run` | One payment run: status, rail, executionDate, its bills (with… | reads |
| `get_payment_run_bank_file` | Poland and the United Kingdom: a prepared payment run as one… |  |
| `list_bill_approvals` | The company's bill approval requests, newest first (at most… | reads |
| `list_bills` | Get a list of bills (incoming supplier invoices /… | reads |
| `list_bills_to_pay` | The company's open bills, soonest due first (at most 500),… | reads |
| `list_my_approvals` | Bills that wait for the signed-in person's approval in the… | reads |
| `list_my_submissions` | What the signed-in person sent in to be paid: invoices and… | reads |
| `list_payment_accounts` | Germany only. Bank accounts a bill can be paid from by SEPA… | reads |
| `list_payment_runs` | The company's payment runs, newest first (at most 100): status… | reads |
| `list_recurring_bills` | The company's recurring bills (rent, leasing, subscriptions… | reads |
| `mark_bill_paid` | Mark a bill as paid WITHOUT initiating a payment. |  |
| `pay_bill` | Germany only. Initiate a SEPA payment for a bill. |  |
| `prepare_booking_transfer` | Germany only. The bill that pays an open German expense… |  |
| `prepare_payment_run` | Prepare a payment run: several bills to pay together, checked… |  |
| `reject_bill` | Record the signed-in person's rejection of a bill, with the… |  |
| `reopen_bill` | Put a cancelled bill, or one marked paid by hand, back among… |  |
| `resubmit_bill_for_approval` | Send a rejected bill, changed since as its approver asked… |  |
| `scan_bill_document` | Extract supplier, amount, currency, dates and bank details… | reads |
| `send_payment_run` | Send a prepared payment run through the bank's web form: one… |  |
| `set_approval_policy` | Replace the company's whole bill approval policy. |  |
| `set_my_payout_account` | Set the IBAN the company pays the signed-in person back to for… |  |
| `submit_my_expense` | Send in a receipt the signed-in person paid themselves: an… |  |
| `submit_my_invoice` | Send in a supplier's invoice for the company to pay. |  |
| `update_bill` | Update an existing bill: its payment details, invoice number… |  |
| `update_recurring_bill` | Change a recurring bill: amount, IBAN, interval, end, lead… |  |

## Transactions

| Tool | What it does | |
| :-- | :-- | :-- |
| `categorize_transaction` | Detect category for a transaction using AI. | reads |
| `change_transaction_verification` | Mark a booking reviewed (Geprüft), or set it back to review… |  |
| `confirm_bank_statement_import` | Import the new rows of a reviewed PDF statement, after the… |  |
| `create_transaction` | Create a new manual transaction. |  |
| `delete_transaction` | Delete a transaction and its regenerable Ledger postings after… |  |
| `find_booking_payments` | German and Polish companies: what may pay an open booking, or… | reads |
| `find_same_counterparty_transactions` | Before one booking's category changes: the counterparty's… | reads |
| `get_bank_statement_import` | Read a statement import: its status and, once read, the… | reads |
| `get_flat_rates` | German official (BMF) flat rates Norman uses for the travel… | reads |
| `get_transaction` | Get a transaction including its split items and current VAT… | reads |
| `import_bank_statement_pdf` | Start importing a bank's PDF statement (Kontoauszug, wyciąg)… |  |
| `list_csv_import_jobs` | List recent CSV transaction imports for the active company. | reads |
| `pay_booking` | A payment pays an open booking made from a document or by… |  |
| `record_booking_payment` | Record a payment for an unpaid booking made in cash, by card,… |  |
| `rollback_csv_import_transactions` | Preview or roll back transactions from one exact CSV import. |  |
| `search_transactions` | Search for transactions matching specified criteria. | reads |
| `unlink_payment` | Undo what a payment pays and take its document off it. |  |
| `update_transaction` | Update an existing transaction. For SME companies, use… |  |

## Categories

| Tool | What it does | |
| :-- | :-- | :-- |
| `create_company_category` | Create a new custom company category for the active company. |  |
| `search_skr_by_code` | Germany only. Search the FULL SKR chart of accounts (SKR03 or… | reads |
| `set_company_categories_visibility` | Hide or unhide company categories in bulk. |  |
| `suggest_skr_category` | Germany only. Use AI to find the best matching SKR categories… | reads |

## Bookkeeping rules

| Tool | What it does | |
| :-- | :-- | :-- |
| `apply_rule_to_existing` | Run an existing rule's supported transaction actions on every… |  |
| `approve_rule_execution` | Approve an awaiting-review execution AFTER the user explicitly… |  |
| `create_rule` | Create an automation rule. Preview first with preview_rule. |  |
| `delete_rule` | Delete an automation rule after the user confirms. |  |
| `dismiss_rule_execution` | Reject an awaiting-review execution after the user said no. |  |
| `list_agents` | The prebuilt agents shelf with each card's state and counters:… | reads |
| `list_pending_approvals` | Everything an agent prepared and is waiting on the user for,… | reads |
| `list_rule_executions` | Automation execution log. status=awaiting_review lists the… | reads |
| `list_rules` | List the company's automation rules together with usage stats… | reads |
| `preview_rule` | Dry-run rule conditions against the company's whole history… | reads |
| `toggle_agent` | Turn a prebuilt agent on or off after the user asked for it. |  |
| `undo_rule_execution` | Put back what an automation changed, newest action first,… |  |
| `update_rule` | Update an automation rule. Only the provided fields change. |  |

## Documents and receipts

| Tool | What it does | |
| :-- | :-- | :-- |
| `create_attachment` | Create a new attachment with a file. |  |
| `delete_attachment` | Delete an attachment — e.g. an orphan receipt/invoice with no… |  |
| `get_attachment_preview` | Download an attachment and return it as an inline image. | reads |
| `get_file_upload_status` | Read this user's upload panel result, including per-document… | reads |
| `get_receipts_inbox` | The company's receipts address and the Gmail mailboxes waiting… | reads |
| `link_attachment_transaction` | Link a transaction to an attachment: the document becomes the… |  |
| `list_attachments` | Search saved purchase invoices and receipts (not outgoing… | reads |
| `request_datev_file_upload` | Germany only. Open an in-chat uploader for DATEV booking… |  |
| `request_file_upload` | Open an in-chat multi-file uploader for receipts and invoices. |  |
| `update_document_vat_statement` | Poland only. State how a purchase document's VAT is settled,… |  |
| `upload_bulk_attachments` | Upload multiple file attachments in bulk. |  |
| `upload_structured_attachments` | Store pre-processed documents without transaction side… |  |

## Ledger and accounting

| Tool | What it does | |
| :-- | :-- | :-- |
| `analyze_accounting_cutover_documents` | Germany (DATEV) and Poland (sp. z o.o., PL_FULL opening… | reads |
| `apply_accounting_cutover` | Germany (DATEV) and Poland (sp. z o.o., PL_FULL opening… |  |
| `create_annual_close` | Germany, an Austrian GmbH or FlexCo on the EKR, a Czech s.r.o.… |  |
| `create_annual_close_entry` | Germany, an Austrian GmbH or FlexCo on the EKR, a Czech s.r.o.… |  |
| `create_asset` | Create an active asset, optionally linked to a Norman… |  |
| `create_chart_of_accounts_account` | Create a custom Ledger account; a liability or a financial… |  |
| `create_cost_center` | Create a cost center (Kostenstelle; MPK in a Polish journal). |  |
| `create_manual_ledger_entry` | Germany only. Create a balanced manual posting with explicit… |  |
| `deactivate_chart_of_accounts_account` | Soft-delete an account. Existing postings remain in the… |  |
| `delete_asset` | Delete an asset only after explicit confirmation;… |  |
| `get_accounting_setup` | Germany (DATEV) and Poland (sp. z o.o., PL_FULL opening… | reads |
| `get_annual_close` | Germany, an Austrian GmbH or FlexCo on the EKR, a Czech s.r.o.… | reads |
| `get_annual_close_workbook` | Germany, an Austrian GmbH or FlexCo on the EKR, a Czech s.r.o.… | reads |
| `get_asset` | Get an asset including source transaction, useful life and… | reads |
| `get_british_financial_years` | United Kingdom only. A British limited company's financial… | reads |
| `get_cash_book` | Read the cash register derived from CASH transactions and the… | reads |
| `get_dutch_audit_file` | Netherlands only. The company's bookings of a period as an XML… |  |
| `get_ebilanz_positions` | Germany only. List the E-Bilanz positions an account of this… | reads |
| `get_kvk_publication_lines` | Netherlands only. What a bv publishes of its annual accounts… | reads |
| `get_ledger_account` | Germany, and a company elsewhere whose chart keeps this ledger… | reads |
| `get_ledger_balance_sheet` | Germany, and a company elsewhere whose chart keeps this ledger… | reads |
| `get_ledger_profit_and_loss` | Germany, and a company elsewhere whose chart keeps this ledger… | reads |
| `get_manual_ledger_entry` | Germany only. Get a manual posting and its immutable reversal… | reads |
| `get_rzl_file` | Austria only. The company's bookings of a period as an import… |  |
| `get_swiss_accounts_notes` | Switzerland only. What a Swiss GmbH or AG states in the notes… | reads |
| `list_annual_closes` | Germany, an Austrian GmbH or FlexCo on the EKR, a Czech s.r.o.… | reads |
| `list_assets` | List the fixed-asset register: cost, account, useful life,… | reads |
| `list_chart_of_accounts` | Search and page through the selected company's account master:… | reads |
| `list_chart_of_accounts_templates` | List account frameworks available for the selected company and… | reads |
| `list_cost_centers` | List the company's cost centers (Kostenstellen; MPK in a… | reads |
| `list_ledger_account_balances` | Germany, and a company elsewhere whose chart keeps this ledger… | reads |
| `list_ledger_journal` | Germany, and a company elsewhere whose chart keeps this ledger… | reads |
| `list_ledger_open_items` | Germany, and a company elsewhere whose chart keeps this ledger… | reads |
| `prepare_accounting_cutover_accounts` | Germany only. Create or map the source accounts a cutover… |  |
| `preview_accounting_cutover` | Germany (DATEV) and Poland (sp. z o.o., PL_FULL opening… | reads |
| `reverse_manual_ledger_entry` | Germany only. Correct a manual posting by Storno; the original… |  |
| `set_british_financial_year` | United Kingdom only. Set when a British limited company ends… |  |
| `set_swiss_accounts_notes` | Switzerland only. Store what the books of a Swiss GmbH or AG… |  |
| `switch_account_framework` | Germany only. Switch SKR framework with the same explicit… |  |
| `update_annual_close_entry` | Germany, an Austrian GmbH or FlexCo on the EKR, a Czech s.r.o.… |  |
| `update_asset` | Edit an asset through the audited Asset service. |  |
| `update_chart_of_accounts_account` | Edit a custom account, hide/unhide a built-in account, or… |  |
| `update_cost_center` | Rename, recode, archive or restore a cost center. |  |

## DATEV

| Tool | What it does | |
| :-- | :-- | :-- |
| `apply_datev_batch_import` | Germany only. Post DATEV booking batches to the GmbH/UG ledger… |  |
| `delete_datev_batch_import` | Germany only. Remove one imported batch with its ledger… |  |
| `get_datev_changes_since_handoff` | Germany only. What a new DATEV file would hold differently… | reads |
| `list_datev_batch_imports` | Germany only. List the imported DATEV booking batches: id,… | reads |
| `preview_datev_batch_import` | Germany only. Check DATEV booking batches before importing… | reads |
| `read_datev_file` | Inspect an uploaded DATEV file without importing it or… | reads |
| `set_datev_batch_vat_rates` | Germany only. Save which VAT a revenue account without a tax… |  |
| `validate_ledger_datev_export` | Germany only. Preflight a complete GmbH/UG Ledger export… | reads |

## Taxes and filings

| Tool | What it does | |
| :-- | :-- | :-- |
| `correct_swiss_vat_return` | Switzerland only. Open a filed Swiss VAT return (MWST) again… |  |
| `explain_tax_report` | Polish companies only: what a Polish tax report's figure is… | reads |
| `generate_finanzamt_preview` | Germany only. Generate a test Finanzamt preview for a tax… |  |
| `get_company_tax_statistics` | Get tax statistics for the company. | reads |
| `get_dutch_return_overview` | Netherlands only. A one-hour link to an overview PDF of a… |  |
| `get_epo_file` | Czechia only. A one-hour link to the XML file of a Czech… |  |
| `get_filed_report_changes` | Germany and Switzerland. What changed in a filed VAT return… | reads |
| `get_finanzonline_file` | Austria only. A one-hour link to the XML file of an Austrian… |  |
| `get_income_estimate` | Austria, Czechia and the Netherlands. | reads |
| `get_insurance_statement_file` | Czechia only. Czech sole traders (OSVČ): a one-hour link to… |  |
| `get_ka1_file` | Austria only. A one-hour link to the Ka 1… |  |
| `get_kleinunternehmer_limit` | Germany, Austria, Czechia, the Netherlands and Switzerland. | reads |
| `get_swiss_vat_file` | Switzerland only. A one-hour link to the XML file (eCH-0217)… |  |
| `get_swiss_year_end_package` | Switzerland only. A one-hour link to the year-end package of a… |  |
| `get_tax_office_letter` | Germany and Poland. One letter from the tax office with… | reads |
| `get_tax_offices` | Search German tax offices (Finanzämter) by name, town or… | reads |
| `get_tax_report` | Retrieve a specific tax report. | reads |
| `get_vat_entrepreneur` | Germany only. Whether the user's own German sole-trader… | reads |
| `get_vat_next_report` | The next VAT return: its period, VAT amount and deadline. | reads |
| `get_vat_proportion` | Polish VAT payers with both taxed and VAT-exempt (art. | reads |
| `list_austrian_dividends` | Austria only. GmbH and FlexCo: the recorded profit… | reads |
| `list_tax_office_letters` | Germany and Poland. Letters from the tax office: a German… | reads |
| `list_tax_reports` | List existing tax reports, optionally scoped to a period and… | reads |
| `list_tax_settings` | Get list of tax settings for the current company. | reads |
| `list_tax_states` | Germany only. Get list of available tax states. | reads |
| `mark_austrian_dividend_filed` | Austria only. Record that the owner has uploaded the Ka 1 of a… |  |
| `mark_tax_office_letter_handled` | For accounting offices: set the office's own state on a… |  |
| `mark_tax_report_filed_elsewhere` | Record that the user filed a tax report outside Norman (a… |  |
| `record_austrian_dividend` | Austria only. GmbH and FlexCo: record a profit distribution… |  |
| `request_tax_office_letter_upload` | Germany and Poland. Open an in-chat uploader for letters from… |  |
| `resend_email_confirmation` | Mail a new confirmation link to the user's login email. |  |
| `set_dpfo_answers` | Czechia only. Sole traders (OSVČ): store what the books cannot… |  |
| `set_dppo_answers` | Czechia only. Companies (s.r.o.): store what the books cannot… |  |
| `set_e1_answers` | Austria only. Sole traders: store what the books cannot say… |  |
| `set_ib_answers` | Netherlands only. Sole traders (eenmanszaak) and partnerships:… |  |
| `set_insurance_statement_answers` | Czechia only. Czech sole traders (OSVČ): store what the books… |  |
| `set_k1_answers` | Austria only. GmbH and FlexCo: store what the books cannot say… |  |
| `set_swiss_company_return_answers` | Switzerland only. Store what the books cannot say for the tax… |  |
| `set_swiss_year_end_answers` | Switzerland only. Store what the books cannot say about the… |  |
| `set_tax_report_deadline_extension` | Germany only. German companies: record a deadline extension… |  |
| `set_vpb_answers` | Netherlands only. Companies (bv): store what the books cannot… |  |
| `submit_tax_report` | Germany only. Submit a tax report to the Finanzamt. |  |
| `suggest_tax_office` | Find the German Finanzamt responsible for a German address… | reads |
| `update_tax_setting` | Update a tax setting for the selected company. |  |
| `update_vat_proportion` | Set the owner's choices about the Polish VAT deduction… |  |
| `validate_tax_number` | Germany only. Check a German tax number (Steuernummer) with… | reads |

## Registrations

| Tool | What it does | |
| :-- | :-- | :-- |
| `create_corporate_tax_registration` | Germany only. Start the corporate Fragebogen. |  |
| `create_gewerbe_registration` | Germany only. Start a Gewerbeanmeldung. |  |
| `generate_gewerbe_document` | Germany only. Generate the pre-filled GewA 1 PDF. |  |
| `get_austrian_founding_papers` | Austria only. A one-hour link to a PDF for founding an… | reads |
| `get_bv_founding_papers` | Netherlands only. A one-hour link to a PDF for founding a… | reads |
| `get_corporate_submission_link` | Germany only. The FINAL step: hand the user over to the Norman… | reads |
| `get_corporate_tax_registration` | Germany only. Get the user's corporate tax registration… | reads |
| `get_corporate_tax_registration_choices` | Germany only. Get the valid values for the corporate… | reads |
| `get_eenmanszaak_registration_papers` | Netherlands only. A one-hour link to a PDF with which a person… | reads |
| `get_gewerbe_document_preview` | Germany only. Return the first page of the generated GewA 1 as… | reads |
| `get_gewerbe_registration` | Germany only. Get the user's Gewerbeanmeldung, if any. | reads |
| `get_gewerbe_registration_choices` | Germany only. Get the valid values for the Gewerbeanmeldung… | reads |
| `get_gewerbe_trade_office` | Germany only. Resolve the responsible trade office… | reads |
| `get_osvc_registration_form` | Czechia only. A one-hour link to a PDF with which a person… | reads |
| `get_sro_founding_papers` | Czechia only. A one-hour link to a PDF for founding a Czech… | reads |
| `get_verf24_file` | Austria only. A one-hour link to the Verf 24 as a PDF, filled… | reads |
| `set_corporate_people` | Germany only. Replace managing directors and shareholders with… |  |
| `suggest_gewerbe_activity` | Germany only. Reformulate a rough trade activity into precise,… | reads |
| `update_corporate_company` | Germany only. Section 1 (company): name, seat, addresses,… |  |
| `update_corporate_financials` | Germany only. Section 5 (financials): capital, start of… |  |
| `update_corporate_registration_details` | Germany only. Section 2 (registration): notary date and… |  |
| `update_corporate_vat_and_bank` | Germany only. Section 6 (VAT & bank): revenue forecast,… |  |
| `update_gewerbe_basic` | Germany only. Section 1 (basics): when the trade starts and… |  |
| `update_gewerbe_business` | Germany only. Section 2 (business): legal form, name,… |  |
| `update_gewerbe_owner` | Germany only. Section 3 (owner / authorized representative):… |  |

## Poland

| Tool | What it does | |
| :-- | :-- | :-- |
| `create_polish_ledger_account` | Add an analytic account (konto analityczne) to a PL_FULL… |  |
| `create_polish_manual_posting` | Post a manual entry (wpis ręczny, like a PK note) in a PL_FULL… |  |
| `get_ksef_status` | Poland only. A Polish company's KSeF connection: connected or… | reads |
| `get_polish_cash_report` | Read the PL_FULL raport kasowy in PLN: account 100 (or one… | reads |
| `get_polish_financial_statement` | Read the workbook, statutory lines, XML issues and notes for a… | reads |
| `get_polish_jpk_filing_status` | Read available filing methods, sessions, MF status and UPO… | reads |
| `get_polish_jpk_register` | Read sales/purchases, totals and exclusions from the JPK… | reads |
| `get_polish_ledger_account` | Read an account's opening/running balances and paginated… | reads |
| `get_polish_ledger_entry` | Read a Polish posting with its source and reversal… | reads |
| `get_polish_pit_filing_status` | Read PIT submission status and UPO availability; does not… | reads |
| `get_polish_tax_book` | Read a JDG tax book, totals and exclusion reasons. |  |
| `get_polish_tax_book_operation` | Explain whether an operation is in KPiR and why; synchronizes… |  |
| `get_polish_tax_estimates` | Read API-calculated PIT/ZUS or CIT estimates of one month: as… |  |
| `get_polish_trial_balance` | Read the API's complete PL_FULL trial balance in PLN,… | reads |
| `list_polish_financial_statements` | Read all prepared PL_FULL financial statements. | reads |
| `list_polish_ledger_accounts` | Read the complete active PL_FULL chart; use these codes rather… | reads |
| `list_polish_ledger_journal` | Read PL_FULL postings. Follow pagination until all pages are… | reads |
| `lookup_polish_company` | Poland only. Look the selected sp. z o.o. |  |
| `prepare_polish_jpk_filing` | Prepare a sole proprietor's (JDG) JPK_V7M or JPK_V7K for… |  |
| `preview_polish_accounting_export` | Preview export compatibility, blockers, warnings and snapshot.… | reads |
| `propose_tax_setting_change` | Poland only. Propose a change to a Polish company's tax… |  |
| `refresh_polish_jpk_filing` | Ask the Ministry of Finance how a sent JPK_V7 stands. |  |
| `reverse_polish_manual_posting` | Correct a PL_FULL posting by Storno: a new entry with debit… |  |
| `search_polish_tax_offices` | Poland only. Search the Polish tax offices (urzędy skarbowe)… | reads |
| `submit_polish_jpk_filing` | Send a prepared JPK_V7 to the Ministry of Finance: this files… |  |

## Driving logbook

| Tool | What it does | |
| :-- | :-- | :-- |
| `add_logbook_trip` | Germany only. Save a trip in the driving logbook. |  |
| `correct_logbook_trip` | Germany only. Correct a saved trip. |  |
| `get_driving_logbook` | Germany only. The driving logbook (Fahrtenbuch) of a German… | reads |
| `get_driving_logbook_file` | Germany only. A car's driving logbook as a German PDF for the… | reads |
| `remove_logbook_trip` | Germany only. Mark a saved trip as removed. |  |
| `save_logbook_car` | Germany only. Add a car to the driving logbook, or change one… |  |

## Payroll

| Tool | What it does | |
| :-- | :-- | :-- |
| `add_polish_payout` | Poland only (sp. z o.o. or JDG). Add a contract's payout to a… |  |
| `approve_payroll_correction` | Germany only. Approve a prepared correction: the corrected… |  |
| `approve_payroll_month` | Germany only. Approve a calculated payroll month: its version… |  |
| `approve_polish_payroll_month` | Poland only (sp. z o.o. or JDG). Approve a draft payout list:… |  |
| `calculate_payroll_month` | Germany only. Calculate (or recalculate) the draft payroll of… |  |
| `cancel_payroll_correction` | Germany only. Discard a prepared, not yet approved correction.… |  |
| `create_payroll_person` | Germany only. Add a managing director or an employee to the… |  |
| `create_polish_payroll_contract` | Poland only (sp. z o.o. or JDG). Add a contract to a person:… |  |
| `create_polish_payroll_person` | Poland only (sp. z o.o. or JDG). Add a person to the payroll;… |  |
| `discard_payroll_month` | Germany only. Discard the draft calculation of one month, to… |  |
| `end_wage_element` | Germany only. Set or clear the last month of a company car,… |  |
| `get_aag_claim` | Germany only. Prepared AAG reimbursement (U1 sick pay, U2… | reads |
| `get_contribution_plan` | Germany only. The Beitragsnachweis estimate of one month, per… | reads |
| `get_employer_payroll_setup` | Germany only. The employer data payroll needs, and what is… | reads |
| `get_lohnbuchungsliste` | Germany only. The month's payroll postings (Lohnbuchungsliste)… | reads |
| `get_lohnkonto` | Germany only. A one-hour download link to the Lohnkonto PDF of… | reads |
| `get_payroll_ledger_check` | Germany only. Brutto- and Nettoverprobung: whether the year's… | reads |
| `get_payroll_month` | Germany only. The payroll of one month: status, people, totals… | reads |
| `get_payroll_overview` | Germany only. Where the company stands with payroll… | reads |
| `get_payroll_payments` | Germany only. What the approved month still has to pay, and to… | reads |
| `get_payroll_person` | Germany only. One person on the payroll with salary and tax… | reads |
| `get_payslip` | Germany only. A one-hour download link to the payslip… | reads |
| `get_polish_annual_payroll_file` | Poland only (sp. z o.o. or JDG). A one-hour link to a year's… | reads |
| `get_polish_payroll_month` | Poland only (sp. z o.o. or JDG). One work month's payout list:… | reads |
| `get_polish_payroll_payments` | Poland only (sp. z o.o. or JDG). The transfers of a payment… | reads |
| `get_polish_payroll_settlements` | Poland only, for a sp. z o.o.: what the posted lists left on… | reads |
| `get_polish_payroll_setup` | Poland only (sp. z o.o. or JDG). The payer's payroll settings:… | reads |
| `get_polish_payroll_year` | Poland only (sp. z o.o. or JDG). A tax year as PIT-11, PIT-4R… | reads |
| `get_polish_payslip` | Poland only (sp. z o.o. or JDG). A one-hour link to a payout's… | reads |
| `get_polish_rud_file` | Poland only (sp. z o.o. or JDG). A one-hour link to the import… | reads |
| `get_polish_zus_file` | Poland only (sp. z o.o. or JDG). A one-hour link to the KEDU… | reads |
| `get_polish_zus_file_status` | Poland only (sp. z o.o. or JDG). The ZUS files of a payment… | reads |
| `get_polish_zus_registration_file` | Poland only (sp. z o.o. or JDG). A one-hour link to the KEDU… | reads |
| `get_social_insurance_contributions` | Germany only. Social insurance contributions of one month, per… | reads |
| `get_wage_tax_return` | Germany only. One Lohnsteuer-Anmeldung with its per-person… | reads |
| `list_payroll_people` | Germany only. List the managing directors and employees on the… | reads |
| `list_polish_payroll_months` | Poland only (sp. z o.o. or JDG). The payout lists: each work… | reads |
| `list_polish_payroll_people` | Poland only (sp. z o.o. or JDG). The people on the payroll,… | reads |
| `list_polish_rud_contracts` | Poland only (sp. z o.o. or JDG). Each umowa o dzieło to report… | reads |
| `list_polish_zus_registrations` | Poland only (sp. z o.o. or JDG). The ZUS registrations (ZUA,… | reads |
| `list_wage_tax_returns` | Germany only. List the Lohnsteuer-Anmeldungen (wage tax… | reads |
| `mark_polish_zus_file_sent` | Poland only (sp. z o.o. or JDG). Record that the owner sent… |  |
| `mark_wage_tax_return_filed` | Germany only. Record that this Lohnsteuer-Anmeldung was filed… |  |
| `open_polish_payroll_month` | Poland only (sp. z o.o. or JDG). Open (calculate) a work… |  |
| `prepare_payroll_correction` | Germany only. Prepare a correction of an approved month's… |  |
| `prepare_wage_tax_return` | Germany only. Compute (or recompute) the draft… |  |
| `preview_wage_tax_return` | Germany only. Send the Lohnsteuer-Anmeldung to ELSTER as a… |  |
| `record_absence` | Germany only. Record paid vacation or an ordinary sickness of… |  |
| `record_minijob_details` | Germany only. Record the minijob details of a commercial… |  |
| `record_month_wage` | Germany only. Set (or replace) a month's own wage in place of… |  |
| `record_one_time_payment` | Germany only. Record a bonus or another one-off payment… |  |
| `record_salary_change` | Germany only. Record a new monthly gross salary from a date… |  |
| `record_statutory_insurance` | Germany only. Record the social insurance data of an employee… |  |
| `record_tax_profile_change` | Germany only. Record changed wage tax data (ELStAM) of a… |  |
| `record_wage_element` | Germany only. Record a recurring part of the pay beside the… |  |
| `record_work_schedule` | Germany only. Record the agreed weekly working hours of a… |  |
| `remove_payroll_entry` | Germany only. Remove a one-off payment, a month's own wage or… |  |
| `remove_polish_payout` | Poland only (sp. z o.o. or JDG). Take a payout off a draft… |  |
| `reopen_polish_payroll_month` | Poland only (sp. z o.o. or JDG). Turn an approved list back… |  |
| `save_contribution_plan` | Germany only. Save the Beitragsnachweis estimate of a month as… |  |
| `set_employment_end` | Germany only. Record the last day of a person's employment, or… |  |
| `set_employment_start` | Germany only. Correct the first day of a person's employment. |  |
| `set_polish_year_opening` | Poland only (sp. z o.o. or JDG). What a person's year held… |  |
| `submit_wage_tax_return` | Germany only. File the Lohnsteuer-Anmeldung with the tax… |  |
| `update_employer_payroll_setup` | Germany only. Update the employer data payroll needs; omitted… |  |
| `update_polish_payout` | Poland only (sp. z o.o. or JDG). Record what a draft month… |  |
| `update_polish_payroll_contract` | Poland only (sp. z o.o. or JDG). Change a contract from now… |  |
| `update_polish_payroll_person` | Poland only (sp. z o.o. or JDG). Change a person's data;… |  |
| `update_polish_payroll_setup` | Poland only (sp. z o.o. or JDG). Change the payer's payroll… |  |

## Workflows

| Tool | What it does | |
| :-- | :-- | :-- |
| `answer_workflow_question` | Give a waiting workflow the user's answer to its question… |  |
| `complete_workflow_step` | Mark a manual step (blockedReason manual_step) done — or… |  |
| `confirm_routine` | Confirm a detected routine only after the user explicitly… |  |
| `continue_workflow` | Try the current step again after it stopped (blockedReason… |  |
| `dismiss_routine` | Dismiss a detected routine when the user says it is not… |  |
| `get_agent_week` | What Norman's agents did for this company in the last seven… | reads |
| `get_workflow_run` | One workflow run with its steps: which are done, which is… | reads |
| `list_routines` | Read detected and confirmed routines for the selected company. | reads |
| `list_workflows` | Read the state of the company's workflows: each one's steps,… | reads |
| `request_workflow_input` | Pause a workflow step when a required fact, choice or approval… |  |
| `schedule_client_document_requests` | Let Norman look for documents the company's clients still owe… |  |
| `schedule_invoice_to_payment` | Let Norman invoice one client every month by itself and follow… |  |
| `schedule_month_end_close` | Let Norman close each month by itself, on a fixed day of the… |  |
| `schedule_monthly_reconciliation` | Let Norman reconcile each month with the bank by itself, on a… |  |
| `schedule_vat_readiness` | Let Norman get each VAT period ready by itself. |  |
| `start_client_document_requests` | Ask the company's own clients for missing documents: Norman… |  |
| `start_invoice_to_payment` | Invoice one client and follow the invoice until it is paid:… |  |
| `start_month_end_close` | Close a month in the books: Norman categorizes its… |  |
| `start_monthly_reconciliation` | Reconcile a month with the bank: Norman checks that every… |  |
| `start_vat_readiness` | Get a period ready for its VAT return (a German UStVA, a… |  |
| `stop_workflow` | Stop an active run when the user no longer wants it. |  |
| `unschedule_workflow` | Stop starting a workflow by itself when the user asks. |  |

## Bookkeeping bot

| Tool | What it does | |
| :-- | :-- | :-- |
| `answer_bookkeeping_question` | Book the owner's answer to one question of the bot, only after… |  |
| `get_bookkeeping_run` | The bookkeeping bot's run: how far it is and what it found. | reads |
| `list_bookkeeping_run_rows` | The operations of a run, in the order the bot went through… | reads |
| `mark_bookkeeping_no_document` | Record the owner's word that one operation needs no document… |  |
| `start_bookkeeping_run` | Run the bookkeeping bot over a period's open operations, like… |  |
| `stop_bookkeeping_run` | Stop a run that is still going, when the owner asks. |  |
| `undo_bookkeeping_row` | Put one operation back as it was before the bot: its fix and… |  |
| `undo_bookkeeping_run` | Put back everything one run changed: it stops if it still… |  |

## Interactive apps

| Tool | What it does | |
| :-- | :-- | :-- |
| `get_document_review_data` | Use this when reviewing extracted documents or finding… | reads |
| `get_financial_overview_view_data` | Income, expenses by group and the profit before tax for this… | reads |
| `get_invoice_review_data` | One invoice or quote as a review before it goes out: the… | reads |
| `get_ledger_explorer_data` | Use this when exploring the account balances of a company on a… | reads |
| `get_norman_approval_data` | Read one execution and its current transaction before the user… | reads |
| `get_norman_inbox_data` | Read current bank balances, bookkeeping counts, workflow… | reads |
| `get_payroll_month_review_data` | One payroll month of a German or a Polish company in one… | reads |
| `get_reconciliation_cockpit_data` | Use this when checking transactions that need documents,… | reads |
| `get_tax_filing_data` | German companies only: generate and store a temporary… |  |
| `get_tax_submission_status_data` | German companies only: refresh an ELSTER filing's status after… | reads |
| `open_norman_inbox` | Open Norman's Inbox beside the conversation or from the… | reads |
| `render_document_review` | Render the interactive Document Review. | reads |
| `render_financial_overview` | Open the financial overview view: income, expenses and tax due… | reads |
| `render_invoice` | Open the invoice view for one invoice or quote, usually a… | reads |
| `render_ledger_explorer` | Render the interactive Ledger Explorer. | reads |
| `render_payroll_month` | Open the payroll month view for a German or a Polish company:… | reads |
| `render_reconciliation_cockpit` | Render the interactive Reconciliation Cockpit. | reads |
| `render_tax_preview` | German companies only: open a test Finanzamt preview for a tax… |  |
| `render_tax_submission` | German companies only: open the ELSTER confirmation step for a… |  |

## Calculators and forms

| Tool | What it does | |
| :-- | :-- | :-- |
| `calculate_austrian_depreciation` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_austrian_flat_rate_comparison` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_austrian_profit_allowance` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_austrian_self_employed_net_income` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_austrian_svs_contributions` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_austrian_tax_calendar` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_austrian_travel_allowance` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_czech_depreciation` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_czech_dividend_or_director_pay` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_czech_flat_tax` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_czech_self_employed_tax` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_czech_sro_or_trade_licence` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_czech_tax_calendar` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_czech_travel_allowance` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_czech_vat_registration` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_dutch_depreciation` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_dutch_director_pay` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_dutch_hourly_rate` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_dutch_hours_test` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_dutch_kor_check` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_dutch_legal_form_comparison` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_dutch_self_employed_net_income` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_dutch_tax_calendar` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_dutch_vat` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_german_company_tax` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_german_depreciation` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_german_income_tax` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_german_self_employed_tax` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_german_trade_tax` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_german_vat` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_polish_company_dividend` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_polish_depreciation` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_polish_employment_cost` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_polish_jdg_annual_tax` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_polish_sole_shareholder_zus` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_polish_vat` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_polish_zus_monthly` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_uk_corporation_tax` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_uk_director_pay` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_uk_dividend_tax` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_uk_legal_form_comparison` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_uk_mtd_check` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_uk_self_assessment_calendar` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_uk_self_assessment_penalty` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `calculate_uk_sole_trader_tax` | What-if estimate by Norman's public calculator; it reads no… | reads |
| `generate_polish_document` | Prepare a Polish document at the user's request. |  |
| `get_polish_form` | Get a form's current version, required fields, limits,… | reads |
| `list_polish_forms` | Find Polish forms, PIT/VAT/ZUS guides and generators for… | reads |

## Company formation

| Tool | What it does | |
| :-- | :-- | :-- |
| `add_incorporation_shareholder` | Germany only. Section 2/5 — add a shareholder (max 3 for the… |  |
| `check_incorporation_name` | Germany only. Search the German commercial register… | reads |
| `complete_incorporation_step` | Germany only. Tick a post-notary formation roadmap step… |  |
| `create_incorporation` | Germany only. Start a new GmbH/UG incorporation for the… |  |
| `generate_incorporation_documents` | Germany only. Generate the founding document drafts (PDF):… |  |
| `get_incorporation` | Germany only. Get the user's active company incorporation… | reads |
| `get_incorporation_choices` | Germany only. Get valid values for incorporation enum fields… | reads |
| `get_incorporation_document_preview` | Germany only. Show the user a first-page image of a generated… | reads |
| `invite_incorporation_shareholder` | Germany only. Send (or resend) a secure fill-your-details link… |  |
| `match_incorporation_notaries` | Germany only. Get up to 3 notaries in the founder's notary… |  |
| `record_notary_contact` | Germany only. Germany only. Record that the founder has… |  |
| `remove_incorporation_shareholder` | Germany only. Remove a shareholder. |  |
| `set_incorporation_agreement` | Germany only. Section 4/5 — founding agreement type. |  |
| `suggest_incorporation_purpose` | Germany only. Reformulate a rough business purpose… | reads |
| `update_incorporation_capital` | Germany only. Section 3/5 — share capital. |  |
| `update_incorporation_company` | Germany only. Section 1/5 — company basics. |  |
| `update_incorporation_notary_preferences` | Germany only. Section 5/5 — notary preferences (city, online… |  |
| `update_incorporation_shareholder` | Germany only. Update a shareholder (any subset of fields). |  |

## Tax advisors

| Tool | What it does | |
| :-- | :-- | :-- |
| `answer_advisor_invitation` | Accept or decline one open invitation from… |  |
| `archive_client_conversation` | For tax advisors: archive a client conversation for this… |  |
| `ask_tax_advisor` | Send a written question or message to the company's tax… |  |
| `cancel_document_request` | For tax advisors: withdraw a document request the client no… |  |
| `close_client_period` | Close one VAT period of a German client: its month, quarter or… |  |
| `fulfill_document_request` | Answer the tax advisor's request for documents with documents… |  |
| `get_advisor_inbox` | For tax advisors: the clients with unanswered messages or open… | reads |
| `get_client_details` | Who is behind one client and how to reach them: the company's… | reads |
| `get_client_messages` | For tax advisors: read a client's conversations and open… | reads |
| `get_client_overview` | Get an aggregated financial health snapshot for a client… | reads |
| `get_client_period_close_changes` | What changed after the advisor closed a client's period: for… | reads |
| `get_missing_documents_summary` | Check the selected company; select company_id first when… | reads |
| `get_period_open_items` | What the tax advisor counts as still open in a period of the… | reads |
| `get_tax_advisor_messages` | Read the conversation with the company's tax advisor (a German… | reads |
| `get_tax_compliance_status` | Check the tax compliance status for a client company. | reads |
| `list_advisor_invitations` | The open invitations clients sent this advisor to work on… | reads |
| `list_client_conversations` | For tax advisors: conversations across all clients, newest… | reads |
| `list_client_deadlines` | What is due soon across ALL of the advisor's clients: open tax… | reads |
| `list_clients_for_period` | Each client of the tax advisor in one period, the way the… | reads |
| `list_document_requests` | For tax advisors: document requests across all clients, open… | reads |
| `list_signature_requests` | For tax advisors of German clients (Germany only):… | reads |
| `list_tax_advisor_clients` | List the client companies the tax advisor works on: those… | reads |
| `ping_client_for_documents` | Send document request reminders to a client for multiple… |  |
| `reject_signature_request` | For tax advisors of German clients: send a declaration back… |  |
| `reopen_client_period` | Reopen a VAT period the advisor closed. |  |
| `reply_to_client` | For tax advisors: write to a client in Norman. |  |
| `request_documents_from_client` | For tax advisors: ask a client for documents. |  |
| `request_documents_from_clients` | For tax advisors: send the same document request to several… |  |
| `sign_and_submit_declaration` | For tax advisors of German clients: sign a declaration with… |  |
| `start_client_conversation` | For tax advisors: open a new conversation with a client, with… |  |
| `stop_working_with_client` | Stop the office's work on one client: everyone in the office… |  |
| `switch_company` | Switch the active company context. |  |
| `update_document_request` | For tax advisors: change an open document request's due date… |  |

## Accounting offices

| Tool | What it does | |
| :-- | :-- | :-- |
| `add_client` | Add a client the accounting office keeps the books of: Norman… |  |
| `answer_client_power_of_attorney` | Confirm or decline the power of attorney (UPL-1) a Polish… |  |
| `approve_client_jpk_for_owner` | Approve a prepared JPK_V7 in the owner's place, as their… |  |
| `ask_client_for_bookkeeping_documents` | Send the client ONE document request (Norman's messages and an… |  |
| `ask_client_for_plan` | Ask a client's people to choose a Norman plan: Norman posts… |  |
| `assign_clients_to_member` | Give several clients to one person at once, as their lead by… |  |
| `cancel_client_owner_invitation` | Cancel an owner's invitation that was not accepted: its link… |  |
| `cancel_client_person_invitation` | Cancel an invitation to a client's Norman that was not… |  |
| `cancel_firm_invitation` | Cancel an invitation to the office that was not accepted yet:… |  |
| `connect_client_ksef` | The page of the Norman app where the office connects a Polish… | reads |
| `create_office_bot` | Make a new bot for the accounting office from its checklist… |  |
| `decide_office_bot_step` | Decide where an office bot's run waits for the office. |  |
| `delete_office_bot` | Delete one of the office's bots (owners and managers). |  |
| `get_client_jpk_filing_file` | A new 10-minute link to one file of a client's JPK filing… | reads |
| `get_client_jpk_runs` | A client's latest JPK_V7 preparations and filings, newest… | reads |
| `get_firm_team` | The accounting office: its people (id, name, e-mail, role… | reads |
| `get_office_bot` | One of the office's bots: its steps (addedByNorman: the OK… | reads |
| `get_office_bot_run` | One run of an office bot on one client: its steps and their… | reads |
| `get_office_context` | Call once at the start of an accounting office's conversation,… | reads |
| `get_office_portal_data` | The accounting office's view as data. | reads |
| `import_clients` | Add several clients at once, each as add_client adds one; a… |  |
| `invite_client_owner` | Invite the real owner of a client the office added to take the… |  |
| `invite_client_person` | Invite someone to work in a client's Norman as a member (an… |  |
| `invite_firm_member` | Invite a person to the accounting office by e-mail: they join… |  |
| `list_client_ksef` | Each Polish client's KSeF connection, across the office:… | reads |
| `list_client_people` | A client's own people: its owner and members with what each… | reads |
| `list_clients_bookkeeping_runs` | Where the bookkeeping bot stands with each client the person… | reads |
| `list_office_bots` | The accounting office's own bots for one period: per bot… | reads |
| `list_polish_clients_jpk` | Where each Polish client's JPK_V7 stands, across the office:… | reads |
| `look_up_polish_clients` | Look a list of Polish NIPs up on the White list (Biała lista… | reads |
| `open_office_portal` | Open the accounting office's view: the clients with where each… | reads |
| `prepare_client_jpk` | Prepare a Polish client's JPK_V7 for its owner's approval, as… |  |
| `prepare_client_jpk_signing` | File a Polish client's JPK_V7 as their attorney, step 1 of 3:… |  |
| `remove_client_person` | Take a member's access to a client away. |  |
| `remove_firm_member` | Let a person go from the accounting office: they lose access… |  |
| `request_signed_jpk_upload` | Step 2 of filing a client's JPK_V7 as their attorney: open an… |  |
| `run_office_bot` | Start one of the office's bots now, one run per client, in the… |  |
| `set_client_handlers` | Set who in the office handles one client and who leads it: a… |  |
| `set_member_clients` | Set exactly which clients one person handles, as the Team page… |  |
| `set_office_bot_client_note` | The office's note on one client for one bot: Norman reads it… |  |
| `start_client_company` | A Polish office starts a new sp. z o.o. |  |
| `start_clients_bookkeeping_runs` | Run the bookkeeping bot in the named clients' books for one… |  |
| `submit_client_jpk_signed` | Step 3 of filing a client's JPK_V7 as their attorney: send the… |  |
| `switch_office_bot` | Switch one of the office's bots on or off (owners and… |  |
| `update_client_person_access` | Set what one member of a client may open; the owner's own… |  |
| `update_firm_member` | Change one person's role, access per part of a client's books,… |  |
| `update_office_bot` | Change one of the office's bots (owners and managers): its… |  |

## Integrations

| Tool | What it does | |
| :-- | :-- | :-- |
| `disconnect_integration` | Disconnect only the connection the user explicitly asked to… |  |
| `list_integrations` | List the selected company's connections to services and shops,… | reads |
| `sync_integration` | Import new records once when the user requests a sync. |  |

## Feedback

| Tool | What it does | |
| :-- | :-- | :-- |
| `submit_feedback` | Report a problem with Norman's tools to the Norman team, who… |  |
