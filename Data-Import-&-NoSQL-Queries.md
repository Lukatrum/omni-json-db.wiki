This wiki page outlines the data import methods and NoSQL querying capabilities available in `JDb`.

## Data Import Features

The `JDb` object supports importing data from various formats and relational databases.

### 1. INI & TOML Import
You can load configurations directly from INI or TOML formats:
* **INI:** Use `jdb.from_ini()` to parse INI data.
* **TOML:** Use `jdb.from_toml()` to parse TOML data.

### 2. SQLite Import
Data from SQLite databases can be migrated using `jdb.from_sqlite(db_path)`.
* Each table in the SQLite database is automatically converted into a specific group within `JDb`.
* For example, you can access the imported `projects` table using `jdb.get_group('projects')` or `jdb['projects']`.

## NoSQL Query Features

The `find()` method provides robust, MongoDB-style NoSQL querying capabilities to filter your JSON data.

| Operator | Description | Example Usage |
| :--- | :--- | :--- |
| `.` | Accesses nested fields within a document using a deep path. | `{'user.profile.age': {'$gt': 20}}` |
| `*` (Wildcard) | Matches any key at the current level in the document structure. | `{'users.*.role': 'admin'}` |
| `$0`, `$1`... | Matches the element exactly at the specified index (0, 1...) of an array. | `{'$0': 'python'}` |
| `$date` / `_date` | Targets the database record's internal date for condition matching. | `{'$date': {'$lt': date(2001, 1, 1)}}`, `{'_date': date(2011,12,1)}` |
| `$key` / `_id` | Targets the database record's dictionary key/ID for condition matching. | `{'$key': 'user_1'}`, `{'_id': 'user_1'}` |
| | | |
| `$not` / `!..` | Inverts the effect of a query expression (Logical NOT). | `{'$not': {'tags': {'$has': 'linux'}}}`, `{'!tags': {'$has': 'linux'}}`, `{'tags': {'!$has': 'linux'}}` |
| `$and` | Joins query clauses with a logical AND. | `{'$and': [{'$has':'python'}, {'$has':'linux'}]}` |
| `$nand` / `!$and` | Joins query clauses with a logical NAND (Not AND). | `{'$nand': [{'$has':'python'}, {'$has':'linux'}]}` |
| `$or` | Joins query clauses with a logical OR. | `{'$or': [{'$eq': 2000}, {'$eq': 2010}]}` |
| `$nor` / `!$or` | Joins query clauses with a logical NOR. | `{'$nor': [{'$eq': 2000}, {'$eq': 2010}]}` |
| | | |
| `$all` | Matches if ALL elements in the value array/iterable match the condition. | `{'$all': {'$ne': 0}}` |
| `$any` | Matches if ANY element in the value array/iterable matches the condition. | `{'$any': 'python'}` |
| `$none` / `!$any` | Matches if NO elements in the value array/iterable match the condition. | `{'$none': {'age': 30}}` |
| `$func` | Evaluates a custom lambda function on the field to determine match. | `{'$func': lambda x: x > 0}` |
| | | |
| `$eq` | Matches values that are exactly equal to the specified value. | `{'$eq': 28}` |
| `!$eq` / `$ne` | Matches values that are not equal to the specified value. | `{'$ne': 30}`, `{'!$eq': 30}` |
| `$gt` | Matches values strictly greater than the specified value. | `{'$gt': 25}` |
| `$gte` / `$ge` | Matches values greater than or equal to the specified value. | `{'$gte': 30}` |
| `$lt` | Matches values strictly less than the specified value. | `{'$lt': 30}` |
| `$lte` / `$le` | Matches values less than or equal to the specified value. | `{'$lte': 40}` |
| | | |
| `$in` | Matches if the value is any of the elements specified in an array/set. | `{'$in': ['admin', 'designer']}` |
| `!$in` / `$nin` | Matches if the value does NOT exist in the specified array/set. | `{'$nin': ['python', 'db']}`, `{'!$in': ['python', 'db']}` |
| `$anyin` | Matches if ANY element in the value array/iterable exists in the specified array/set. | `{'$anyin': ['admin', 'manager']}` |
| `$between` | Matches values within a specified inclusive range (min, max). | `{'$between': (26, 40)}` |
| `!$between` | Matches values strictly outside a specified range. | `{'!$between': (26, 40)}` |
| `$near` | Matches numeric/date values within a tolerance range (target, offset). | `{'$near': (20, 9)}` |
| `$mod` | Matches values where value % divisor == remainder (passed as a tuple). | `{'$mod': (10, 5)}` |
| | | |
| `$has` | Matches arrays or strings containing the specified element/substring. | `{'$has': 'python'}` |
| `!$has` / `$nhas` | Matches if the specified element or substring is NOT contained. | `{'$nhas': 'r_1'}`, `{'!$has': 'r_1'}` |
| `$ihas` | Case-insensitive match for arrays or strings containing the specified element/substring. | `{'$ihas': 'UseR_'}` |
| `$re` / `$regex` | Matches string values using a Regular Expression. | `{'$re': r'li[a-z]'}`, `{'$re': re.compile(r'li[a-z]')}` |
| `$re2` | Matches using Regex after stripping JSON formatting symbols (`[]{}""`) from the string. | `{'$re2': r'role:admin'}` |
| `$ew` | Matches string values that end with a specified substring. | `{'$ew': '_suffix'}` |
| `$sw` | Matches string values that start with a specified substring. | `{'$sw': 'prefix_'}` |
| | | |
| `$exists` | Matches documents that have the specified field/key. | `{'$exists': ['age', 'tags']}` |
| `!$exists` | Matches documents that lack the specified field/key. | `{'!$exists': ['age']}` |
| `$size` | Matches if the size/length of an array/string equals the specified value. | `{'$size': [1,2,3]}` |
| `!$size` | Matches if the size/length does NOT equal the specified value(s). | `{'!$size': [1,2,3]}` |
| `$type` | Matches if the value is of the specified Python variable type. | `{'$type': list}` |

### Basic & Regex Matching
* **Exact Match:** Use the `ANY` parameter, such as `jdb.find(ANY={'name': 'Alice'})` or `jdb.find(ANY='Alice')`.
* **Regular Expressions:** Use the `vals` or `RE` parameters for regex matching, such as `jdb.find(vals={'name': re.compile(r'li[a-z]')})` or `jdb.find(RE=r'\D30\D')`.

### Logical & Comparison Operators
Queries support advanced dict-based operators for precise filtering:
* **Comparison:** `$eq` (equal), `$ne` (not equal), `$le` (less than or equal to), and `$ge` (greater than or equal to).
* **Range & Inclusion:** Use `$lt` (less than), `$gt` (greater than), and `$in` (to check if a value exists within a specific list).
* **Array Operators:** Use `$size` to match the exact length of a list or array (e.g., `{'tags': {'$size': 2}}`).
* **Logical Operators:** Combine conditions using `$and`, `$or`, and `$not` within the `vals` dictionary. Alternatively, you can use direct keyword arguments like `AND=[...]`, `OR=[...]`, and `NOT={...}` for cleaner syntax.

### Lambda Queries
Use Python lambda functions directly as dictionary keys to filter data:

```python
# Find all records where the value ends with '1'
matches = jdb[lambda key: key.endswith('1')]

# Find nested data where role is 'Developer'
devs = jdb.find(FUNC=lambda k, v: v['role'] == 'Developer')
```

### Regex Queries (RE)
Filter keys or values using powerful Regular Expressions:

```python
# Slicing syntax for Regex (Find keys matching regex)
matches = jdb[::r'user_\d+$']

# Find records containing 'John' or 'Bob' in their values
matches = jdb.find(RE='John|Bob')
```

### Time-Series & Date Slicing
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

## More Examples

Below are examples of how to utilize the various parameters and NoSQL syntax.

``` Python 

from omni_json_db import JDb
import re

# Initialize an in-memory database
jdb = JDb()

# Sample user records
users = [
   {'name': 'Alice', 'age': 30, 'email': 'alice@example.com', 'role': 'admin', 'tags': ['python', 'database']},
   {'name': 'Bob', 'age': 25, 'role': 'developer', 'tags': ['javascript', 'web']},
   {'name': 'Charlie', 'age': 35, 'role': 'developer', 'tags': ['python', 'linux', 'aws']},
   {'name': 'Diana', 'age': 28, 'email': 'diana@test.com', 'role': 'designer', 'tags': ['ui', 'ux']}
]

# Insert data (using auto-generated keys or iterative insertion)
for i, user in enumerate(users):
    jdb[f'user_{i}'] = user

```

### 1. Exact Match & Global Search (ANY, RE, RE2)

Find records where any field exactly matches or contains a specific value.

``` Python

# Find users where any attribute exactly matches 'Alice'
res = jdb.find(ANY='Alice')

# RE/RE2 convert value into JSON string format for searching.
# Find any record that has the string 'designer' inside it
res = jdb.find(RE=r'designer')

# RE2 remove some JSON symbol (,[]{}") before searching
res = jdb.find(RE2=r'role:designer')

```

### 2. Relational & Conditional Operators (vals)

Filter data within dictionary fields using NoSQL operators ($eq, $ne, $lt, $le, $lte, $gt, $ge, $gte, $in, $nin, $has).

``` Python

# Age is greater than or equal to 30
res = jdb.find(vals={'age': {'$ge': 30}})

# Age is strictly less than 30
res = jdb.find(vals={'age': {'$lt': 30}})

# Role is either 'admin' or 'designer'
res = jdb.find(vals={'role': {'$in': ['admin', 'designer']}})

# tags contains 'python'
res = jdb.find(vals={'tags': {'$has': 'python'}})

# Age is NOT 30
res = jdb.find(vals={'age': {'$ne': 30}})

# Age is 28
res = jdb.find(vals={'age': {'$eq': 28}})

```

### 3. Logical Grouping (AND, OR, NOT)

Combine multiple conditions for complex lookups.

``` Python

# Age >= 25 AND Age <= 30
res = jdb.find(AND=[{'age': {'$ge': 25}}, {'age': {'$le': 30}}])

# Role is 'admin' OR Age > 30
res = jdb.find(OR=[{'role': 'admin'}, {'age': {'$gt': 30}}])

# User is NOT a developer
res = jdb.find(NOT={'role': 'developer'})

# (Role is 'admin' OR Age > 30) AND 'linux' not in tags
res = jdb.find(AND=[
   {'$or': [
      {'role': 'admin'},
      {'age': {'$gt': 30}}
   ]},
   {'$not': {'tags': {'$has': 'linux'}}}
])

```

### 4. Regular Expressions (RE, RE2, re.compile)

JDb natively supports regex for fuzzy matching on both keys and values.

``` Python

# Values matching an email domain regex
res = jdb.find(vals={'email': re.compile(r'.@example.com')})

# Find users where any attribute exactly matches regex
res = jdb.find(ANY=re.compile(r'.@example.com'))

# Global regex search for strings containing 'li' (matches 'Alice', 'Charlie', 'linux')
res = jdb.find(RE=r'li[a-z]')

# Match specific Database Keys using compiled regex (e.g., matching 'user_1', 'user_2')
res = jdb.find(re.compile(r'^user_[1-2]$'))

```

### 5. Array / List Operations

Directly query list sizes or elements at specific array indices.

``` Python

# Users with exactly 2 tags in their list
res = jdb.find(vals={'tags': {'$size': 2}})

# Users whose FIRST tag (index 0) is 'python'
res = jdb.find(vals={'tags': {'$0': 'python'}})

```

### 6. Lambda / Custom Functions (FUNC) & Pagination (limit)

For highly specific rules, pass a Python function. Use limit to stop searching once enough results are found.

``` Python

# Pass a lambda to evaluate both the key and the value dynamically
# Example: Find the first 2 users whose age is an even number
res = jdb.find(
    FUNC=lambda k, v: isinstance(v, dict) and v.get('age', 1) % 2 == 0, 
    limit=2
)

# Users has email
res = jdb.find(vals={'email': lambda v: v != ''})

# Users don't have email
res = jdb.find(NOT={'email': lambda v: v != ''})

# For primitive stored values (non-nested), you can use quick keyword arguments:
jdb['simple_counter'] = 50
res = jdb.find(EQ=50)       # Equals 50
res = jdb.find(IN=[40, 50]) # Value in list

```

### 7. v2.13.00 Enhancement.

#### 1. Key-Based Filtering.

The `keys` parameter in the `find()` method supports advanced MongoDB-like operators to match specific keys dynamically.

``` Python

# Regex matching
jdb.find(keys={'$re': r'user_[0-9]+'})
jdb.find(keys={'$re2': r'user.*'})  # JSON-cleaned regex

# String operations
jdb.find(keys={'$has': 'admin'})     # substring search
jdb.find(keys={'$eq': 'admin_001'})  # exact match
jdb.find(keys={'$ne': 'admin_001'})  # not equal

# Comparisons
jdb.find(keys={'$gt': 'key_100'})    # greater than
jdb.find(keys={'$gte': 'key_100'})   # greater or equal
jdb.find(keys={'$lt': 'key_100'})    # less than
jdb.find(keys={'$lte': 'key_100'})   # less or equal

# Size operations
jdb.find(keys={'$size': 10})         # key length == 10
jdb.find(keys={'$size': [5, 10, 15]})  # key length in set

# Advanced and Logical operators
jdb.find(keys={'$in': {'user_1', 'user_2', 'admin'}})
jdb.find(keys={'$nin': {'temp_'}})
jdb.find(keys={'$func': lambda k: len(k) > 10})
jdb.find(keys={'$or': [{'$has': 'admin'}, {'$has': 'user'}]})
jdb.find(keys={'$and': [{'$gt': 'a'}, {'$lt': 'z'}]})
jdb.find(keys={'$not': {'$has': 'deleted'}})

```

#### 2. Date-Based Filtering

The date parameter enables advanced time-travel querying. It supports exact dates, ranges, strings, and even relative day offsets.

```python

from datetime import date, datetime, timedelta

# Exact date matching
today = date.today()
jdb.find(date={'$eq': today})  # modified date == today

# Date comparisons
jdb.find(date={'$gt': date(2024, 1, 1)})      # after
jdb.find(date={'$lt': date(2025, 1, 1)})      # before
jdb.find(date={'$gte': date(2024, 1, 1)})     # on or after
jdb.find(date={'$lte': date(2025, 1, 1)})     # on or before

# Date ranges
jdb.find(date={'$ge': date(2024, 1, 1), '$le': date(2024, 12, 31)})  # year 2024

# Datetime support (creation vs modification)
jdb.find(date={'$eq': datetime.now()})        # created today

# String date parsing (auto-detection)
jdb.find(date="2024-01-15")
jdb.find(date="2024-01-15 2024-02-15")        # range

# Relative dates
jdb.find(date=0)                  # today (modified)
jdb.find(date=7)                  # last 7 days (modified)
jdb.find(date=-7)                 # last 7 days (past, modified)
jdb.find(date=-7.0)               # last 7 days (past, created) 

# Logical date operations
jdb.find(date={'$in': [date(2024, 1, 1), date(2024, 6, 1)]})
jdb.find(date={'$or': [
    {'$eq': date(2024, 1, 1)},
    {'$eq': date(2024, 6, 1)}
]})

```

#### 3. Value-Based Filtering

You can query values dynamically using dedicated keyword operators like ``GT``, ``LT``, ``HAS``, or execute custom logic. It also supports complex nested logical groupings and array parsing.

``` Python

# Value operators
jdb.find(GT=12, LT=100)               # 12 < value < 100
jdb.find(HAS='admin')                 # value contains 'admin'
jdb.find(RE=r'\d{3}-\d{4}')           # regex matching
jdb.find(FUNC=lambda k,v: v > 10)     # custom function

# Logical operations
jdb.find(AND=[
    {'name': 'John'},
    {'age': {'$gte': 18}}
])

jdb.find(OR=[
    {'status': 'active'},
    {'premium': True}
])

jdb.find(NOT={'status': 'deleted'})

# Advanced ANY operator (array/dict element matching)
jdb.find(ANY='required_value')  # any element equals value
jdb.find(vals={'tags': {'$any': {'$re': 'python'}}})  # any tag matches regex

```

#### 4. Complex Combined Queries & Visualization

You can combine Key, Date, and Value operators together in a single method call to perform highly specific lookups.

``` Python

# Single method call for complex queries
results = jdb.find(
    keys=r'user_.*',
    vals={'age': {'$gte': 18}, 'active': True},
    date={'$ge': date.today() - timedelta(days=30)},
    limit=100
)

```
Additionally, you can use ``jdb.show()`` with the exact same query syntax to quickly render a beautiful, CSV-like tabular output directly in your console:

``` Python

# Show matches as a formatted table
jdb.show(keys=r'user.*', vals={'active': True}, limit=20)

```




