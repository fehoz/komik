# wuhol design notes

These design notes explain why wuhol keeps its vacuum sort report sorted, small and free of runtime dependencies.

Goals: vacuum sort for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- String literals may contain semicolons, so the parser treats that case explicitly.
