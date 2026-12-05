# Capstone: nested composition and recursive hierarchy

Design schema categories(id,parent_id,name), products(id,category_id,price), with categories Root(1,NULL), A(2,1), B(3,2), X(4,NULL). Products: (p1,2,20), (p2,3,30), (p3,4,100).

Question: “What is the total price of products in Root and its descendants?” Independent oracle: Root contains no products, A=20, B=30; X excluded; result 50.

```sql
WITH RECURSIVE descendants(id) AS (
  SELECT id FROM categories WHERE name = 'Root'
  UNION ALL
  SELECT c.id FROM categories c JOIN descendants d ON c.parent_id = d.id
)
SELECT SUM(p.price)
FROM products p JOIN descendants d ON p.category_id = d.id;
```

Explain the anchor, recursive branch, self-reference, join relation, aggregate and dynamic literal. Then trace graph nodes, likely schema link labels, value candidates, structural actions and scope validation. The graph has physical nodes; recursive CTE scopes are represented by IR. An INNER JOIN to only direct children would return 20, not 50; removing WHERE can include X.

The fixture is intentionally acyclic. Test cycles/resource limits separately without silently changing UNION ALL to UNION. Add duplicate names and define business semantics explicitly. To prove learning, use held-out schema and a question not used in training; compiler roundtrip alone does not qualify.

This is authored study material, not a recorded neural inference result. [[17 - Scoped decoding and advanced queries]], [[91 - Design a feature generalization benchmark]].

## Source snapshot
- [src/nl2sql/v2/ir.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/ir.py)
- [docs/neural-v2-verification.md](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/neural-v2-verification.md)
