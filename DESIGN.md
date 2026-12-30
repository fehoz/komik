# dutog design notes

These design notes explain why dutog keeps its lock wait report sorted, small and free of runtime dependencies.

Scope: lock wait for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Identifier quoting differs between dialects (double quotes, backticks, brackets), so the parser treats that case explicitly.
