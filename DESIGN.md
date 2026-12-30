# gogax design notes

These design notes explain why gogax keeps its defaults guard report sorted, small and free of runtime dependencies.

Goals: defaults guard for environment files, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- Duplicate keys silently override earlier ones, so the parser treats that case explicitly.
