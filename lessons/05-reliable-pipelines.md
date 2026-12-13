# 5. Reliable pipelines

A pipeline extracts data, transforms it, and loads results (ETL); alternatively, it loads raw data first and transforms it later (ELT). A reliable pipeline has explicit inputs, outputs, validation, observability, and a recovery strategy.

## Separate the stages

```python
from pathlib import Path
import csv
import sqlite3


def extract(path: Path) -> list[dict[str, str]]:
    with path.open(newline="", encoding="utf-8") as file:
        return list(csv.DictReader(file))


def transform(rows: list[dict[str, str]]) -> list[tuple[int, float]]:
    transformed = []
    for row in rows:
        order_id = int(row["order_id"])
        amount = float(row["amount"])
        if amount < 0:
            raise ValueError(f"Negative amount for order {order_id}")
        transformed.append((order_id, amount))
    return transformed


def load(database: Path, rows: list[tuple[int, float]]) -> None:
    with sqlite3.connect(database) as connection:
        connection.execute("""
            CREATE TABLE IF NOT EXISTS order_totals (
                order_id INTEGER PRIMARY KEY,
                amount REAL NOT NULL CHECK (amount >= 0)
            )
        """)
        connection.executemany(
            "INSERT OR REPLACE INTO order_totals (order_id, amount) VALUES (?, ?)",
            rows,
        )


def run(source: Path, database: Path) -> None:
    rows = transform(extract(source))
    load(database, rows)
```

Small functions isolate I/O from business rules. This demo stores a full file in memory; for large inputs, stream and batch rows. `INSERT OR REPLACE` is appropriate only if a later record fully supersedes the earlier row; choose merge semantics deliberately.

## Idempotency

An idempotent run can be retried without creating duplicate or inconsistent output. Common techniques include stable natural keys, unique constraints, deterministic upserts, and transactional replacement of a partition. Do not use the current time or random IDs as the only deduplication key.

For a daily partition, a robust pattern is: stage and validate the new partition, then replace that partition in one transaction. If a run fails before commit, the prior valid partition remains available. Keep a run record with source identifier, start/end time, row counts, and outcome.

## Incremental extraction

A watermark (for example, the last successfully processed update timestamp) can limit future reads. Advance it only after the load succeeds. Account for late-arriving or updated records with an overlap window, deduplication, or source-provided change sequence. A timestamp alone may not uniquely order records; use a stable tie-breaker when necessary.

## Configuration and secrets

```python
import os
from pathlib import Path

source = Path(os.environ.get("SOURCE_FILE", "data/orders.csv"))
database = Path(os.environ.get("DATABASE_FILE", "data/warehouse.db"))
```

Configuration belongs outside the transformation logic. Environment variables are a simple local interface; credentials should come from a secret manager in production. Validate required configuration at startup and fail clearly rather than using a silent fallback.

## Operational questions

- What is the expected schedule and maximum run duration?
- How are retries bounded, and which errors are retryable?
- Can a rerun duplicate data or overwrite good output?
- How are row counts, rejected rows, freshness, and schema changes observed?
- How can a bad load be rolled back or replayed from immutable raw data?
- Are logs free of credentials and sensitive personal data?

## Practice

Extend the sample to process a large file in batches. Add a batch identifier, transactionally load it, and prove that running the same batch twice gives the same final table. Simulate an invalid row and verify that no partial batch is committed.