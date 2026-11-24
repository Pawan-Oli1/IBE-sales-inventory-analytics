# 07 · Requirements Traceability Matrix

Each row traces a pain point through to what was built and how it was tested.

| Pain point | Business req | User story | Functional req | Rules | Built as | Tests |
|---|---|---|---|---|---|---|
| P1, P3 | BUS-01 | US-01 | FR-01, FR-02, FR-03 | RULE-01 – 03 | Sales Overview: KPI cards, weekly revenue chart, product table | TC-01 – 03 |
| P2 | BUS-02 | US-02 | FR-04, FR-05 | RULE-04 – 08, RULE-12 | Inventory Health: stock table with status badges, KPI cards | TC-04, 06, 08, 12 |
| P2 | BUS-02 | US-03 | FR-06 | RULE-05 | Inventory Health: on hand vs reorder point chart | TC-09 |
| P5 | BUS-03 | US-04 | FR-07 | RULE-09 | Inventory Health: dead-stock KPI | TC-05 |
| P4 | BUS-04 | US-05 | FR-08, FR-09 | RULE-10 | Channels & Team: scorecard, heatmap, seller chart | TC-07 |
| P2 | BUS-02 | US-06 | FR-10 | RULE-05, RULE-07 | Product detail drillthrough page | TC-10 |
| All | All | All | FR-11 | – | Synced slicers on every page | TC-11 |
| All | All | All | FR-12 | – | Narrative measures in titles and takeaways | Visual review |

Related: [Requirements](04-requirements.md) · [UAT test cases](08-uat-test-cases.md)
