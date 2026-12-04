---
tags: [nl2sql, study]
status: "Theory / V2 target"
---
# 02 - Relational data and SQL semantics

A relation is a table with named attributes and rows. A primary key identifies rows; a foreign key references another table's key. SQL is declarative: specify the result, not how to scan the database.

Use this running schema throughout the vault:

```sql
customers(id PRIMARY KEY, name, city)
orders(id PRIMARY KEY, customer_id REFERENCES customers(id), amount, status, ordered_at)
```

Example rows: Ada (1, Oran), Sam (2, Algiers); Ada has two orders of 600 and 500; Sam has one order of 900.

```sql
SELECT c.name, SUM(o.amount) AS total
FROM customers c JOIN orders o ON c.id = o.customer_id
GROUP BY c.id, c.name
HAVING SUM(o.amount) > 1000;
```

The result is Ada, 1100. The join combines related rows. WHERE filters individual rows before grouping; HAVING filters groups after aggregation. SELECT defines output expressions; ORDER BY and LIMIT affect presentation and which rows are returned.

SQL generally uses bag semantics (duplicates matter), NULL introduces UNKNOWN in three-valued logic, COUNT(*) counts rows whereas COUNT(column) ignores NULL. An inner join drops unmatched rows; a left join preserves the left side, filling missing right columns with NULL. These are semantic differences, not formatting details.

**Why AI needs this:** parsing the words is not enough; it must choose operators and relation bindings that preserve the intended result. See [[03 - Advanced SQL structures]] and [[15 - Typed query representation]].
