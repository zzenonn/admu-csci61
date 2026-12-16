# Module 06 addendum — Apache Hive, Data Formats and Catalog Foundations

Example initial run `m06-run-1`. Use the generic run brief and filled series profile. The supervisor must supply the actual worktree, branch, base commit, lab binding and authorization before launch.

## Purpose and scope

Explain how SQL becomes distributed analytical work, why file layout changes scan cost, and how table metadata connects storage to later catalogs. Preserve M06-B01 through M06-B09 from `openspec/changes/add-module-06-hive-formats-catalogs/`.

The sequence can expand topic groups into several slides; no fixed slide count is required. Added explanation belongs in the content plan. Resolve changed mandatory scope before freezing.

## Topics and required visuals

1. Hive as SQL abstraction and HiveQL.
2. Driver, compiler, query plan, execution engine, metastore and SerDe.
3. Managed/external tables, partitions and pruning, buckets and joins.
4. Text, CSV, JSON, SequenceFile, RCFile, Avro, ORC and Parquet, with historical roles distinguished from present recommendations.
5. Row/column storage, compression, splittability, projection and predicate pushdown.
6. Catalog metadata: location, schema, partitions and statistics.
7. Qualified comparisons with conventional relational databases and managed services.

Required visuals: an editable SQL → driver/compiler → plan → execution-engine diagram with metastore and SerDe relationships; a partition path such as `sales/year=2026/month=01/`; and row/column layouts using the same sample records to explain projection and scan pruning. Introduce each comparison before revealing its figure.

## Sources and reuse

The approved outline and M06 change define scope. The supplied “Introduction to Apache Hive” deck is a depth reference only: no copied wording, sequence, slides or images. Use current public Apache Hive documentation, format specifications and official managed-service documentation for factual claims. Record exact source pages, dates, versions and verification in `sources.md`.

Older design text permitting broad old-deck image reuse is superseded by the author's Modules 3+ restriction. Reconcile that text before freeze; preserve the teaching content.

## Practical and notes

Use one exclusive lab environment with the profile's Rocky Linux/Java/Hadoop baseline. If it inherits a completed installation, verify versions, ownership and daemon state before reuse; inherited installation evidence does not verify the new query procedure.

Before freezing the practical, identify a current Hive release documented to support the selected Hadoop and Java pair. Retain release-note evidence and a smoke result. If the pair is unsupported, present numbered options with evidence and a recommended compatible pair; obtain the needed baseline decision instead of silently changing versions.

Verify a local metastore, HiveServer2 and Beeline; query reproducible JSON logs; create external and partitioned tables; show pruning in `EXPLAIN`; compare text and Parquet scans on equivalent inputs and queries. Retain real bytes-read or timing observations and qualify caching and startup effects. ORC may add depth but does not silently replace required Parquet coverage.

Athena, Dataproc and EMR comparisons use current official documentation and are marked not run unless execution is separately authorized and evidenced.

Write `lecture-notes/06-hive-formats-catalogs/README.md` in slide order, with verified installation/query steps, actual output excerpts, failures/fixes and sources. Deliver lab files under `labs/06-hive-formats-catalogs/`.

## Closing and references

Recap kicker: “Closing”; assertion title and 3–4 takeaways.

Bridge: “Next: Transactional processing with HBase” (Module 7).

Revisit pointer: Hive metadata leads to Iceberg/lakehouses in Module 10 and enterprise governance/catalogs in Module 13. Follow the recap with a short End sign-off.

Current later numbering is Module 9 stream processing, 10 lakehouses, 11 cloud analytics, 12 medallion, 13 governance/catalogs, 14 orchestration, 15 serving, 16 zero-ETL, 17 DuckDB and 18 generative AI. Distinguish stream processing from Hadoop Streaming.

## Ownership and finish

Own this module's change, slides, notes, labs and M06 verification rows. Use a supervisor-owned row fragment if the shared verification map is being edited concurrently. Shared outline, theme, harness and other modules remain read-only.

Repair clear factual, wording, slide/notes and layout findings in the loop, including P2s with P0/P1s. Correct slides and notes together and check neighbouring slides for the same Hive or format claim. Record only scope or spec changes, version or tool choices, image licensing, contradictions between author rules, or fixes needing evidence the run cannot produce in `QUESTIONS-m06.md`.

Follow the shared termination policy's `final_p2_pass` after acceptance. Deliver the bounded terminal report, exact selected candidate, final-pass disposition, all unresolved findings and evidence requests, label-free author sheets and report-only goldfish observations. This addendum specifies intended work; it does not claim completed lab or review evidence.
