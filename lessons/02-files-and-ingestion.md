# 2. Files and ingestion

Ingestion is the boundary between external data and your program. File paths, encodings, malformed rows, and changing schemas are common sources of failure.

## Paths and text files

```python
from pathlib import Path

input_path = Path("data") / "notes.txt"
input_path.parent.mkdir(parents=True, exist_ok=True)
input_path.write_text("first line\nsecond line\n", encoding="utf-8")
text = input_path.read_text(encoding="utf-8")
print(text)
```

`pathlib.Path` composes paths correctly across operating systems. Specify encoding for portable text handling. For large files, stream instead of loading the entire file into memory:

```python
with Path("data/notes.txt").open(encoding="utf-8") as file:
    for line_number, line in enumerate(file, start=1):
        print(line_number, line.rstrip("\n"))
```

The `with` block closes the file even when an error occurs.

## CSV with the standard library

```python
import csv
from pathlib import Path

path = Path("orders.csv")
with path.open(newline="", encoding="utf-8") as file:
    reader = csv.DictReader(file)
    required = {"order_id", "amount"}
    if not required.issubset(reader.fieldnames or []):
        raise ValueError("CSV is missing order_id or amount columns")

    for line_number, row in enumerate(reader, start=2):
        try:
            order_id = int(row["order_id"])
            amount = float(row["amount"])
        except (TypeError, ValueError) as error:
            raise ValueError(f"Invalid order on line {line_number}: {row!r}") from error
        print(order_id, amount)
```

`DictReader` maps header names to strings. Validate headers before using them, then convert fields deliberately. The line number starts at 2 because line 1 is the header.

## JSON

```python
import json
from pathlib import Path

payload = {"batch_id": "2026-01-01", "records": [{"id": 7, "active": True}]}
path = Path("batch.json")
path.write_text(json.dumps(payload, indent=2), encoding="utf-8")
loaded = json.loads(path.read_text(encoding="utf-8"))

if not isinstance(loaded.get("records"), list):
    raise ValueError("Expected records to be a list")
```

JSON supports objects, arrays, strings, numbers, booleans, and null. It does not preserve Python-specific objects such as `datetime`; serialize those intentionally, commonly as ISO-8601 strings.

## Safe output replacement

Avoid leaving a partially written final file if a process crashes during output. Write a temporary sibling and replace the destination only when writing succeeds:

```python
import json
from pathlib import Path

output = Path("out/result.json")
temporary = output.with_suffix(output.suffix + ".tmp")
output.parent.mkdir(parents=True, exist_ok=True)
temporary.write_text(json.dumps({"status": "complete"}), encoding="utf-8")
temporary.replace(output)
```

For shared filesystems or concurrent writers, use appropriate locking or transactional storage; atomic rename behavior depends on filesystem boundaries.

## HTTP source (optional: `requests`)

```python
import requests

response = requests.get("https://api.example.com/events", timeout=20)
response.raise_for_status()
data = response.json()
```

Use a timeout so a request cannot wait forever, and `raise_for_status()` so HTTP errors do not look like valid empty data. Replace the example URL with a documented API. Respect rate limits, pagination, authentication rules, and terms of use; never hard-code tokens.

## Ingestion checklist

- Is the expected schema checked, including required fields and types?
- Are encoding, delimiters, timestamps, time zones, and decimal conventions explicit?
- Are malformed records rejected, quarantined, or counted with a documented policy?
- Can the file be streamed, and are input sizes bounded?
- Is output written safely, and can a failed run be diagnosed?

## Practice

Create a CSV reader that validates unique IDs and non-negative amounts. Add a test fixture containing a missing column, an invalid number, and an empty file. Make each failure identify the source and row.