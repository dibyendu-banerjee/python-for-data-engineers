# 6. Testing, packaging, and operations

Production readiness includes tests, clear logs, dependency management, and controlled resource use. This lesson uses pytest; install it with `python -m pip install pytest`.

## Unit-test pure logic

```python
# transforms.py

def normalize_name(value: str) -> str:
    normalized = " ".join(value.split()).strip()
    if not normalized:
        raise ValueError("name cannot be blank")
    return normalized
```

```python
# test_transforms.py
import pytest
from transforms import normalize_name


def test_normalize_name_collapses_whitespace():
    assert normalize_name("  Ada   Lovelace ") == "Ada Lovelace"


def test_normalize_name_rejects_blank():
    with pytest.raises(ValueError, match="cannot be blank"):
        normalize_name("   ")
```

Run `python -m pytest`. Tests cover expected behavior and an important edge case. Keep tests deterministic and avoid depending on a live API or production database.

## Integration-test a temporary database

Use pytest's `tmp_path` fixture to isolate files. Test the public pipeline behavior end to end: provide a small fixture, run the load, query the database, and assert expected rows. Temporary test data avoids modifying a developer's real output.

## Logging

```python
import logging

logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(name)s %(message)s")
logger = logging.getLogger(__name__)
logger.info("Loaded %d records from %s", 25, "orders.csv")
```

Use structured, contextual messages with counts and run IDs. Avoid logging secrets, full sensitive records, or personally identifying fields. Log exceptions with stack traces at the layer that can provide useful context; do not log-and-hide a failure.

## Type hints and project layout

```text
my_pipeline/
  pyproject.toml
  src/my_pipeline/
    __init__.py
    transforms.py
    pipeline.py
  tests/
    test_transforms.py
```

Type hints document interfaces and enable static analysis. A `pyproject.toml` records project metadata and development dependencies; pin or lock dependencies according to the team's deployment process. Build and install the project in a clean environment before release.

## Concurrency and performance

- Profile before optimizing; identify whether time is spent in Python, I/O, SQL, or network waits.
- Use generators and chunked reads for bounded-memory processing.
- Threading or `asyncio` can help with many I/O waits, but require rate limits, timeouts, cancellation, and error handling.
- CPU-heavy pure Python may need multiprocessing or a vectorized/native library; account for serialization and memory costs.
- Concurrency can reorder writes. Preserve deterministic keys and transaction boundaries.

## Deployment checklist

1. Reproduce the run from documented inputs and configuration.
2. Run unit and integration tests in CI.
3. Package dependencies reproducibly and keep credentials out of images and logs.
4. Add timeouts, bounded retries, health/freshness metrics, and alerts.
5. Deploy with least privilege and a documented rollback/replay plan.

## Capstone

Build a daily orders pipeline: ingest CSV, validate its schema, normalize timestamps, load to SQLite, and emit a daily aggregate. Include unit and integration tests, row-count logging, an idempotent rerun, a failure example, and a README explaining setup, configuration, and recovery.