# DP 700 Roadmap by Isaac Golan

DP 700 tests architecture judgment, not button memory. This roadmap builds Microsoft Fabric production judgment for BI developers, SQL developers and data engineers.

Disclosure: Isaac Golan is the Udemy instructor for the linked DP 700 course and earns revenue from paid enrollments. No free coupon is offered here. No exam result is promised.

Free Exam Skills Map: https://isaac-golan.kit.com/pl300dp700skillsmap

Paid DP 700 course: https://www.udemy.com/course/microsoft-fabric-data-engineering-hands-on-bootcamp/?referralCode=70135D0F5C7D2CE9A44C

## Phase 1. Microsoft Fabric Platform Map

1. Learn capacities, workspaces, items and permissions.
2. Understand OneLake storage and compute engines.
3. Learn Git integration and deployment pipelines.
4. Draw where data lands, where it transforms and where users consume it.

Evidence: one Fabric platform diagram with workspace, OneLake, Lakehouse, Warehouse, pipeline and Power BI.

## Phase 2. Medallion Architecture

1. Bronze holds raw landed data with minimal change.
2. Silver cleans, conforms, deduplicates and enforces keys.
3. Gold serves business ready tables for reporting and analysis.
4. For every table state grain, key, freshness target and owner.
5. Never report from Bronze.

Evidence: one Bronze to Silver to Gold flow with grain, key, freshness target and owner for each layer.

## Phase 3. Lakehouse and Warehouse Decisions

1. Choose Lakehouse for files, flexible schema, Spark and notebooks.
2. Choose Warehouse for SQL discipline, stored procedures and governed reporting tables.
3. Use hybrid pattern when boundaries are explicit.
4. Check shortcuts before copies.
5. Prepare clean Gold before Direct Lake.

Evidence: one decision note for a real workload with Lakehouse, Warehouse or hybrid choice and reason.

## Phase 4. Ingestion and Transformation

1. Use pipelines for movement and scheduling.
2. Use Dataflows Gen2 for Power Query shaping.
3. Use notebooks for code first Spark transformation.
4. Use SQL scripts and stored procedures for warehouse patterns.
5. Parameterize paths, dates and environment values early.

Evidence: one parameterized pipeline with source, target, date window and environment values listed.

## Phase 5. Security, Governance and Performance

1. Design workspace roles and item permissions.
2. Learn row level security and column level security.
3. Use sensitivity labels and endorsement.
4. Monitor pipeline failures and refresh failures.
5. Watch capacity consumption and throttling risk.
6. Test Direct Lake fallback risk with clean Gold tables.

Evidence: one security test and one Direct Lake readiness checklist for Gold tables.

## DP 700 Evidence Checklist

1. One medallion diagram.
2. One Bronze to Silver to Gold flow.
3. One parameterized pipeline.
4. One security test.
5. One semantic model from Gold.
6. One error log with architecture decision and reason.

## Fourteen Day Sprint

1. Day 1: Fabric platform map and error log setup.
2. Day 2: Bronze landing contract.
3. Day 3: Silver cleaning and conformed keys.
4. Day 4: Gold star schema design.
5. Day 5: Lakehouse or Warehouse decision note.
6. Day 6: shortcuts before copies review.
7. Day 7: review and repair weakest theme.
8. Day 8: pipeline build with parameters.
9. Day 9: Dataflows Gen2 compared with notebooks and SQL.
10. Day 10: security and permission test.
11. Day 11: semantic model from Gold.
12. Day 12: Direct Lake readiness and capacity review.
13. Day 13: timed practice and error log review.
14. Day 14: final evidence pack and next sprint plan.

Learn Build Master.
Isaac Golan, Online BI Academy
