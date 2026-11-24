# 07 · Requirements Traceability Matrix

A traceability matrix links every problem to what was built to fix it, and to the test that proves the fix works. Each row is a chain:

**Pain point → business need → user story → features → rules → what was built → tests**

How to use it:
- **Left to right:** every problem leads to something built and tested, so nothing is forgotten.
- **Right to left:** if a test fails, the row shows which user story and business need are at risk.
- **When something changes:** find the rule or feature to see which tests need rechecking.

**Status:** To test · Pass · Fail. It is updated after running the [UAT test cases](08-uat-test-cases.md).

## User stories

| Pain point | Business need | User story | Features (functional requirements) | Rules | Built as | Tests | Status |
|---|---|---|---|---|---|---|---|
| P1, P3 | BUS-01 | US-01 Team lead: are we on track? | FR-01, FR-02, FR-03, FR-11, FR-12 | RULE-01, RULE-02, RULE-03 | Sales Overview: summary cards, weekly revenue chart, product table, text summaries; slicers (filters) synced on every page | TC-01, TC-02, TC-03, TC-11, TC-16 | To test |
| P2 | BUS-02 | US-02 Operations: stock status for each product | FR-04, FR-05 | RULE-04, RULE-05, RULE-06, RULE-07, RULE-08, RULE-11, RULE-12, RULE-13 | Inventory Health: stock table with status badges; cards for products to reorder and next product to run out | TC-04, TC-06, TC-08, TC-12, TC-13, TC-14, TC-15, TC-16, TC-18, TC-29 | To test |
| P2 | BUS-02 | US-03 Operations: stock over time vs reorder point | FR-06 | RULE-05 | Inventory Health: stock on hand vs reorder point chart | TC-09, TC-17 | To test |
| P5 | BUS-03 | US-04 Finance: value of unsold stock | FR-07 | RULE-09 | Inventory Health: unsold stock card and product list | TC-05 | To test |
| P4 | BUS-04 | US-05 Sales lead: compare channels and sellers fairly | FR-08, FR-09 | RULE-10, RULE-14 | Channels & Team: channel scorecard, colour-coded grid of sales by location and product, seller chart | TC-07, TC-19 | To test |
| P2 | BUS-02 | US-06 Operations: one product's full history | FR-10 | RULE-05, RULE-07b | Product detail page (right-click a product → Drill through) | TC-10, TC-20 | To test |
| P2, P4, P5 | BUS-04, BUS-05 | US-07 Marketing: when, where and what to promote | FR-02, FR-04, FR-08 | RULE-08 | Sales Overview weekly chart, Channels & Team scorecard, Inventory Health status | TC-21 | To test |
| P4 | BUS-04 | US-08 Sales rep: my credited sales | FR-09 | RULE-10 | Channels & Team: seller chart (by rep ID) | TC-22 | To test |

The report supports the reorder **decision**; placing the order happens outside the report (see [scope](01-project-charter.md#scope)), so it has no row here.

## Non-functional requirements

| Requirement | Supports | How it's checked | Tests | Status |
|---|---|---|---|---|
| NFR-01 Accuracy | All business needs | Totals match the Excel totals | TC-01, TC-02, TC-03 | To test |
| NFR-02 Speed | All business needs | Power BI Performance Analyzer | TC-25 | To test |
| NFR-03 Ease of use | All business needs | Visual review of every page | TC-26 | To test |
| NFR-04 Privacy | BUS-04 | Report pages show rep IDs only; published files are searched for seller names before publishing (RAID I2) | TC-22 | To test |
| NFR-05 Easy to maintain | All business needs | Review of the model in Power BI Desktop | Review (no test case) | To test |
| NFR-06 Up to date | All business needs | Add a sale in the test copy, refresh, and check it appears | TC-27 | To test |

## Data quality checks (from the data dictionary)

| Check | Tests | Status |
|---|---|---|
| Totals match the Excel totals | TC-01, TC-02, TC-03 | To test |
| Every sale's seller credit adds up to 100% | TC-07 | To test |
| No product sold more than it received | TC-28 | To test |
| No sale has more units returned than sold | Excel check (no test case) | To test |
| No (Blank) in the Product or Location slicers | TC-23 | To test |
| No (Blank) seller in the seller chart | TC-24 | To test |

## Coverage check

- Every pain point (P1–P5) appears in at least one row.
- Every business need (BUS-01–BUS-05) appears in at least one row.
- Every user story (US-01–US-08) appears in at least one row.
- Every feature (FR-01–FR-12) appears in at least one row.
- Every rule (RULE-01–RULE-14, including RULE-07b) appears in at least one row.
- Every row has at least one test, review or Excel check.

Related: [Requirements](04-requirements.md) · [Business rules](05-business-rules.md) · [Data dictionary](06-data-dictionary.md) · [UAT test cases](08-uat-test-cases.md)