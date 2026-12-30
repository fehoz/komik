# qasud design notes

These design notes explain why qasud keeps its page report report sorted, small and free of runtime dependencies.

Goals: page report for SQL statements, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Identifier quoting differs between dialects (double quotes, backticks, brackets), so the parser treats that case explicitly.
