# Synthetic catalogue benchmark

Each phase used 8 virtual users for 60 seconds against 50,000 synthetic products. Four searches per detail request. The lab raises the IP rate limit. Baseline ran first. Cache warming and shared CPU can affect the comparison. These figures describe one isolated run.

|Phase|Requests/s|HTTP p95 ms|HTTP failures|Payload checks passed|SQL calls|Mean SQL ms|Blocks read / hit|Plan execution ms|
|---|---:|---:|---:|---:|---:|---:|---:|---:|
|before|278.92|45.29|0.00%|100.00%|16745|26.095|0 / 16217827|33.206|
|after|1755.59|7.30|0.00%|100.00%|105341|1.658|0 / 6799703|2.860|

SQL timing aggregates product reads from pg_stat_statements. The plan is a separate representative search. The second phase adds a partial GIN trigram index. Review the plans for index usage and repeat with reversed ordering before drawing conclusions.

The representative EXPLAIN ANALYZE plan changed from a sequential scan to a bitmap index scan with a bitmap heap scan. Both phases served product reads from shared buffers. This run used PostgreSQL 16, k6 0.55 and the NestJS API in local Docker containers. The search terms were selective synthetic markers. Production capacity and write overhead remain unmeasured.

The same isolated run passed 40 service races covering duplicate captures, cash switches and duplicate cancellations. A PostgreSQL dump restored into a second database on the same server matched all public table row fingerprints, including 50,000 products and 40 orders.
