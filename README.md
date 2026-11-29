# IBE · Sales & Inventory Analytics

Business analysis documentation and report screenshots for a Power BI sales and inventory analytics project for **IBE**, a student-run business selling winter car-safety products. The full Power BI project and source workbook are not included in this repository.

![Sales Overview](screenshots/01-sales-overview.png)

## Video walkthrough

*A short tour of the report: filters, tooltips and drill-through. Click the image to watch it on YouTube.*

[![Watch the video walkthrough on YouTube](https://img.youtube.com/vi/n8KQ9Nu262o/hqdefault.jpg)](https://youtu.be/n8KQ9Nu262o)
## At a glance

| Revenue | Gross profit | Margin | Sales | Units |
|---|---|---|---|---|
| **$4,282** | **$1,970** | **46%** | **75** | **146** |

Season: Oct 21 – Dec 3, 2024 · 6 products · 4 sales channels

## The business problem

The IBE team tracked sales and stock in separate spreadsheets. Nobody could see in one place which products earned the money, which were about to run out, or where cash was sitting in unsold stock, so restock and selling decisions were late and based on gut feel.

## What I built

- **Star-schema semantic model:** Sales and Inventory event tables (facts); Products, Location, Date and Sales Person description tables (dimensions); and a Sales Credit linking table that splits shared sales evenly between sellers.
- **Documented DAX measures** in display folders, including stock on hand for any date, days of stock left, a reorder status based on how fast each product sells, running totals, and text that updates with the filters.
- **Four report pages:** Sales Overview, Inventory Health, Channels & Team, and a Product detail page opened by right-clicking a product (drillthrough). Custom theme, filters synced across pages, the same status colours on every visual, and small charts drawn by DAX measures (SVG).
- **Business analysis documentation:** charter, stakeholders, process maps, requirements, business rules, data dictionary, traceability matrix, UAT test cases and RAID log ([see below](#business-analysis-documentation)).

## What the data showed

- **Bundle drove 87% of revenue but had the lowest margin (43%)**; the other products averaged 63%.
- **3 of 6 products ended the season low on stock:** Window Breaker (2 days of stock left), Bundle (3 days) and Gloves (13 days).
- **$110 of stock (Bag) did not sell all season.**
- **Online brought in 61% of revenue**, while CSU and Mall earned the best margins (56–57%).
- **Best week: Nov 4, $1,032**, or 24% of the season in a single week.

## Recommendations

Based on the end-of-season data:

1. Restock Bundle, Window Breaker and Gloves first. Bundle carried the business, so a Bundle stockout would stop most of the revenue.
2. Review Bundle pricing or component cost. At 87% of revenue, a few points of Bundle margin outweigh every other product.
3. Clear Bag through a discount or by adding it to the Bundle, and stop reordering it.
4. Use the in-person channels to sell high-margin add-ons such as Window Breaker alongside the Bundle.

## Report pages

| Page | Question it answers | Screenshot |
|---|---|---|
| Sales Overview | Is the season profitable, and what drives it? | [View](screenshots/01-sales-overview.png) |
| Inventory Health | What runs out first, and what isn't selling? | [View](screenshots/02-inventory-health.png) |
| Channels & Team | Which channels and sellers perform best? | [View](screenshots/03-channels-team.png) |
| Product detail (right-click a product) | What is one product's full sales and stock history? | [View](screenshots/04-product-detail.png) |

## Business analysis documentation

| # | Document | What it covers |
|---|---|---|
| 01 | [Project charter](docs/01-project-charter.md) | Problem statement, objectives, scope, constraints, success measures |
| 02 | [Stakeholders](docs/02-stakeholders.md) | Who uses the report, who does what (RACI), how needs were gathered, where Marketing and Operations meet |
| 03 | [Process maps](docs/03-process-maps.md) | Before and after processes, pain points, what changes |
| 04 | [Requirements](docs/04-requirements.md) | Business requirements, 8 user stories with acceptance criteria, functional and non-functional requirements, MoSCoW priorities |
| 05 | [Business rules](docs/05-business-rules.md) | 15 rules with plain-language examples, stock-status decision table |
| 06 | [Data dictionary](docs/06-data-dictionary.md) | Tables, relationships, measure folders, data quality checks |
| 07 | [Traceability matrix](docs/07-traceability-matrix.md) | Pain point → business need → user story → feature → rule → what was built → test, with a coverage check |
| 08 | [UAT test cases](docs/08-uat-test-cases.md) | 29 test cases with expected results, defect log |
| 09 | [RAID log](docs/09-raid-log.md) | Risks with likelihood and impact, assumptions, issues, decisions |

## Repository structure

```
├─ README.md
├─ docs/           Business analysis documents (01–09)
└─ screenshots/    Report page images
```

## Project files

The screenshots are previews of the report. The Power BI project (`.pbip`) and source Excel workbook are not included, so the report cannot be opened or refreshed from this repository. See the [data dictionary](docs/06-data-dictionary.md) for the documented model and source-data structure.

## Tools

Power BI Desktop and Service · Power Query · DAX · PBIP / PBIR / TMDL project format · Git
