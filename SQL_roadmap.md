# SQL Roadmap for BI Developers by Isaac Golan

SQL is the bridge between raw data and trusted BI. This roadmap builds reporting ready SQL for Power BI, Microsoft Fabric and data warehouse work.

Disclosure: Isaac Golan is the Udemy instructor for linked courses and earns revenue from paid enrollments. No free coupon is offered here. No exam result is promised.

Free Exam Skills Map: https://isaac-golan.kit.com/pl300dp700skillsmap

All Isaac Golan links: https://beacons.ai/isaacgolan

## Phase 1. Query Foundations With Business Grain

1. State grain before writing query: one row means what.
2. Select only columns needed for business question.
3. Filter with intent and document date logic.
4. Sort only when reader needs order.
5. Check row counts before and after every join.

Evidence: one query with grain statement, row count check and business question written in plain English.

## Phase 2. Joins, Keys and Duplicate Control

1. Learn inner join, left join and full outer join with business examples.
2. Check key uniqueness before joining fact to dimension.
3. Find duplicates with group by and having.
4. Deduplicate without deleting business truth.
5. Keep audit columns for source and load time.

Evidence: one duplicate investigation with cause, fix and validation query.

## Phase 3. Window Functions and Analytical SQL

1. Rank customers, products and regions with row number and rank.
2. Build running totals with sum over partition.
3. Find latest record per key with row number.
4. Compare current period with prior period using lag.
5. Explain partition and order in plain English.

Evidence: five window function queries with expected result written before running each query.

## Phase 4. Data Quality Checks and Reconciliation

1. Check null keys, orphan keys and negative amounts.
2. Reconcile source totals with reporting totals.
3. Test date coverage and missing days.
4. Validate status values against allowed list.
5. Write checks that fail loudly when data breaks.

Evidence: one data quality checklist with pass and fail examples.

## Phase 5. Dimensional Tables and Reporting Ready Outputs

1. Build fact table with measures and foreign keys.
2. Build dimension tables with business names.
3. Add date dimension with fiscal and calendar attributes.
4. Prepare Gold style reporting table from messy source data.
5. Document table contract: grain, key, freshness target, owner and consumers.

Evidence: one reporting ready table contract plus validation totals.

## Phase 6. SQL Path to Power BI and Microsoft Fabric

1. Feed clean SQL tables into Power BI semantic model.
2. Compare SQL totals with DAX measure totals.
3. Move reporting logic into Gold layer in Microsoft Fabric.
4. Parameterize environment values in pipelines.
5. Secure reporting tables with roles and permissions.

Evidence: one SQL to Power BI validation note and one Fabric Gold table plan.

## SQL Evidence Checklist

1. One grain statement per query.
2. One duplicate control investigation.
3. Five window function queries.
4. One data quality checklist.
5. One reporting table contract.
6. One reconciliation between SQL total and BI total.

Learn Build Master.
Isaac Golan, Online BI Academy
