---
tags: [nl2sql, study]
status: "Theory / V2 target"
---
# 01 - What NL2SQL actually solves

NL2SQL maps a natural-language request **and a particular database schema** to an executable SQL query. It is not simply translation between two languages: the same sentence may require different columns, joins and business definitions in different databases.

For example, “Which customers spent more than 1000?” means selecting customers, joining orders, summing spending per customer, and filtering **groups** using HAVING. Selecting orders whose individual amount exceeds 1000 is a plausible but incorrect interpretation.

Three questions must be solved together:
- **What** operation is intended? SUM, grouping, comparison, sorting, etc.
- **Where** in this schema are the needed entities, relationships and values?
- **How** can that meaning be assembled into a valid, safe SQL tree?

A language model could produce a string; your project instead predicts smaller semantic decisions and lets a compiler serialize them. This is neuro-symbolic: learned statistical judgments plus exact symbolic rules. It still generates a *structure*, but does not freely generate SQL text. It can be wrong and should abstain when evidence is weak.

A new database should not require retraining: schema names are runtime inputs, not permanently learned classes. That is a goal, not a guaranteed result.

**Check yourself:** why would the question alone be insufficient? Because it cannot tell you which tables, columns and relationships actually exist.

Next: [[02 - Relational data and SQL semantics]].

## Project references
- [docs/architecture.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/architecture.md)
- [docs/neural-nl2sql-v2-handoff.md](https://github.com/Vtheonly/nl2sql_engine/blob/work/neural-compositional-v2/docs/neural-nl2sql-v2-handoff.md)
