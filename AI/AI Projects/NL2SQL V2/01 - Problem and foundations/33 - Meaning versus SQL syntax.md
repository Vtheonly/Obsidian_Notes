# Meaning versus SQL syntax

A SQL expression is not an intent. “How many customers ordered?” means cardinality of distinct customers, not the count of joined order rows. With customers A and B, and orders A,A,B, `COUNT(*)` on the join is 3 while `COUNT(DISTINCT customer_id)` is 2. Both queries execute.

Break intent into five questions: entity, measure, grain (one row per what?), filters, and presentation. “Average order value by city” has city grain, AVG measure and joins needed to find city. “Average customer spending by city” first aggregates each customer's spending and then averages those totals: an additional scope.

Neural V2 must learn this distinction from SQL trees and examples. Grammar validation rules out malformed queries, not the wrong grain. The verifier must learn to detect meaningful mistakes; execution oracles must include cases where the alternatives differ.

**Exercise:** for A with orders 10 and 30 and B with one order 80, average order value = 40; average spending per purchasing customer = (40+80)/2 = 60. Neither calculation is interchangeable. Link: [[18 - Join paths and cardinality]].

## Source snapshot
- [docs/neural-v2-tasks.md](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/neural-v2-tasks.md)
