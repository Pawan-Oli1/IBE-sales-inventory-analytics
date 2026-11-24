# 06 · Data Dictionary

A data dictionary lists every table in the model: what each row means, the main columns, and how the tables connect.

## Where the data comes from

One Excel workbook (sales, stock arrivals and products), loaded with **Power Query** (Power BI's data loading tool) and refreshed by hand after new data is entered. The workbook and the full Power BI project, including the DAX measures file, are **not** included in this repository. Report screenshots are in [`../screenshots/`](../screenshots/).

## How the model is shaped

The model is a **star schema**:

- **Event tables** (facts) record things that happened: a sale or a stock arrival.
- **Description tables** (dimensions) describe them: which product, which location, which day, which seller.
- **A linking table** (bridge) connects sales to sellers, because one sale can have more than one seller.

The event tables sit in the middle and the description tables surround them, so the diagram looks like a star.

## Tables

| Table | Type | Each row is… | Main columns | Notes |
|---|---|---|---|---|
| Sales | Event | One sale | Transaction ID, Date, Product ID, Location Key, Sales Person, Sold Quantity, Returned Quantity, Unit Price | Returns are stored on the original sale row, and returned items go back into stock ([RULE-01](05-business-rules.md), [RULE-05](05-business-rules.md)). Seller credit comes from Sales Credit, not this table |
| Inventory | Event | One stock arrival | Product ID, Receipt Date, Quantity Received | No stock counts per location ([RULE-04](05-business-rules.md)). Hidden from report view; used by measures |
| Products | Description | One product | Product ID, Product Name, Product Type, Purchase Price, Sell Price, Reorder Point | Holds cost, price and reorder point |
| Location | Description | One sales channel | Location Key, Location | Online, In-Person, CSU (campus store), Mall (mall pop-up) |
| Date | Description | One day | Date, Day of Week, Week, Week Start, Month, Year | Hidden number columns (Day of Week Number, Month Number) sort days and months in calendar order |
| Sales Person | Description | One sales rep | Sales Representative ID, Sales Person | Stores real names, which are not published in this repository; the report shows rep IDs only ([NFR-04](04-requirements.md), RAID I2) |
| Sales Credit | Linking | One seller on one sale | Transaction ID, Sales Person, Credit Share | Credit shares add up to 100% for each sale ([RULE-10](05-business-rules.md)). Hidden from report view |
| _Measures | Holder | – | All measures, grouped into display folders | Holds no data; the model file is not included in this repository |

## Relationships

How to read them:
- **1** = each value appears once on this side (each product is listed once in Products).
- **Many** = the value can appear many times on this side (one product appears in many sales).
- **Filters flow one way**, from the 1 side to the many side. Picking a product filters its sales; picking a sale doesn't filter the product list.

| From (1 side) | To (many side) | Joined on | Notes |
|---|---|---|---|
| Products | Sales | Product ID | |
| Products | Inventory | Product ID | |
| Location | Sales | Location Key | |
| Date | Sales | Date | |
| Date | Inventory | Date → Receipt Date | |
| Sales | Sales Credit | Transaction ID | |
| Sales Person | Sales Credit | Sales Person (name) | Joined on the name, so a misspelled name breaks the link (RAID R2) |

Because filters flow one way, choosing a seller filters **seller credited revenue** but not the other sales measures. This is by design: seller performance is measured only through credit.

```mermaid
erDiagram
  Products ||--o{ Sales : "Product ID"
  Products ||--o{ Inventory : "Product ID"
  Location ||--o{ Sales : "Location Key"
  Date ||--o{ Sales : "Date"
  Date ||--o{ Inventory : "Date to Receipt Date"
  Sales ||--o{ "Sales Credit" : "Transaction ID"
  "Sales Person" ||--o{ "Sales Credit" : "Sales Person name"
```

## Measure display folders

Display folders group measures so they are easy to find in Power BI.

| Folder | What's in it |
|---|---|
| 1 Sales | Revenue, units, transactions, average sale value, share of revenue |
| 2 Profitability | Cost (`COGS`), gross profit, margin %, profit per unit |
| 3 Inventory | Stock on hand, share of stock sold, days of stock left, stock status, unsold stock, next product to run out |
| 4 Channels & Team | Location share, online figures, seller credited revenue, active sellers, top seller |
| 5 Narratives | Text for titles, subtitles and takeaways that updates with the filters |
| 6 Formatting | Colours, status badges and small charts drawn by measures |
| Product detail page | `Revenue to Date`, `Days of Supply to Date`, `Net Stock Change`, `Stock After Sale` and the other measures used only on the drillthrough page |

Most measures have a description inside the model. [Business rules](05-business-rules.md) explains each rule in plain words.

## Data quality checks

| Check | Why it matters | How to check |
|---|---|---|
| Revenue, units and number of sales match the Excel totals | Nothing was lost or counted twice when loading | Compare the Sales Overview cards with Excel sums (UAT TC-01 to TC-03) |
| Every sale's seller credit adds up to 100% | Seller credit then adds up to total revenue | Total seller credited revenue = total revenue (UAT TC-07) |
| No product sold more than it received | Catches missed stock arrivals or typing errors | No product shows negative units on hand in Inventory Health (UAT TC-28) |
| No sale has more units returned than sold | A typing error here would make revenue negative | In Excel, filter for Returned Quantity greater than Sold Quantity; no rows should appear |
| Every sale matches a product, location and date | Catches wrong IDs or typos in Excel | No **(Blank)** option appears in the Product or Location slicers (UAT TC-23) |
| Every seller name matches the Sales Person table | Catches misspelled names (RAID R2) | No **(Blank)** seller appears in the seller chart (UAT TC-24) |

Related: [Business rules](05-business-rules.md) · [Process maps](03-process-maps.md) · [Requirements](04-requirements.md) · [RAID log](09-raid-log.md)