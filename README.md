# NIBM Data Engineering — Lab 03 starter (classroom revision)

Lecture 04: incremental ingestion and change capture. Follow the separate LMS PDF.
Previous Lab 02 dbt models are supplied complete. Use a fresh `nyc_taxi_lab03` database.

All data are bundled synthetic CSV fixtures in `data/samples/` (three months, a zone lookup,
and corrected January). No TLC download or archive backfill is needed. `setup` copies
missing files into the ignored `data/raw/` cache and loads reference zones. `stage-correction`
replaces only the working January file. `restore-samples` restores working files but does
not change the database; use a fresh dedicated database for a complete replay.

From the root, copy `.env.example` to `.env`, configure credentials, create the database,
run `uv sync --project etl`, `uv sync --project dbt`, then:

```
uv run --project etl python etl/cli.py setup
```

Implement four TODOs using the PDF: decision policy, atomic write, bounded range loop,
CDC applier. Run `uv run --project etl python -m unittest discover -s tests -p "test_*.py"`.
The untouched starter deliberately fails four policy tests and the new pipeline TODOs.
The final expected sample totals after correction are 6 trips and 103.00 in fares.

Clear inherited DB_HOST, DB_PORT, DB_NAME, DB_USER, DB_PASSWORD before dbt; run
`dbt debug` with the root `.env` and verify the connection fields before `dbt build`.
For CDC, run `sql/cdc_demo/setup.sql`, then `reset.sql` before seeding. Customer IDs
are immutable. The demo assumes sequential source transactions and one consumer.

Track bundled synthetic fixtures and code; never commit the working cache, credentials,
virtual environments, or LMS materials. Dependency installation may require internet;
the lab data path does not. The separate optional integration script needs a fresh
`nyc_taxi_lab03_test` database. No real TLC data or full historical archive is required.


## Lab 03 - Implementation Results

Completed on: 13 December 2026

### Implementation Status

- TODO 1: Incremental loading decision policy - Completed
- TODO 2: Atomic monthly replacement - Completed
- TODO 3: Bounded range loading - Completed
- TODO 4: Atomic CDC event application - Completed

### Incremental Ingestion Results

| Source month | Loaded trips | Total fare |
|---|---:|---:|
| January 2024 (corrected) | 2 | 33.00 |
| February 2024 | 2 | 40.00 |
| March 2024 | 2 | 30.00 |
| Total | 6 | 103.00 |

- LOAD, SKIP and REPLACE operations verified.
- Bounded backfill and repeated execution verified.
- Simulated ingestion failure recorded successfully.
- Transaction rollback preserved previously loaded data.
- Corrected January file successfully replaced.
- No discrepancies between raw data and the success ledger.

### dbt Results

- dbt version: 1.9.4
- PostgreSQL adapter: 1.9.0
- Models successfully built: 5
- Data tests passed: 12
- Total successful operations: 17/17
- Warnings: 0
- Errors: 0
- Raw, Core and Marts reconciled: 6 trips and 103.00 fares.
- Unknown pickup location handled correctly.

### Change Data Capture (CDC)

- Trigger-based change capture implemented.
- Timestamp watermark and tie-breaker paging exercised.
- INSERT, UPDATE and DELETE events captured.
- Atomic target updates and checkpoint advancement implemented.
- Checkpoint rollback and successful retry verified.
- Final source and target reconciliation returned zero discrepancies.

| Metric | Final result |
|---|---:|
| Source customers | 3 |
| Target customers | 3 |
| Change events | 6 |
| Final checkpoint | 6 |

Final target customers:

| Customer ID | City |
|---|---|
| 101 | Colombo |
| 102 | Matara |
| 104 | Negombo |

### Final Testing

- Python unit tests: 9/9 passed.
- dbt build and tests: 17/17 passed.
- CDC source-to-target discrepancies: 0.
- CDC target-to-source discrepancies: 0.

The required sample-based Lab 03 implementation
was completed using the bundled synthetic datasets.