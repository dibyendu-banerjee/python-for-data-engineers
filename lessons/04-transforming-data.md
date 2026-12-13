# 4. Transforming data with pandas

Use the Python standard library for simple streams; use pandas when tabular operations such as joins, grouping, and vectorized transformations make the work clearer. Install with `python -m pip install pandas`.

## Read and inspect

```python
import pandas as pd

orders = pd.read_csv("orders.csv")
print(orders.head())
print(orders.dtypes)
print(orders.isna().sum())
```

Inspection comes before transformation. Confirm row counts, column names, data types, and missing values rather than assuming a CSV has the expected schema.

## Validate and normalize

```python
required = {"order_id", "customer_id", "amount", "created_at"}
missing = required.difference(orders.columns)
if missing:
    raise ValueError(f"Missing required columns: {sorted(missing)}")

orders["order_id"] = pd.to_numeric(orders["order_id"], errors="raise").astype("int64")
orders["amount"] = pd.to_numeric(orders["amount"], errors="raise")
orders["created_at"] = pd.to_datetime(orders["created_at"], utc=True, errors="raise")
if orders["order_id"].duplicated().any():
    raise ValueError("order_id must be unique")
if orders["amount"].lt(0).any():
    raise ValueError("amount must be non-negative")
```

`errors="raise"` fails on invalid values rather than quietly converting them to missing values. If coercion is a deliberate policy, measure and route invalid rows explicitly.

## Missing values

```python
orders = orders.dropna(subset=["order_id", "amount"])
orders["customer_id"] = orders["customer_id"].fillna("unknown")
```

Dropping rows or filling values changes the data. Choose a policy based on meaning, record how many rows are affected, and avoid using an arbitrary default that changes business semantics.

## Join and aggregate

```python
customers = pd.read_csv("customers.csv")
joined = orders.merge(customers, on="customer_id", how="left", validate="many_to_one")
if joined["customer_name"].isna().any():
    print("Some orders have no matching customer")

daily = (
    joined.assign(day=joined["created_at"].dt.date)
    .groupby("day", as_index=False)
    .agg(order_count=("order_id", "nunique"), revenue=("amount", "sum"))
)
print(daily)
```

`validate="many_to_one"` asserts the expected join cardinality and catches duplicate dimension keys. A left join keeps every order. Grouping by UTC date is intentional here; use the relevant business timezone when the reporting definition requires it.

## Keep transformations testable

```python
import pandas as pd

def summarize_orders(orders: pd.DataFrame) -> pd.DataFrame:
    required = {"order_id", "amount"}
    if not required.issubset(orders.columns):
        raise ValueError("orders needs order_id and amount")
    return orders.groupby("order_id", as_index=False).agg(total=("amount", "sum"))
```

A pure transformation receives data and returns data without reading global files or making network calls. This makes its logic simpler to test and reuse.

## Scale notes

A DataFrame is generally memory-resident. Filter columns and rows early, choose appropriate dtypes, and measure memory use. For data larger than memory, process chunks or use a distributed/query engine when justified; do not assume pandas will scale simply by adding more code.

## Practice

Build a transform that reads two files, checks schemas and join cardinality, and outputs daily totals. Test empty inputs, duplicate dimension keys, nulls, and malformed timestamps.