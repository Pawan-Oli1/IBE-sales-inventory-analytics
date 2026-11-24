# 08 · UAT Test Cases

**UAT (user acceptance testing)** is the final check before a report is approved. The people who will use it go through real tasks and confirm it does what they need. Each test below has steps to follow, the result you should see, and a place to record **Pass** or **Fail**.

## Before you start

- **Where tests run:** on the local Power BI project. This repository contains only documentation and screenshots, not the Power BI project, the DAX measures or the data.
- **Full season:** expected values are for the full 2024 season with all filters cleared, unless a step says otherwise.
- **Excel comparison:** tests marked *(Excel)* compare the report with sums calculated in the source workbook.
- **Test copy:** tests marked *(Test copy)* need changed data. **Never edit the real workbook.** Instead:
  1. Save a copy of the workbook named `..._TEST.xlsx`.
  2. Copy the Power BI project (the `.pbip` file and both folders) into a new folder.
  3. Open the copied project → **Home → Transform data ▾ → Data source settings → Change Source**, and point it to the TEST workbook.
  4. Make the change in the TEST workbook, then click **Refresh** in Power BI.

## Test cases

| TC | What it checks | Covers | Steps | Expected result | Result |
|---|---|---|---|---|---|
| TC-01 | Revenue matches Excel | US-01, RULE-01, NFR-01 | *(Excel)* Clear all filters on Sales Overview. In Excel, sum (Sold − Returned) × Unit Price | $4,282 in both | |
| TC-02 | Number of sales and units match Excel | US-01, NFR-01 | *(Excel)* Compare Transactions and Units Sold (after returns) with Excel's row count and sum of (Sold − Returned) | 75 sales, 146 units in both | |
| TC-03 | Profit and margin | US-01, RULE-02, RULE-03, NFR-01 | *(Excel)* Read Gross Profit and Gross Margin %. In Excel, sum (Sold − Returned) × Purchase Price for cost | Gross profit $1,970, margin 46%, cost $2,312 | |
| TC-04 | Urgent status | US-02, RULE-07, RULE-08 row 2 | Inventory Health → find Window Breaker | Status Urgent, about 2 days of stock left | |
| TC-05 | Unsold stock value | US-04, RULE-09 | Inventory Health → read the unsold stock card | $110, listing Bag | |
| TC-06 | Products to reorder | US-02, RULE-12 | Inventory Health → read Products to Reorder | 3 flagged for reordering (Window Breaker, Bundle, Gloves) | |
| TC-07 | Shared sales split evenly | US-05, RULE-10 | Channels & Team → find a sale with two sellers; compare total seller credited revenue with total revenue | Each seller gets 50%; total seller credit = total revenue | |
| TC-08 | Stock is one shared pool | US-02, RULE-04 | Inventory Health → set Location = Mall → read units on hand | Same as with all locations | |
| TC-09 | Stock on a past date | US-03, RULE-05 | *(Excel)* Set the date range to end on Nov 10. Pick one product. In Excel: received up to Nov 10 − (sold − returned) up to Nov 10 | Report and Excel show the same units on hand | |
| TC-10 | Product detail page opens | US-06 | Right-click Bag → **Drill through → Product detail**, then click Back | Page shows Bag only; Back returns to the original page | |
| TC-11 | Filters synced across pages | US-01, FR-11 | Change the date range on Sales Overview, then open each other page | Same date range on every page | |
| TC-12 | Product with no sales | US-02, RULE-08 row 4 | Inventory Health → find Bag | Days of stock left is blank; status **No sales**, not Urgent | |
| TC-13 | Out of stock status | RULE-08 row 1 | *(Test copy)* Pick a product with status OK. Add a sale for all its remaining units. Refresh | Status **Out of stock**; Products to Reorder goes up by 1 | |
| TC-14 | Reorder status | RULE-08 row 3 | *(Test copy)* Pick a product with more than 14 and under 30 days of stock left (adjust its sales if none). Set its Reorder Point at or above its stock on hand. Refresh | Status **Reorder** | |
| TC-15 | OK status below the reorder point | RULE-08 row 5 | *(Test copy)* Pick a product with 30+ days of stock left. Set its Reorder Point above its stock on hand. Refresh | Status stays **OK**, because it will still last 30+ days | |
| TC-16 | Sale where every unit was returned | US-01, US-02, RULE-01, RULE-05 | *(Test copy)* Note the product's units on hand. Set one sale's Returned Quantity equal to its Sold Quantity. Refresh | That sale adds $0 revenue and 0 units sold but still counts as 1 transaction. The product's units on hand go up by the returned units. Totals still match Excel | |
| TC-17 | Reorder line shows only for one product | US-03 | Inventory Health → stock over time chart with no product selected, then select Gloves | No reorder line at first; the line appears at Gloves' reorder point once selected | |
| TC-18 | Next product to run out | RULE-13 | Inventory Health → read Next Product to Run Out | Window Breaker (2 days) | |
| TC-19 | Top seller | RULE-14 | Channels & Team → compare the Top Seller card with the seller chart | Same rep ID as the longest bar | |
| TC-20 | Days of stock left match between pages | RULE-07b | Full season selected. Note Bundle's days of stock left on Inventory Health, then drill through to Product detail | Both show about 3 days | |
| TC-21 | Marketing can see when and where to promote | US-07 | Sales Overview → highest week. Channels & Team → channel ranked first by revenue. Inventory Health → statuses | Best week: Nov 4 ($1,032). Top channel: Online (61% of revenue). Urgent products visible | |
| TC-22 | Sellers shown by rep ID | US-08, NFR-04 | Channels & Team → seller chart and Top Seller card; check every page | Each rep's credited revenue shown by rep ID; no real names on any page | |
| TC-23 | No unmatched products or locations | Data check | Open the Product and Location slicers | No **(Blank)** option in either | |
| TC-24 | No unmatched seller names | Data check | Channels & Team → seller chart | No **(Blank)** seller | |
| TC-25 | Pages load quickly | NFR-02 | Power BI Desktop → **View → Performance analyzer → Start recording → Refresh visuals** on each page | Every visual loads in under 3,000 ms | |
| TC-26 | Status not shown by colour alone | NFR-03 | Check every status badge on Inventory Health and Product detail | Each badge shows an icon and the word (e.g. "Urgent"); colours match on both pages | |
| TC-27 | New data appears after refresh | NFR-06 | *(Test copy)* Add one new sale to the TEST workbook. Refresh | Transactions = 76; revenue goes up by that sale's amount | |
| TC-28 | No product sold more than it received | Data check | Inventory Health → check units on hand for every product, for the full season and at a few earlier dates | No negative units on hand | |
| TC-29 | Share of stock sold | RULE-11 | *(Excel)* Pick one product. In Excel: (sold − returned) ÷ received | Report matches Excel (to 1 decimal place) | |

## If a test fails

1. Record it in the defect log below: what failed and what you saw.
2. Fix the report or the data.
3. Run the test again.
4. Update the **Status** column in the [traceability matrix](07-traceability-matrix.md).

## Defect log

| ID | Test | What went wrong | Fix | Retest result |
|---|---|---|---|---|
| | | | | |

Related: [Traceability matrix](07-traceability-matrix.md) · [Business rules](05-business-rules.md) · [Data dictionary](06-data-dictionary.md)