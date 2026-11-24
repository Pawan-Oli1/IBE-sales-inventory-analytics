# 05 · Business Rules

A **requirement** says what the report must do. A **business rule** is a definition or policy the business follows, whether or not a report exists. For example, "revenue is counted after returns" is a rule.

Each rule below is written in plain words, has an expert who knows it best, and names the Power BI measure that calculates it. A rule change is then made in one place. Measure names are shown exactly as they appear in Power BI, so some use technical terms.

**Expert** = the person who knows the rule best and explains it. The **team lead** gives final approval on every rule (see [Stakeholders](02-stakeholders.md)).

| ID | Rule | Expert | Measure in Power BI |
|---|---|---|---|
| RULE-01 | **Revenue is counted after returns:** (units sold − units returned) × the price on the sale. Returns are recorded on the original sale row, so they reduce revenue on the original sale date. *Relies on assumption [A4](09-raid-log.md#assumptions)* | Finance | `Revenue` |
| RULE-02 | **Cost** = units sold after returns × the product's purchase price. **Gross profit** = revenue − cost. *Relies on assumption [A1](09-raid-log.md#assumptions): cost stays the same all season* | Finance | `COGS`, `Gross Profit` |
| RULE-03 | **Margin %** = gross profit ÷ revenue | Finance | `Gross Margin %` |
| RULE-04 | **All stock is one shared pool**, not held by location. Filtering by location never changes stock numbers. *Relies on assumption [A2](09-raid-log.md#assumptions)* | Operations | `Units Sold to Date`, `Days of Supply` (both ignore the Location filter) |
| RULE-05 | **Stock on hand at a date** = units received up to that date − units sold after returns up to that date. Returned items go back into stock on the original sale date, because returns are recorded on the sale row. It is a balance, so it is never added up across dates. *Relies on assumptions [A4](09-raid-log.md#assumptions) and [A7](09-raid-log.md#assumptions)* | Operations | `Units On Hand` |
| RULE-06 | **Selling season** = first sale to last sale, across all products. **Daily pace** = units sold after returns ÷ selling days in the selected period | Operations | `Selling Window Days`, `Avg Daily Units Sold` |
| RULE-07 | **Days of stock left** = stock on hand ÷ daily pace. Blank when nothing has sold | Operations | `Days of Supply` |
| RULE-07b | **Days of stock left on the Product detail page** = stock on hand ÷ (units sold after returns up to the selected date ÷ days from the first sale to that date). With the whole season selected it equals RULE-07; with a date filter the two can differ | Operations | `Days of Supply to Date` |
| RULE-08 | **Stock status** follows the decision table below. Urgent = 14 days or fewer. Reorder applies only under 30 days. Both numbers are set inside `Stock Status`. *The 14 days relies on assumption [A3](09-raid-log.md#assumptions): restock takes about two weeks* | Operations | `Stock Status` |
| RULE-09 | **Unsold stock** = products with stock on hand and no sales (after returns) in the selected period, valued at purchase price | Finance | `Dead Stock Value @ Cost`, `Dead Stock Products` |
| RULE-10 | **Shared sales are split evenly** between their sellers, so each sale's credit adds up to 100% | Sales lead | `Seller Credited Revenue` (uses the table that links each sale to its sellers) |
| RULE-11 | **Share of stock sold** = units sold after returns up to a date ÷ units received up to that date | Operations | `Sell-Through %` |
| RULE-12 | **Products to reorder** = the number of products whose status is Out of stock, Urgent or Reorder. The report flags them; placing the order stays a manual step | Operations | `Products to Reorder` |
| RULE-13 | **Next product to run out** = the selling product with the fewest days of stock left | Operations | `Next Product to Run Out` |
| RULE-14 | **Top seller** = the rep ID with the most credited revenue (after shared sales are split) | Sales lead | `Top Seller` |

## RULE-08 decision table

Read from the top. The first row that matches decides the status.

| # | Units on hand | Days of stock left | At or below reorder point? | Status |
|---|---|---|---|---|
| 1 | 0 or less | any | any | **Out of stock** |
| 2 | more than 0 | 14 or fewer | any | **Urgent** |
| 3 | more than 0 | more than 14, under 30 | yes | **Reorder** |
| 4 | more than 0 | blank (nothing sold) | any | **No sales** |
| 5 | anything else | | | **OK** |

**Why days of stock left, and not only the reorder point:** a fixed reorder point ignores how fast a product sells. A slow seller can sit below its reorder point and still last 30 days or more, so it stays *OK* (row 5) instead of triggering an order that isn't needed.

## Worked examples

| Rule | Example |
|---|---|
| RULE-01 | 3 sold, 1 returned, price $20 → revenue = (3 − 1) × $20 = **$40** |
| RULE-02 | 2 units sold after returns, purchase price $12 → cost = **$24** |
| RULE-03 | Season gross profit $1,970 ÷ revenue $4,282 = **46%** margin |
| RULE-04 | Filter the report to Mall → units on hand **stay the same** as for all locations |
| RULE-05 | 30 received, 18 sold and 2 of those returned by Nov 10 → 30 − (18 − 2) = **14** on hand on Nov 10 |
| RULE-06 | 22 units sold after returns over a 44-day season → daily pace = **0.5 units a day** |
| RULE-07 | 10 on hand, 2 units sold a day → **5 days** of stock left → Urgent (row 2) |
| RULE-07b | On Product detail with Nov 15 selected, the pace is measured from the first sale up to Nov 15 only |
| RULE-08 | At the end of the season, Window Breaker had about **2 days** left → **Urgent** |
| RULE-09 | Bag had stock but sold nothing all season → **$110** of unsold stock |
| RULE-10 | $60 sale by two sellers → **$30** each. By three sellers → **$20** each |
| RULE-11 | 20 received, 15 sold after returns → **75%** of stock sold |
| RULE-12 | At the end of the season, Window Breaker, Bundle and Gloves were Urgent → **3** products to reorder |
| RULE-13 | Window Breaker had the fewest days left → **"Window Breaker (2 days)"** |
| RULE-14 | The rep with the highest credited revenue after splits is shown by **rep ID** |

## How the rules are checked

1. **Plain words plus an example** for every rule (table above), so the expert can confirm it.
2. **Team lead approval** for each rule.
3. **Totals match the Excel totals:** revenue, units and number of sales. See [UAT test cases](08-uat-test-cases.md) TC-01 to TC-03.
4. **Every row of the RULE-08 decision table gets its own test case** in UAT.
5. **Edge cases get their own tests:** a sale where every unit was returned, stock that never sold, a sale shared by two or more sellers, and a product with no sales.
6. **Changing a threshold:** 14 and 30 are set inside `Stock Status`. The Product detail page's `Cover Target Days` measure also holds 30, so change both together and update this document.

Results are recorded in the [UAT test cases](08-uat-test-cases.md).

Related: [Requirements](04-requirements.md) · [Process maps](03-process-maps.md) · [Data dictionary](06-data-dictionary.md) · [RAID log](09-raid-log.md)