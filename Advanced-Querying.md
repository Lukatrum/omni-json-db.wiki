# Advanced Querying Engine

**omni-json-db** features a powerful query engine. You can search effortlessly using Regular Expressions (Regex), Lambda filters, and rich condition operators (`EQ`, `GT`, `LT`, `IN`, `HAS`, `RE`)[cite: 133].

## 1. Lambda Queries
Use Python lambda functions directly as dictionary keys to filter data:

```python
# Find all records where the value ends with '1'
matches = jdb[lambda key: key.endswith('1')]

# Find nested data where role is 'Developer'
devs = jdb.find(FUNC=lambda k, v: isinstance(v, dict) and v.get('role') == 'Developer')
```

## 2. Regex Queries (RE)
Filter keys or values using powerful Regular Expressions:

```python
# Slicing syntax for Regex (Find keys matching regex)
matches = jdb[::r'user_\d+$']

# Find records containing 'John' or 'Bob' in their values
matches = jdb.find(RE='John|Bob')
```

## 3. Time-Series & Date Slicing
Every record in omni-json-db is timestamped, unlocking powerful date-based lookups.  

```python
import datetime as dt

now = dt.datetime.now()
yesterday = now - dt.timedelta(days=1)

# Get all records modified today
today_records = jdb[dt.date.today()]

# Slice by date range: records between yesterday and now
recent_records = jdb[yesterday:now]

# Records older than yesterday
old_records = jdb[:yesterday]
```