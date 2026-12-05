# SQL logic and NULLs

Suppose a table contains amounts 10, NULL, 20. COUNT(*)=3, COUNT(amount)=2, SUM(amount)=30, AVG(amount)=15. AVG does not treat unknown as zero. `WHERE amount <> 10` returns only 20 because comparisons with NULL yield UNKNOWN, which WHERE discards.

| A | NOT A |
|---|---|
| TRUE | FALSE |
| FALSE | TRUE |
| UNKNOWN | UNKNOWN |

TRUE AND UNKNOWN = UNKNOWN; FALSE AND UNKNOWN = FALSE; TRUE OR UNKNOWN = TRUE. A `NOT IN` list containing NULL can yield UNKNOWN even when no equal non-null value exists. NOT EXISTS often expresses absence of a matching row more directly; neither is a universally equivalent rewrite.

A left join plus `WHERE right.status='paid'` rejects null-extended rows. Moving that predicate to ON preserves left rows with no paid match. The model needs separate AST positions for ON and WHERE.

**Test design:** include NULL, duplicate rows and empty groups. A compiler that checks syntax and scope cannot distinguish these semantic outcomes. [[69 - Executable counterexamples and verifier labels]].

## Source snapshot
- [src/nl2sql/v2/ir.py](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/src/nl2sql/v2/ir.py)
- [docs/neural-v2-tasks.md](https://github.com/Vtheonly/nl2sql_engine/blob/98722f2aec1e77792285b7f75f243c0bb8c7949e/docs/neural-v2-tasks.md)
