# cipun design notes

These design notes explain why cipun keeps its seq stats report sorted, small and free of runtime dependencies.

Scope: seq stats for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- String literals may contain semicolons, so the parser treats that case explicitly.
