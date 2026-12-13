# 1. Python foundations

Python is an interpreted, general-purpose language. A script is a sequence of instructions; values have types, and names refer to values. Run snippets with `python file.py` or in an interactive Python shell.

## Values, names, and types

```python
source_name = "orders.csv"   # str: text
row_count = 120               # int: whole number
success_rate = 0.98           # float: decimal approximation
is_valid = True               # bool: True or False
missing_value = None          # absence of a value

print(source_name, row_count)
print(type(success_rate).__name__)
```

`=` assigns a value to a name; it does not mean mathematical equality. `type()` is useful while learning, but program logic should generally rely on clear data contracts rather than repeated type inspection. `None` is checked with `is None`.

## Strings and conversion

```python
customer = "Ari"
message = f"Loaded {row_count} rows for {customer}."
count_from_text = int("42")
print(message)
```

An f-string inserts expressions inside braces. Conversions can fail: `int("four")` raises `ValueError`, so validate untrusted input instead of assuming it is clean.

## Collections

```python
columns = ["order_id", "amount"]       # list: ordered, changeable
columns.append("created_at")
source = {"name": "orders", "format": "csv"}  # dict: key/value mapping
unique_ids = {101, 102, 101}            # set: unique values
coordinates = (10.0, 20.0)              # tuple: fixed ordered values

print(source["format"])
print(sorted(unique_ids))
```

Lists are useful for ordered records; dictionaries represent named fields. Sets are useful for membership and uniqueness. A missing dictionary key raises `KeyError`; `.get()` is appropriate when a default is meaningful: `source.get("region", "unknown")`.

## Decisions and loops

```python
amounts = [19.5, 0, -2, 45.0]
positive_amounts = []
for amount in amounts:
    if amount > 0:
        positive_amounts.append(amount)
print(positive_amounts)
```

The indented block belongs to the `for` loop. `if` chooses a path. Avoid using `if amount` to check validity: zero is false-like but may be valid. Compare to the actual condition.

Comprehensions are concise when the transformation is simple:

```python
positive_amounts = [amount for amount in amounts if amount > 0]
```

## Functions

```python
def net_total(amounts: list[float], tax_rate: float = 0.0) -> float:
    """Return the total after applying a proportional tax."""
    if tax_rate < 0:
        raise ValueError("tax_rate cannot be negative")
    return sum(amounts) * (1 + tax_rate)

print(net_total([10.0, 5.0], tax_rate=0.1))
```

A function names a reusable operation. Parameters make inputs explicit, the default is optional, and `return` gives the result to the caller. Type hints document intent and help tools, but Python does not enforce them automatically. Raise a clear exception for invalid input rather than returning a misleading result.

## Errors and debugging

```python
raw_count = "12"
try:
    count = int(raw_count)
except ValueError as error:
    raise ValueError(f"Expected a whole-number row count, got {raw_count!r}") from error
```

Use `try` around the operation that may fail and catch only errors you can handle. `raise ... from error` preserves the underlying cause. Do not silently swallow exceptions.

## Modules and the entry point

```python
# save as greetings.py

def greet(name: str) -> str:
    return f"Hello, {name}!"

if __name__ == "__main__":
    print(greet("data engineer"))
```

The entry-point guard lets a file be run as a script or imported without executing the demo. Split larger programs into modules with focused responsibilities.

## Practice

1. Write a function that receives a list of numbers and returns the count of positive values.
2. Parse a list of strings as integers, reporting which value failed and why.
3. Represent one event as a dictionary and a batch of events as a list of dictionaries.
4. Add type hints and docstrings, then test empty input and boundary values.