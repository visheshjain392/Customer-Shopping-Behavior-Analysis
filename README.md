# Customer Shopping Behavior Analysis

A learning portfolio project demonstrating an end-to-end customer analytics workflow: Python data preparation, PostgreSQL business questions, Power BI reporting, and a written report and presentation. The project is intended for practice and portfolio discussion, not presented as a production engagement or measured client outcome.

## Project files

| File | Purpose |
| --- | --- |
| [customer_shopping_behavior.ipynb](customer_shopping_behavior.ipynb) | Python notebook for data preparation, exploration and database connection |
| [customer_shopping_behavior.csv](customer_shopping_behavior.csv) | Dataset referenced by the project; provenance and reuse rights have not been independently verified |
| [customer_shopping_behavior.sql](customer_shopping_behavior.sql) | Ten business questions covering revenue, discounts, purchases, subscription, products and age segments |
| [Customer Behavior Dashboard.pbix](Customer%20Behavior%20Dashboard.pbix) | Existing Power BI report |
| [Business Problem Document.pdf](Business%20Problem%20Document.pdf) | Business question context |
| [Customer Shopping Behavior Analysis.pdf](Customer%20Shopping%20Behavior%20Analysis.pdf) | Existing project report |
| [Customer-Shopping-Behavior-Analysis.pptx](Customer-Shopping-Behavior-Analysis.pptx) | Existing presentation |

## How to review the project

1. Inspect the Python notebook and its dependencies before running any cells. Use a local environment and your own authorized data and database connection; do not expose credentials.
2. Prepare the `customer` table in PostgreSQL with the fields referenced in the SQL file. Execute individual queries and check their outputs; the file is a set of queries, not a migration script. The SQL uses PostgreSQL syntax (for example, `::numeric` and `LIMIT`); compatibility with other database engines has not been verified.
3. Open the existing PBIX file in Power BI Desktop if available. Confirm source credentials, data model, refresh and metric definitions yourself before relying on it.
4. Review the report and presentation against the same validated results.

## SQL review: two examples

### Q6 — percentage of discounted purchases
The existing expression uses integral division before rounding. For example, a synthetic group with one discounted purchase out of three produces 33 rather than 33.33. A suggested PostgreSQL correction is:

```sql
ROUND(
    100.0 * COUNT(*) FILTER (WHERE discount_applied = 'Yes')
    / NULLIF(COUNT(*), 0),
    2
) AS discount_rate
```

This preserves the original all-row denominator; only exact `Yes` counts as a discount, including rows with unknown or null flags in the denominator. If the business wants a known-label-only rate, define that denominator separately. Synthetic groups with one and two discounted purchases out of three returned 33.33% and 66.67% with the corrected expression.

### Q9 — repeat buyers and subscription rate
The existing query counts subscription-status groups among repeat buyers (`previous_purchases > 5`), but does not establish whether their subscription rate is higher than that of customers with zero to five previous purchases. Compare the two cohorts using an agreed valid-record denominator, reporting both rates and cohort sizes. Check the customer/order grain rather than treating duplicate records as independent customers.

In a separate synthetic exercise, 3 of 4 repeat-buyer records subscribed (75%), versus 4 of 8 in the comparison cohort (50%): a 25 percentage-point difference in the fixture, not a causal finding or a result from the repository dataset.

These focused corrections and synthetic checks were exercised separately in a PostgreSQL-compatible WebAssembly runtime. The original SQL, notebook, dataset, report, presentation and PBIX are unchanged; a full native PostgreSQL execution, actual-data reconciliation and Power BI refresh have not been verified.

## Scope and attribution

This is a learning adaptation of [Amlan Mohanty’s Customer Shopping Trends analytics tutorial](https://github.com/amlanmohanty1/customer-trends-data-analysis-SQL-Python-PowerBI) and its [accompanying walkthrough](https://www.youtube.com/watch?v=5PrZvPeUw60). The CSV here matches the tutorial repository’s CSV blob, and the original SQL and earlier instructions overlap with the tutorial. The synthetic Q6 and Q9 QA checks above are separate educational checks, not the tutorial’s actual-data results or proof of a client outcome.

The upstream project identifies its software and associated documentation as MIT-licensed; its full copyright and permission notice is retained in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). The original dataset provenance, downstream reuse rights and any embedded report assets have not been independently established; review their respective terms before reuse or redistribution. No original authorship claim is made for the underlying dataset or walkthrough.
