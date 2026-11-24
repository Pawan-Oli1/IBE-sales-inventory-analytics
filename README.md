# IBE · Sales & Inventory Analytics

Business analysis documentation and report screenshots for a Power BI sales and inventory analytics project for **IBE**, a student-run business selling winter car-safety products. The full Power BI project and source workbook are not included in this repository.

![Sales Overview](screenshots/01-sales-overview.png)

## At a glance

| Revenue | Gross profit | Margin | Sales | Units |
|---|---|---|---|---|
| **$4,282** | **$1,970** | **46%** | **75** | **146** |

Season: Oct 21 – Dec 3, 2024 · 6 products · 4 sales channels

## The business problem

The team tracked sales and stock in separate spreadsheets. Nobody could see in one place which products earned the money, which were about to run out, or where cash was sitting in unsold stock, so restock and selling decisions were late and based on gut feel.

## What I built

- **Star-schema semantic model:** Sales and Inventory facts; Products, Location, Date and Sales Person dimensions; a Sales Credit bridge table that splits shared sales fairly between sellers.
- **Documented DAX measures** in display folders, including an as-of-date stock balance, days of supply, a velocity-aware reorder status, running totals and dynamic narrative text.
- **Four report pages:** Sales Overview, Inventory Health, Channels & Team, and a Product detail drillthrough. Custom theme, synced slicers, status colours shared across visuals, and SVG micro-charts generated in DAX.
- **Business analysis documentation:** charter, stakeholders, process maps, requirements, business rules, data dictionary, traceability matrix, UAT test cases and RAID log ([see below](#business-analysis-documentation)).

## What the data showed

- **Bundle drives 87% of revenue but has the lowest margin (43%)**; the other products average 63%.
- **3 of 6 products need restocking now:** Window Breaker (2 days of supply), Bundle (3 days), Gloves (13 days).
- **$110 of stock (Bag) did not sell all season.**
- **Online brought in 61% of revenue**, while CSU and Mall earned the best margins (56–57%).
- **Best week: Nov 4, $1,032**, or 24% of the season in a single week.

## Recommendations

1. Restock Bundle, Window Breaker and Gloves now. Bundle carries the business, so a Bundle stockout stops most of the revenue.
2. Review Bundle pricing or component cost. At 87% of revenue, a few points of Bundle margin outweigh every other product.
3. Clear Bag through a discount or by adding it to the Bundle, and stop reordering it.
4. Use the in-person channels to sell high-margin add-ons such as Window Breaker alongside the Bundle.

## Report pages

| Page | Question it answers | Screenshot |
|---|---|---|
| Sales Overview | Is the season profitable, and what drives it? | [View](screenshots/01-sales-overview.png) |
| Inventory Health | What runs out first, and what isn't selling? | [View](screenshots/02-inventory-health.png) |
| Channels & Team | Which channels and sellers perform best? | [View](screenshots/03-channels-team.png) |
| Product detail (drillthrough) | What is one product's full sales and stock history? | [View](screenshots/04-product-detail.png) |

## Business analysis documentation

| # | Document | What it covers |
|---|---|---|
| 01 | [Project charter](docs/01-project-charter.md) | Problem statement, objectives, scope, constraints, success measures |
| 02 | [Stakeholders](docs/02-stakeholders.md) | Stakeholder register, RACI, elicitation techniques |
| 03 | [Process maps](docs/03-process-maps.md) | As-is and to-be processes, pain points |
| 04 | [Requirements](docs/04-requirements.md) | Business requirements, user stories with acceptance criteria, functional and non-functional requirements, MoSCoW |
| 05 | [Business rules](docs/05-business-rules.md) | 14 rules, worked examples and stock-status decision table |
| 06 | [Data dictionary](docs/06-data-dictionary.md) | Tables, relationships, measure folders, data quality checks |
| 07 | [Traceability matrix](docs/07-traceability-matrix.md) | Pain point → requirement → rule → visual → test |
| 08 | [UAT test cases](docs/08-uat-test-cases.md) | 29 test cases with expected results, defect log |
| 09 | [RAID log](docs/09-raid-log.md) | Risks, assumptions, issues, decisions |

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
