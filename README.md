# Python for Data Engineers

A hands-on curriculum that starts with programming fundamentals and progresses to reliable, testable data pipelines. Each lesson explains the code, why it is used, and what to practice next. Work through the lessons in order; run every example locally and modify it.

## Who this is for

Beginners are welcome. You need a computer and curiosity, not prior Python experience. Examples use Python 3.11+ and emphasize portable, cloud-neutral practices.

## Learning path

| Stage | Lesson | Outcomes |
|---|---|---|
| 1 | [Python foundations](lessons/01-python-foundations.md) | Values, collections, control flow, functions, errors |
| 2 | [Files and ingestion](lessons/02-files-and-ingestion.md) | Paths, CSV/JSON, parsing, validation, safe writes |
| 3 | [SQL and databases](lessons/03-sql-and-databases.md) | Tables, queries, transactions, Python's SQLite API |
| 4 | [Transforming data](lessons/04-transforming-data.md) | pandas, schemas, nulls, joins, aggregations |
| 5 | [Reliable pipelines](lessons/05-reliable-pipelines.md) | ETL structure, idempotency, incremental loads, config |
| 6 | [Testing and operations](lessons/06-testing-and-operations.md) | pytest, logging, typing, packaging, concurrency, deployment |

## Setup

Install Python 3.11 or later, then create an isolated environment from the repository root:

```bash
python -m venv .venv
# macOS/Linux
source .venv/bin/activate
# Windows PowerShell: .venv\\Scripts\\Activate.ps1
python -m pip install --upgrade pip
python -m pip install pandas pytest requests
```

Keep secrets out of source control. Use environment variables or a managed secret store for credentials. Examples that need optional packages say so explicitly.

## How to study

1. Read a lesson and type the examples yourself rather than only copying them.
2. Run examples with `python path/to/script.py`; inspect inputs and outputs.
3. Complete the practice prompts and add tests for edge cases.
4. Build a small capstone: ingest a public CSV or API response, validate it, transform it, and load it into SQLite. Make reruns safe and document how to operate it.

## Production mindset

A data pipeline is more than code that works once. Design for repeatable runs, bounded memory, clear failure messages, schema changes, observability, least-privilege credentials, and recoverability. Scheduling and cloud services are intentionally provider-neutral; map these principles to your chosen platform.

## Contributing

Improve explanations, report errors, or suggest exercises through issues and pull requests. Keep examples small, reproducible, and free of private data or credentials.

## Dibyendu Banerjee's technical portfolio

- [Building Intelligent Agents](https://github.com/dibyendu-banerjee/building-intelligent-agents) - practical AI agent architecture and MCP
- [Context Engineering Patterns](https://github.com/dibyendu-banerjee/context-engineering-patterns) - memory, state, retrieval, RAG and context budgets
- [Python for Data Science](https://github.com/dibyendu-banerjee/python-for-data-science) - Python, statistics and machine-learning learning path
- [Theory and Practice of AI](https://github.com/dibyendu-banerjee/theory-practice-ai) - the AI and machine-learning book companion