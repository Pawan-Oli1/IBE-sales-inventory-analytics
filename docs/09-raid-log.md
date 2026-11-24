# 09 · RAID Log

A RAID log tracks four things a project needs to keep an eye on:

- **Risk** – something that **might** go wrong
- **Assumption** – something we believe is true but haven't proven
- **Issue** – a problem that exists **now**
- **Decision** – a choice that was made, and why

## Risks

Likelihood and impact are rated Low, Medium or High, so the biggest risks stand out.

| ID | Risk | What could happen | Likelihood | Impact | How we reduce it |
|---|---|---|---|---|---|
| R1 | Typing errors when sales are entered by hand in Excel | Wrong totals and wrong stock status | Medium | High | Dropdown lists in the workbook; run TC-01, TC-02 and TC-03 after every refresh |
| R2 | A seller's name is misspelled, so the link between Sales Person and Sales Credit breaks | That seller's sales drop out of the seller chart | Medium | Medium | Link on Sales Representative ID instead of the name; check with TC-24 |
| R3 | With only 75 sales, the daily pace swings from week to week | Status can flip between Urgent and OK | High | Medium | Treat the 14- and 30-day lines as guidance; review status weekly |
| R4 | Marketing promotes a product that is low on stock | The product runs out during the promotion and sales are lost | Medium | High | Marketing checks Inventory Health before promoting (US-07, TC-21) |
| R5 | Nobody refreshes the data after new sales are entered | The report shows old numbers, leading to wrong reorder decisions | Medium | High | Refresh after each data entry (NFR-06, TC-27); if the report is reused, set up scheduled refresh in the Power BI Service |
| R6 | Only one person knows how the model works | Nobody can fix or change the report if that person leaves | High | Medium | These documents, a description on most measures, the full project saved as PBIP files, and the DAX measures published in this repository |
| R7 | Days of stock left can differ between Inventory Health and Product detail when a date filter is set | Users see two different numbers and lose trust in the report | Low | Medium | Explained in RULE-07b; TC-20 checks they match with the full season selected |

## Assumptions

| ID | Assumption | Used by | How to confirm | Status |
|---|---|---|---|---|
| A1 | Purchase cost stays the same for the whole season | RULE-02 | Compare purchase prices on supplier invoices across the season | Unconfirmed |
| A2 | All stock is held in one shared pool, not by location | RULE-04 | Confirm with operations that stock moves between locations as needed | Unconfirmed |
| A3 | Restocking takes about two weeks, so 14 days of stock left is the Urgent line | RULE-08 | Ask the supplier how long delivery takes; compare past order and arrival dates | Unconfirmed |
| A4 | Returns are recorded on the original sale | RULE-01, RULE-05 | The Sales table stores Returned Quantity on each sale row ([Data dictionary](06-data-dictionary.md)) | Confirmed |
| A5 | Every sale and stock arrival was recorded in Excel | All measures | Compare Excel totals with cash and bank records and supplier delivery notes | Unconfirmed |
| A6 | Products keep selling at the same pace as so far | RULE-07, RULE-07b, RULE-08, RULE-13 | In a future season, compare predicted run-out dates with when products actually run out | Unconfirmed |
| A7 | Returned items are in sellable condition and go back into stock | RULE-05, RULE-06, RULE-11 | Ask whoever handled returns whether returned items were put back on sale | Unconfirmed |

## Issues

| ID | Issue | Owner | Status |
|---|---|---|---|
| I1 | The Location relationship linked on the location name instead of the Location Key | Operations (me) | **Resolved:** Model view shows Location links to Sales on Location Key |
| I2 | Real seller names are stored in the Sales Person table of the Power BI model and in the Excel workbook. The same names link Sales Person to Sales Credit | Operations (me) | **Resolved for this repository:** only the DAX measures file is published, and it was searched for every seller's name before publishing. **Open for any public release of the full project:** replace the names with rep IDs in the model and the workbook together, then rerun TC-22 and TC-24 ([NFR-04](04-requirements.md)) |
| I3 | The 14-day and 30-day lines are typed into the `Stock Status` measure (and 30 also into `Cover Target Days`), because there is no supplier lead-time field | Operations (me) | **Open:** a future version could add a lead-time column to the Products sheet |
| I4 | There is no marketing spend or campaign data, so the report can't show which promotions paid off | Marketing | **Open:** a future version could add a campaign sheet with dates and cost |

## Decisions

| ID | Decision | Why | Decided by |
|---|---|---|---|
| D1 | Stock status uses days of stock left as well as the reorder point | A fixed reorder point ignores how fast a product sells | Team lead |
| D2 | Shared sales are split evenly between sellers | No seller is counted twice, and seller credit adds up to revenue | Team lead |
| D3 | Revenue is reported after returns | It matches the money the business actually kept | Team lead |
| D4 | Stock is treated as one shared pool | Stock arrivals are not recorded by location | Team lead |
| D5 | Urgent = 14 days or fewer; Reorder only under 30 days | 14 days is about the restock time (A3); 30 days avoids ordering products that will last | Team lead |
| D6 | The report shows rep IDs, not seller names | Protects sellers' privacy (NFR-04) | Team lead |
| D7 | The report supports the reorder decision; placing orders stays a manual step | Keeps the project within its [scope](01-project-charter.md#scope) | Team lead |

Related: [Project charter](01-project-charter.md) · [Stakeholders](02-stakeholders.md) · [Requirements](04-requirements.md) · [Business rules](05-business-rules.md) · [Data dictionary](06-data-dictionary.md) · [UAT test cases](08-uat-test-cases.md)