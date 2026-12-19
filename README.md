# Text-to-SQL test on a 1,000+ table Snowflake database

22 questions with expected results, used to compare Snowflake Cortex Agent and schemagate on the same database.
Shared so anyone can run their own setup (for example Cortex Sense, Business Ontology, CoCo descriptions) and compare.

## The database

- One Snowflake database, 12 business schemas, 1,038 tables (sales, orders, invoices, purchasing, support, and so on), plus archive, backup, staging and legacy copies.
- The data is synthetic. No real people or companies.
- Available as a Snowflake share (zero-copy). Ask in the Reddit thread or email support@schemagate.app with your account identifier and region.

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
