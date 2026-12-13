# 3. SQL and databases

Relational databases store structured data in tables. SQL defines, reads, and changes those records. This lesson uses SQLite, which is included with Python, so the example needs no database server.

## Create a table and insert parameterized data

```python
import sqlite3

connection = sqlite3.connect("warehouse.db")
try:
    connection.execute("""
        CREATE TABLE IF NOT EXISTS orders (
            order_id INTEGER PRIMARY KEY,
            customer TEXT NOT NULL,
            amount REAL NOT NULL CHECK (amount >= 0)
        )
    """)
    rows = [(1, "Ari", 15.5), (2, "Sam", 30.0)]
    connection.executemany(
        "INSERT OR REPLACE INTO orders (order_id, customer, amount) VALUES (?, ?, ?)",
        rows,
    )
    connection.commit()
finally:
    connection.close()
```

A primary key uniquely identifies a row. `NOT NULL` and `CHECK` constraints protect basic invariants in the database itself. Bind values with `?` placeholders; never build SQL by interpolating untrusted strings. The `finally` block ensures the connection closes.

## Query rows safely

```python
import sqlite3

with sqlite3.connect("warehouse.db") as connection:
    connection.row_factory = sqlite3.Row
    results = connection.execute(
        "SELECT customer, amount FROM orders WHERE amount >= ? ORDER BY amount DESC",
        (20.0,),
    ).fetchall()
    for row in results:
        print(row["customer"], row["amount"])
```

The query is readable and parameterized. `row_factory` enables name-based access. For large results, iterate over the cursor rather than calling `fetchall()`.

## Aggregation and joins

```sql
SELECT customer, COUNT(*) AS order_count, SUM(amount) AS revenue
FROM orders
GROUP BY customer
HAVING SUM(amount) >= 20
ORDER BY revenue DESC;
```

`WHERE` filters source rows; `GROUP BY` forms groups; `HAVING` filters groups after aggregation. Join tables using explicit keys, and verify that the join does not unexpectedly multiply rows.

## Transactions and rollback

A transaction makes a group of database changes succeed or fail together:

```python
import sqlite3

with sqlite3.connect("warehouse.db") as connection:
    connection.execute("UPDATE orders SET amount = amount + ? WHERE order_id = ?", (2.0, 1))
    # Exiting the context commits on success and rolls back on an exception.
```

For a multi-step load, validate data before writing, then perform related writes in one transaction. Keep transactions reasonably short.

## Data-model basics

- Use stable keys; distinguish source identifiers from generated warehouse keys.
- Define nullability and constraints based on actual business rules.
- Store timestamps consistently, preferably in UTC, and document their meaning.
- Normalize repeated entities when it prevents inconsistency; denormalize for query needs deliberately.
- Index columns used often for filters and joins, then verify with query plans; indexes add write and storage cost.

## Practice

Create `customers` and `orders` tables with a foreign key. Insert a batch transactionally, query daily totals, and test that duplicate IDs and invalid amounts are rejected. Compare the output before and after adding an index to a frequently filtered column.