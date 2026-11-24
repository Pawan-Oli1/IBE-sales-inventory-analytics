# 04 · Requirements

Requirements describe what the report must do. They go from the big picture down to the details:

| Level | What it means | Example |
|---|---|---|
| Business requirement | What the business needs to achieve | Stop running out of products that are selling |
| User story | What one person needs, and why | As operations, I want a stock status for each product… |
| Functional requirement | A feature the report must have | A stock status badge for each product |
| Non-functional requirement | How well the report must work: accuracy, speed, privacy | Each page loads in under 3 seconds |

## Business requirements

| ID | Business requirement | Pain point |
|---|---|---|
| BUS-01 | Know whether the season is profitable and what drives profit | P1, P3 |
| BUS-02 | Stop running out of products that are selling | P2 |
| BUS-03 | Reduce cash tied up in products that do not sell | P5 |
| BUS-04 | Understand channel and seller performance, with fair credit | P4 |
| BUS-05 | Plan promotions around sales patterns and available stock | P2, P5 |

## User stories

A user story follows the pattern: *As a [who], I want [what], so that [why].*

| ID | User story | Supports | Acceptance criteria (how we know it's done) |
|---|---|---|---|
| US-01 | As the **team lead**, I want revenue, gross profit and margin for any period, so that I know if we are on track | BUS-01 | Totals are calculated after returns and match the Excel totals. Changing the date on one page changes it on every page |
| US-02 | As **operations**, I want a stock status for each product, so that I know what to reorder before we run out | BUS-02 | Status follows the [stock status rule](05-business-rules.md#rule-08-decision-table). Window Breaker shows Urgent |
| US-03 | As **operations**, I want to see a product's stock over time against its reorder point, so that I can see how quickly it is heading toward the point where I need to order | BUS-02 | The line stops at the last sale date. The reorder line appears only when one product is selected |
| US-04 | As **finance**, I want the value of stock that is not selling, so that I know how much cash is stuck and can decide whether to discount it | BUS-03 | Unsold stock is valued at what we paid for it. Bag = $110 |
| US-05 | As the **sales lead**, I want to compare channels and sellers fairly, so that I put sellers where they sell best | BUS-04 | A shared sale is split evenly between its sellers. Total seller credit = total revenue |
| US-06 | As **operations**, I want to open one product's full history, so that I can check its sales and stock before placing an order | BUS-02 | Right-click a product → Drill through → Product detail opens with filters kept. Back returns to the original page |
| US-07 | As **marketing**, I want sales by channel and by week alongside stock status, so that I promote the right products at the right time without causing stockouts | BUS-04, BUS-05 | The weekly chart shows the best week. The channel scorecard ranks channels by revenue and margin. Inventory Health shows which products are too low to promote |
| US-08 | As a **sales rep**, I want to see my credited sales, so that I know how I'm doing | BUS-04 | The seller chart shows each seller's credited revenue by rep ID. A shared sale is split evenly between its sellers |

### Example: US-02 acceptance criteria in Given / When / Then form

**Given** = the starting situation · **When** = what the user does · **Then** = what they should see

- **Given** a product with 0 units in stock, **when** I open Inventory Health, **then** its status is *Out of stock*.
- **Given** a product that will run out within 14 days at its current sales pace, **when** I open Inventory Health, **then** its status is *Urgent*.
- **Given** a product at or below its reorder point with more than 14 but fewer than 30 days of stock left, **when** I open Inventory Health, **then** its status is *Reorder*.
- **Given** a product with stock but no sales, **when** I open Inventory Health, **then** its status is *No sales*, not *Urgent*.
- **Given** a product that matches none of the above, **when** I open Inventory Health, **then** its status is *OK*.

## Functional requirements

Priority uses **MoSCoW**: **Must** = needed for launch · **Should** = important · **Could** = nice to have · **Won't** = not in this version.

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Summary cards for revenue, gross profit, margin, transactions and units | Must |
| FR-02 | Weekly revenue trend with an average line | Should |
| FR-03 | Product table with each product's share of revenue and margin | Should |
| FR-04 | Stock status badge for each product | Must |
| FR-05 | How many days of stock are left, and the next product to run out | Must |
| FR-06 | Stock on hand over time against the reorder point | Should |
| FR-07 | Value of unsold stock and the list of unsold products | Must |
| FR-08 | Channel scorecard and a colour-coded grid of sales by location and product | Should |
| FR-09 | Seller credited revenue, with shared sales split evenly | Should |
| FR-10 | Product detail page: right-click a product to open its full history (drillthrough) | Could |
| FR-11 | Date, product and location slicers (filters) synced across pages | Should |
| FR-12 | Text summaries in titles and panels that update with the filters | Could |

**Won't have (this version):**
- Demand forecasting
- Placing supplier orders (the report supports the reorder decision; ordering stays a manual step)
- Row-level security (each seller seeing only their own sales)
- Marketing campaign tracking (there is no campaign or spend data; see RAID log I4)

## Non-functional requirements

| ID | Category | Requirement | How it's checked |
|---|---|---|---|
| NFR-01 | Accuracy | Report totals match the Excel totals exactly | UAT test cases TC-01 to TC-03 |
| NFR-02 | Speed | Each page loads in under 3 seconds in the Power BI Service | Power BI Performance Analyzer (TC-25) |
| NFR-03 | Ease of use | Status is never shown by colour alone (icon + text); status colours are the same on every page | Visual review of every page (TC-26) |
| NFR-04 | Privacy | A public version shows rep IDs only, on the report pages and in every file published in this repository | Report pages: TC-22. Published files: search for seller names before publishing (RAID log I2) |
| NFR-05 | Easy to maintain | Most measures have a description, and measures are grouped into display folders; the project is saved as PBIP so changes can be tracked in Git | Review of the model in Power BI Desktop |
| NFR-06 | Up to date | Data is refreshed after new sales and stock arrivals are logged in Excel | Add a sale in the test copy, refresh, and check it appears (TC-27) |

Related: [Stakeholders](02-stakeholders.md) · [Process maps](03-process-maps.md) · [Business rules](05-business-rules.md) · [Traceability matrix](07-traceability-matrix.md) · [UAT test cases](08-uat-test-cases.md)