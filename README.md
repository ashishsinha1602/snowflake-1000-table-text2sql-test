# Text-to-SQL test on a 1,000+ table Snowflake database

22 questions with expected results, used to compare Snowflake Cortex Agent and schemagate on the same database.
Shared so anyone can run their own setup (for example Cortex Sense, Business Ontology, CoCo descriptions) and compare.

## The database

- One Snowflake database, 12 business schemas, 1,038 tables (sales, orders, invoices, purchasing, support, and so on), plus archive, backup, staging and legacy copies.
- The data is synthetic. No real people or companies.
- The full schema and data are in the `database` folder of this repo, so you can load it into your own account. No share and no access to our account is needed.

## Load the database into your account

You need SnowSQL or the Snowflake CLI (anything that can run `PUT`). Clone the repo and run this from the repo folder, in a new empty database:

```sql
create database TEXT2SQL_TEST;
use database TEXT2SQL_TEST;

-- 1. tables with their primary keys: one file per schema
!source database/01_tables/CRM.sql
!source database/01_tables/FIN.sql
!source database/01_tables/HR.sql
!source database/01_tables/INV.sql
!source database/01_tables/IT.sql
!source database/01_tables/LOG.sql
!source database/01_tables/MFG.sql
!source database/01_tables/MKT.sql
!source database/01_tables/PROC.sql
!source database/01_tables/SALES.sql
!source database/01_tables/STG.sql
!source database/01_tables/SVC.sql

-- 2. upload the data files (gzipped CSV, one per table)
create or replace stage PUBLIC.LOAD_STG;
put file://database/data/CRM/*.csv.gz   @PUBLIC.LOAD_STG/CRM/   auto_compress=false;
put file://database/data/FIN/*.csv.gz   @PUBLIC.LOAD_STG/FIN/   auto_compress=false;
put file://database/data/HR/*.csv.gz    @PUBLIC.LOAD_STG/HR/    auto_compress=false;
put file://database/data/INV/*.csv.gz   @PUBLIC.LOAD_STG/INV/   auto_compress=false;
put file://database/data/IT/*.csv.gz    @PUBLIC.LOAD_STG/IT/    auto_compress=false;
put file://database/data/LOG/*.csv.gz   @PUBLIC.LOAD_STG/LOG/   auto_compress=false;
put file://database/data/MFG/*.csv.gz   @PUBLIC.LOAD_STG/MFG/   auto_compress=false;
put file://database/data/MKT/*.csv.gz   @PUBLIC.LOAD_STG/MKT/   auto_compress=false;
put file://database/data/PROC/*.csv.gz  @PUBLIC.LOAD_STG/PROC/  auto_compress=false;
put file://database/data/SALES/*.csv.gz @PUBLIC.LOAD_STG/SALES/ auto_compress=false;
put file://database/data/STG/*.csv.gz   @PUBLIC.LOAD_STG/STG/   auto_compress=false;
put file://database/data/SVC/*.csv.gz   @PUBLIC.LOAD_STG/SVC/   auto_compress=false;

-- 3. load every table, then add the foreign keys
!source database/02_load.sql
!source database/03_foreign_keys.sql
```

`database/tables.csv` lists every table with its row count, so you can check the load.

This gives you the database as Cortex Agent saw it: with 1,026 primary keys and 22 foreign keys, and no comments.
I loaded these files into an empty database and compared all 1,038 tables with the original: same rows, same columns, same keys.
For the copy schemagate ran on, drop every primary key and skip `03_foreign_keys.sql`.

## Files

- `questions.jsonl`: the 22 questions. Each has `expected_results`: one or more accepted result sets (rows of values). T3.1 to T3.3 are one 3-turn conversation. N5 has no expected rows: the data needed is not in the database, and the right answer says so.
- `rules.txt`: 4 business rules given to both systems as instructions (test orders, deleted customers, net revenue, live tables).
- `results_round2.jsonl`: what each system returned in round 2: right or wrong, tokens, seconds, the SQL it wrote and the first 20 rows.

## How answers were checked

Each answer's rows were compared with the expected result sets (row order ignored unless the question asks for an order).
Three answers were checked by hand, noted in `hand_check`: W56 and B15 (Cortex returned the right numbers in a different form) and N5.

## Round 2 setup (19 Dec 2026)

- Same 22 questions, same 4 rules, same model (gemini-3.8-flash) on both sides, one run each.
- Cortex Agent: one hand-written semantic view on the 24 core tables (155 column descriptions, 24 joins, 6 filters, 6 metrics), plus auto-generated views over all tables. No Cortex Sense, no Business Ontology.
- schemagate: no semantic view. Its copy of the database had every primary key, foreign key and comment removed.

| | Cortex Agent | schemagate |
|---|---|---|
| Right answers | 21 of 22 | 22 of 22 |
| Tokens per question | about 342k | about 44k |
| Time per question | about 31 s | about 37 s |

One run each, so treat the numbers as a single measurement, not a benchmark.

## Deeper questions (21 Dec 2026)

A Reddit reader asked about nested queries across 5+ tables, so here are 6 more questions that need 5 to 8 tables each.

- `questions_deep.jsonl`: the 6 questions with expected results.
- `results_deep.jsonl`: what schemagate returned: 6 of 6 right, about 45k tokens per question. 5 of the 6 queries are nested.

Same no-keys database, same 4 rules in `rules.txt` and same model as round 2. One run. The questions and expected results were written by the maker of schemagate, before the run. Cortex Agent was not run on these.
`screenshots/6_tables_nested.png` shows X6 asked in the app, on an install that covers 685 tables.
