# 01 · Project Charter

| | |
|---|---|
| **Project** | IBE Sales & Inventory Analytics |
| **Business** | IBE, a student-run business selling winter car-safety products |
| **Season covered** | Oct 21 – Dec 3, 2024 |

## Background

The company sold six products (Bundle, Gloves, Window Breaker, Ice Scraper, Jumper Cable, Bag) through four channels: Online, In-Person, a campus store (CSU) and a mall pop-up. Sales, stock receipts and product costs were kept in separate Excel sheets.

## Problem statement

> **The problem of** tracking sales and stock in separate spreadsheets
> **affects** the whole IBE team.
> **The impact is that** nobody can see in one place which products make money, which are about to run out, or how much cash is sitting in unsold stock, so decisions are late and based on gut feel.
> **A successful solution would** let the team make restock and selling decisions from one trusted view.

## Objectives

| ID | Objective | Measure of success |
|---|---|---|
| O1 | One trusted source for revenue, gross profit and margin | Report totals match the Excel totals exactly |
| O2 | Flag every selling product at risk of running out before it does | Every product gets a stock status; at-risk products are listed first |
| O3 | Show cash tied up in stock that is not selling | The value of unsold stock is visible on Inventory Health |
| O4 | Show channel and seller performance with fair credit for shared sales | Seller credit for every sale adds up to that sale's revenue |

## Scope

**In scope**
- The 2024 selling season: 6 products, 4 channels
- Sales, customer returns (returned items go back into stock), stock arrivals and seller credit
- A Power BI model and a 4-page report: Sales Overview, Inventory Health, Channels & Team, and Product detail (opened by right-clicking a product)

**Out of scope**
- Demand forecasting
- Placing supplier orders: the report supports the reorder decision; Operations still places orders by hand, outside the report
- Stock counts per location (stock arrivals are not recorded by location)
- Commission or payroll calculations
- Live point-of-sale integration

## Constraints

- Source data is entered by hand in Excel
- Small dataset (75 sales in one season)
- Student team with limited time

## Success measures

IBE ran for the 2024 season only, so success is measured in two parts.

**Checked against the 2024 data**
- Report totals match the Excel totals (UAT TC-01 to TC-03)
- "What do we reorder?" can be answered from the report in under a minute, instead of from manual totals
- Low-stock products (Window Breaker, Bundle, Gloves) and the $110 of unsold stock (Bag) are visible on one page

**Targets for any future season (not measured, because there was no later season)**
- No stockout of Bundle
- The weekly team review runs from the report, not from spreadsheet totals

Related: [Stakeholders](02-stakeholders.md) · [Process maps](03-process-maps.md) · [Requirements](04-requirements.md) · [RAID log](09-raid-log.md)