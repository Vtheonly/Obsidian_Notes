# Follow one question without code

Question: “Show the names of customers with at least two paid orders.” Schema: customers(id,name), orders(id,customer_id,status). Imagine the model sees text, not an SQL program.

1. Tokenize the question; embed the words and their context.
2. Represent every table and column as a node; connect ownership and keys.
3. Let the question look at schema, and schema look back at question.
4. Weight schema evidence: customer name, order identifier, customer_id and status are useful; unrelated columns are less useful.
5. Enumerate literal candidates including “paid” and 2; learned pointer selects compatible values.
6. Start a SELECT tree; predict grammar actions for joins, count, group and HAVING >= 2.
7. Compile only legal trees; run candidates if an authorized SQLite connection exists.
8. Rank with the verifier and confidence head; answer only if the fitted policy allows.

A valid answer could be `SELECT c.name FROM customers c JOIN orders o ON c.id=o.customer_id WHERE o.status='paid' GROUP BY c.id,c.name HAVING COUNT(*)>=2`. Real data may use a different status encoding, so this is an explanatory example, not a model output. Follow the exact shapes in [[83 - End-to-end tensor trace]].

## Source snapshot
- [src/nl2sql/v2/model.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/model.py)
- [src/nl2sql/v2/runtime.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/runtime.py)
