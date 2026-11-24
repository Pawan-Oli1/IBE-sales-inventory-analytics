# 03 · Process Maps

A process map shows the steps people follow and the decisions they make.

- **As-is** = how it worked **before** the report
- **To-be** = how it works **with** the report

How to read the diagrams: rectangles are steps, diamonds are decisions, and the cylinder is the Power BI model. A **dotted line** is a manual step that happens outside the report. **P1–P5** mark where each pain point happens.

## As-is (before the report)

```mermaid
flowchart LR
  A[Seller makes a sale] --> B[Logs it in Excel sales sheet]
  B --> E["Totals added up by hand (P1)"]
  B --> K["Shared sale: who gets credit is unclear (P4)"]
  E --> N["No view of margin (P3)"]
  C[Stock arrives] --> D[Logged in Excel inventory sheet]
  D --> U["Unsold stock not noticed (P5)"]
  E --> F{"Running low? (P2)"}
  D --> F
  F -->|yes, by gut feel| G[Reorder]
  F -->|no| H[Wait and check again]
```

### Pain points

| ID | Pain point |
|---|---|
| P1 | Sales totals are late and easy to get wrong |
| P2 | Running out of a product is noticed only after it has happened |
| P3 | No view of margin by product or channel |
| P4 | Credit for sales made by two sellers is unclear |
| P5 | No view of cash sitting in stock that is not selling |

## To-be (with the report)

```mermaid
flowchart LR
  A["Seller logs sale (and any return) in Excel"] --> R[Refresh in Power BI]
  C[Stock arrival logged in Excel] --> R
  R --> M[(Power BI model)]
  M --> I[Inventory Health sets stock status]
  I --> Q{Stock status?}
  Q -->|Out of stock, Urgent or Reorder| PD[Operations checks Product detail]
  PD -.->|manual step| O["Operations places the order (outside the report)"]
  Q -->|No sales| X[Discount it or add it to the Bundle]
  Q -->|OK| W[Review weekly]
  M --> OV[Sales Overview]
  OV --> TL[Team lead sets focus]
  M --> CH["Channels & Team"]
  CH --> MK[Marketing plans promotions]
  I --> MK
```

The report supports the reorder decision; Operations places the order by hand, outside the report (see [scope](01-project-charter.md#scope)). Marketing uses both Channels & Team **and** Inventory Health, so promotions are planned around what is actually in stock. The five stock statuses are defined in the [stock status rule](05-business-rules.md#rule-08-decision-table).

### What changes

| Pain point | Before | After |
|---|---|---|
| P1 | Totals added up by hand, late and error-prone | Totals calculated by the report after returns, and checked against the Excel totals |
| P2 | Reorder by gut feel, after running out | Reorder decision from a stock status based on how many days of stock are left |
| P3 | No view of margin | Margin by product and channel on Sales Overview and Channels & Team |
| P4 | Credit for shared sales was unclear | Shared sales split evenly between sellers by rule |
| P5 | Unsold stock not noticed | Value of unsold stock shown on Inventory Health |

Related: [Project charter](01-project-charter.md) · [Stakeholders](02-stakeholders.md) · [Requirements](04-requirements.md) · [Business rules](05-business-rules.md)