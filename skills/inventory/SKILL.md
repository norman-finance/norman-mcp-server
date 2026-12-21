---
name: inventory
description: Keep the company's stock of goods and close the year with a stock count (Inventur, spis z natury, inventura). Use when the user asks what is in stock or what it is worth, wants purchases or sales to update the stock, mentions Lager, Warenbestand, magazyn, remanent, zásoby or a stock count, or closes a year that has goods.
version: 1.0.0
metadata:
  openclaw:
    emoji: "\U0001F4E6"
    homepage: https://norman.finance
    requires:
      mcp:
        - norman-finance
---

Norman keeps the catalog's goods in one warehouse at the moving weighted average purchase cost. Stock quantities can be fractional. Unit costs, line values, totals and changes are in minor currency units. The separate posting proposal gives its amount in major units.

## Checking stock

- Call `get_stock` with `as_of` for a historical or future day. The default is today. Show the item, SKU, quantity, average cost, value and total in the company's currency. Use the returned values because the displayed average is rounded.
- Resolve items in `negative` before prefilling a count. Look for a missing receipt or opening balance. Confirm any correction with the owner.
- Read `regime`. German EÜR and Austrian E/A-Rechnung expense goods when paid and need no stock count.

## Starting the stock

Use `list_products` with product_type GOODS and create missing goods with `create_product`. Ask the owner for opening quantities and net purchase costs or take them from the last count. Enter them once with `record_stock_movements` as `opening`.

## Recording movements

1. Call `find_stock_documents` for purchases and sales. Follow `nextOffset` as `offset` with unchanged filters until it is null. Check `review` on each page. Ask about the physical movement behind a purchase correction or withdrawn sale and reconcile the listed movement IDs. A price correction or cancellation alone does not move stock.
2. Match each goods line to a catalog product. Leave out services, freight and fees. Confirm uncertain matches with the owner.
3. For purchases use `in` with the net unit cost in cents. Use `unitPrice` when `priceIsNet` is true. Check the original document and VAT rate for OCR prices. Confirm any supplier return separately and enter only the verified quantity change manually.
4. For shipments use `out` without a cost. Record separate delivery notes on their delivery dates. Skip the corresponding invoice lines for the same products. Check `linkedDeliveries`, `recorded` and `recordedViaDelivery`. For a sales credit note, confirm that goods actually came back before using `in` at the item's average cost.
5. Call `record_stock_movements` with the document source, `source_id` from documentId and `source_line` from line. Report created, skipped and refused rows. If `review` reports `delivery_quantity_mismatch`, compare the invoiced and delivered quantities and look for another delivery note. Do not book the whole invoice again.

## Closing the year

1. Call `create_inventory_count` with the date and reason. In Poland a KPiR count is also due on 1 January, at the start, on a change of partners and on closing the business.
2. Ask for the physical quantities and use `set_inventory_count_lines`. Include zero when none was found. Omit the price for a journal average. An explicit lower valuation persists across quantity edits. Pass `unit_price` as null to restore the average.
3. Show the quantities, journal values, counted values and total. After the owner confirms the sheet, call `finalize_inventory_count`. If the journal changed, review and reconfirm the affected rows. A final count closes that day and all earlier dates. Reopen newest first with approval. Reopening removes stock adjustments only. Reconcile any ledger entries separately.
4. Follow `bookkeeping` for the final count. For Polish KPiR, convert the closing total from grosze to PLN for PIT and JPK_PKPIR. It is the next year's opening stock.
5. For Polish full books check 330/731 and `create_polish_manual_posting`. For a German balance sheet check the stock and stock change accounts and `create_annual_close_entry`. Show the date, accounts, amount and currency, check for existing entries and obtain separate owner approval. Use `posting.toolArguments` directly. Its `amount` is already in PLN or EUR. Never pass `amountCents` or `change`. Add the correct draft's `annual_close_id` for Germany and keep `DOMESTIC_NO_VAT`.
6. If `posting.tool` is null, make no tool call. For Czech full books the 132/504 suggestion applies only under method B. Confirm the method with the accountant and record any entry manually outside Norman.
7. Use `get_inventory_count_file` for the PDF to sign (spis z natury, Inventurliste or inventurní soupis).

## Limits

One warehouse. There are no separate stock documents (PZ, WZ, MM) or JPK_MAG yet. Cost of goods sold is not posted automatically.
