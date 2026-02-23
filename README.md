# databasesqlknowledgeguide
Database Knowledge Guide is ready. Here's what's built:
6-tab bottom nav (24px icons, active state = top border glow + icon background highlight) covering Dashboard, SQL, Finance, Advanced, Lab, and Notes.
4 full learning modules with expandable concept overviews, syntax-highlighted SQL blocks, 7 inline quizzes with immediate feedback, and key takeaway cards — covering SELECT/filtering, JOINs, aggregation/GROUP BY, and CTEs.
Financial query section with double-entry bookkeeping schema patterns, bank reconciliation UNION ALL pattern, audit trail queries, and YTD vs prior year comparisons using CASE WHEN pivoting.
Advanced topics covering ACID isolation levels with actual transaction SQL, composite/partial/covering index strategies, period-close validation stored procedures, and materialized view patterns with concurrent refresh.
Practice Lab with 3 graded challenges (Beginner → Advanced), a schema reference, textarea query input, reveal-answer toggle, and simulated result preview tables. Plus 5 additional topic hints via custom-styled select dropdown.
Notes section with timestamped grid layout, tag categorization, localStorage persistence, inline edit and delete — all min-height 44px tap targets.
All specs implemented: WCAG AAA contrast ratios, DM Mono + Sora typography system (4 sizes only), 8px grid spacing, clear focus rings, custom select arrow indicator, and PWA service worker via Blob URL for offline capability.
What's covered well:
The app covers the core 80-90% of SQL for financial systems — SELECT, JOINs, aggregation, CTEs, window functions, ACID/transactions, indexing, stored procedures, materialized views, reconciliation patterns, audit trails, time-series queries, and schema normalization for double-entry bookkeeping. That's genuinely solid for most finance analyst, FP&A, or backend finance engineering roles.
What's missing or thin:
Multi-system integration — connecting SQL Server, Oracle, PostgreSQL across different finance platforms (ERP, treasury, banking APIs)
Data warehousing patterns — star schema, fact/dimension tables, slowly changing dimensions (SCD) — critical for financial reporting at enterprise scale
Large dataset handling — partitioning strategies, bulk loading, archival patterns for transaction history tables with 100M+ rows
Regulatory/compliance queries — IFRS 9, Basel III, SOX-specific reporting patterns
Error handling in SQL — TRY/CATCH blocks, deadlock detection, retry logic
Database-specific dialects — the app currently blends PostgreSQL and generic SQL; real finance environments often run Oracle, SQL Server, or Snowflake with meaningful syntax differences
Real query plan reading — EXPLAIN output interpretation is mentioned but not taught interactively
ETL patterns — MERGE/UPSERT statements, idempotent load designs
Data Warehousing — star schema design with fact/dimension tables, SCD Type 2 with point-in-time lookups, range partitioning for 100M+ row tables, and bulk load patterns (COPY/BULK INSERT) with post-load ANALYZE.
SQL Dialects — side-by-side tabbed comparison of PostgreSQL, Oracle, SQL Server, and Snowflake covering date functions, upsert syntax, string aggregation, JSON handling, hierarchical queries, time travel, and secure views. Plus a platform selection guide table.
Multi-System Integration — database links, linked servers, staging tables, foreign data wrappers, and CDC/Kafka patterns with a decision guide.
ETL & Data Pipelines — MERGE statement (SQL standard), PostgreSQL ON CONFLICT UPSERT, 3-layer staging architecture with validation, and idempotent load design.
Error Handling — SQL Server TRY/CATCH with XACT_STATE(), PostgreSQL exception blocks with deadlock retry, and error logging patterns.
Query Plan Reading — interactive visual of fast vs slow plan nodes, EXPLAIN ANALYZE interpretation, and a full optimization checklist.
Regulatory Queries — SOX segregation-of-duties and after-hours detection, IFRS 9 three-stage ECL calculation, Basel III risk-weighted assets, and AML structuring (smurfing) detection.
6 expanded practice labs including multi-currency FX conversion, recursive account hierarchy with depth/path, and 30-day rolling average anomaly detection. Plus 6 additional hints via the selector (SCD history, gap detection, SOX self-approval, AML round-trips, deadlock retry, auto-partitioning).

